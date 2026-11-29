# Практична робота №6. REST API: операції, валідація та обробка помилок

## Мета роботи

Навчитися проєктувати API під реальні сценарії розробки програмного забезпечення: DTO під конкретний ендпоінт, пагінація, фільтрація й сортування колекцій, робота з пов'язаними записами та станом операції. Навчитися перевіряти вхідні дані на рівні API і централізовано перетворювати помилки на коректні коди статусу у форматі ProblemDetails.

## Загальні завдання (обов'язкові для будь-якого варіанта)

Робота продовжує проєкт ПР №5 у тому самому репозиторії й з тим самим варіантом. Data kit не змінюється: таблиці операцій уже є в `app.db`. Робота складається з трьох етапів, кожен спирається на попередній.

**Етап 1. Помилки й валідація** (на коді ПР №5)

- Створити винятки `NotFoundException`, `ConflictException`, `BusinessRuleException` і обробник `IExceptionHandler`, що перетворює їх на `404`, `409` і `422` у форматі ProblemDetails, а решту — на `500` без деталей, і записує помилки в журнал.
- Додати атрибути валідації (DataAnnotations) на `SaveXxxDto` групи й елемента. Некоректні дані дають `400` з переліком помилок.
- У контролерах замінити `return NotFound()` і `return Conflict(...)` на винятки. Створення і зміна елемента з неіснуючою групою дають `404`, а не `500`. Контролери не містять `try/catch`.

**Етап 2. Каталог**

- `GET` списку елементів повертає `PagedResult<XxxListItemDto>` з пагінацією, фільтрами й сортуванням свого варіанта. Параметри приймаються одним об'єктом `[FromQuery]`.
- `GET` елемента за id повертає `XxxDetailsDto` з назвою групи.
- Дані вибираються проєкцією `Select` прямо в DTO.

**Етап 3. Операції**

- Список операцій з пагінацією й фільтрами, деталі операції з позиціями, створення операції.
- Додавання, зміна й видалення позиції. Позиція, що належить іншій операції, дає `404`; зміна позицій у «закритому» статусі — `409`.
- Дії зі статусом свого варіанта і скасування. Недопустимий перехід дає `409`.
- Статус у JSON записується рядком (`"New"`), а не числом.

**На кожному етапі:** нові методи контролерів позначаються `[ProducesResponseType]` з можливими кодами відповіді і перевіряються в Scalar — і успішні сценарії, і помилки.

## Необхідні NuGet-пакети

Нових пакетів немає: усе потрібне (валідація DataAnnotations, `IExceptionHandler`, `JsonStringEnumConverter`) входить до .NET і ASP.NET Core. Пакети з ПР №5 лишаються без змін.

## Теоретичні відомості

Нижче — засоби ASP.NET Core та EF Core, які знадобляться для виконання цієї роботи (детальніше про кожен — за посиланням на MS Learn). Розділи йдуть у порядку етапів. Приклади, як і в ПР №5, наведено на домені «Бібліотека»: до авторів і книг додаються читачі й видачі книг.

### Етап 1. Помилки й валідація

#### Коди статусу для помилок

| Код | Коли | Приклад |
|---|---|---|
| `400 Bad Request` | дані запиту некоректні за форматом | порожня назва, від'ємна кількість |
| `404 Not Found` | запису за адресою або за id з тіла запиту немає | видачі 999 немає; `bookId` у тілі вказує на неіснуючу книгу |
| `409 Conflict` | запит суперечить поточному стану даних | повернути видачу, яку ще не видали; дублікат унікального значення |
| `422 Unprocessable Entity` | дані коректні, але порушують правило предметної області | у ПР №8: книг більше, ніж вільних примірників |
| `500 Internal Server Error` | помилка, якої сервер не передбачив | збій бази даних, помилка в коді |

`400` визначається за самим запитом, ще до звернення до бази. `404` і `409` — лише після того, як з бази отримано поточні дані. `500` означає помилку сервера, тому з цієї роботи кожна передбачувана помилка клієнта має отримувати свій код.

[developer.mozilla.org/uk/docs/Web/HTTP/Status](https://developer.mozilla.org/uk/docs/Web/HTTP/Status)

#### Власні винятки й `IExceptionHandler`

У ПР №5 кожен метод контролера сам повертав `NotFound()` чи `Conflict(...)`. Коли перевірок стає багато, методи обростають однаковими `if`, а помилки з різних методів мають різний вигляд. Тому з цієї роботи контролер лише **кидає виняток**, а перетворює його на HTTP-відповідь один клас для всього застосунку.

**Власні винятки** — класи, похідні від `Exception`, як у ПР №2. Тип винятку визначає код статусу, а повідомлення стає полем `detail` відповіді:

```csharp
throw new NotFoundException("Книга", dto.BookId);                    // 404: "Книга з id 42 не знайдено"
throw new ConflictException("Повернути можна лише видану видачу");   // 409
```

**`IExceptionHandler`** — інтерфейс обробника винятків. Middleware `UseExceptionHandler` з ПР №5 перехоплює необроблений виняток і викликає метод обробника `TryHandleAsync`. Обробник за типом винятку вибирає код статусу, записує подію в журнал і формує відповідь ProblemDetails через `IProblemDetailsService`. Для `500` повідомлення винятку клієнту не показують: воно може містити SQL чи інші внутрішні подробиці.

У .NET 10 middleware не журналює виняток, який обробив власний обробник, тому журналювання (`ILogger`) має бути в самому обробнику. Інакше про помилки `500` ніхто не дізнається.

[learn.microsoft.com/aspnet/core/fundamentals/error-handling-api](https://learn.microsoft.com/aspnet/core/fundamentals/error-handling-api)

#### Валідація: DataAnnotations

**DataAnnotations** — атрибути з простору імен `System.ComponentModel.DataAnnotations`, що описують вимоги до полів DTO. У `record` вони ставляться перед параметрами:

| Атрибут | Перевірка |
|---|---|
| `[StringLength(100, MinimumLength = 2)]` | довжина рядка |
| `[Range(1, 10)]` | число в межах; для `decimal` — `[Range(0.01, 1_000_000)]` |
| `[RegularExpression("^[A-Z0-9-]{3,20}$")]` | рядок відповідає шаблону |
| `[Required]` | значення передано (рядок без `?` обов'язковий і без цього атрибута) |

```csharp
public record SaveBookDto(
    [Range(1, int.MaxValue)] int AuthorId,
    [RegularExpression(@"^\d{13}$", ErrorMessage = "ISBN має містити 13 цифр")] string Isbn,
    [StringLength(200, MinimumLength = 1)] string Title,
    [Range(1450, 2100)] int Year,
    [Range(0, 1000)] int TotalCopies);
```

Завдяки `[ApiController]` метод контролера з некоректними даними навіть не викликається: клієнт одразу отримує `400` з переліком помилок за полями. Текст помилки задає параметр `ErrorMessage`.

```json
{
  "title": "One or more validation errors occurred.",
  "status": 400,
  "errors": {
    "Isbn": ["ISBN має містити 13 цифр"],
    "Year": ["The field Year must be between 1450 and 2100."]
  }
}
```

**`IValidatableObject`** — для правила, що стосується кількох полів одразу (дата повернення пізніше за дату видачі). DTO реалізує метод `Validate`, який викликається, коли всі атрибути вже пройшли перевірку (приклад коду №6).

Атрибути перевіряють лише сам запит. Чи існує автор з `AuthorId = 42`, з'ясовується запитом до бази в контролері, і відповідь у цьому разі — `404`, а не `400`.

[learn.microsoft.com/aspnet/core/mvc/models/validation](https://learn.microsoft.com/aspnet/core/mvc/models/validation)

#### Опис відповідей для Scalar

Тип успішної відповіді генератор OpenAPI бере з `ActionResult<T>`, а про коди помилок не знає, бо вони з'являються з винятків. Можливі відповіді описують атрибутом `[ProducesResponseType]`. Для кодів помилок у контролері з `[ApiController]` тип тіла — `ProblemDetails`.

```csharp
[HttpGet("{id:int}")]
[ProducesResponseType(StatusCodes.Status200OK)]
[ProducesResponseType(StatusCodes.Status404NotFound)]
public async Task<ActionResult<BookDetailsDto>> GetById(int id, CancellationToken ct)
```

[learn.microsoft.com/aspnet/core/web-api/action-return-types](https://learn.microsoft.com/aspnet/core/web-api/action-return-types)

### Етап 2. Каталог

#### DTO під конкретний ендпоінт і проєкція

Базові DTO з ПР №5 повторюють поля сутності. У таблиці книг клієнт хоче бачити ім'я автора, а не `AuthorId`, і з базовим DTO мусить робити окремий запит на кожен рядок. Тому для одного ресурсу створюють кілька DTO, кожен під свій ендпоінт: `BookListItemDto` — рядок таблиці (`GET /api/books`), `BookDetailsDto` — повна картка (`GET /api/books/{id}`).

**Проєкція** — DTO заповнюються прямо в запиті до бази через `Select`. EF Core бачить, які поля потрібні, читає лише їх, а для `b.Author.FullName` сам додає `JOIN`:

```csharp
.Select(b => new BookListItemDto(b.Id, b.Title, b.Author.FullName, b.Year, b.TotalCopies))
// SELECT b.Id, b.Title, a.FullName, ... FROM Books AS b INNER JOIN Authors AS a ON ...
```

Вираз пишеться прямо в `Select`. Якщо винести його в метод, як `ToDto()` у ПР №5, EF Core не бачить, що потрібен автор, і `b.Author` виявляється `null`.

**`AsNoTracking`** — EF Core відстежує завантажені сутності, щоб потім зберегти їхні зміни. Результат проєкції в DTO не відстежується і так, а `AsNoTracking()` потрібен, коли сутності завантажуються лише для читання. Перед зміною запису його використовувати не можна: `SaveChangesAsync` не помітить змін.

[learn.microsoft.com/ef/core/querying/related-data](https://learn.microsoft.com/ef/core/querying/related-data/) · [learn.microsoft.com/ef/core/querying/tracking](https://learn.microsoft.com/ef/core/querying/tracking)

#### Пагінація, фільтрація і сортування

**Пагінація** ділить результат на сторінки: клієнт передає номер і розмір сторінки, сервер повертає лише її і загальну кількість записів. Результат загортається в `PagedResult<T>` (приклад коду №4).

Поки не викликано `ToListAsync` чи `CountAsync`, до бази нічого не надсилається, тому запит будується по кроках:

1. **Фільтри** — `Where` для кожного переданого параметра.
2. **Загальна кількість** — `CountAsync` по відфільтрованому запиту, до `Skip`/`Take`.
3. **Сортування** — `OrderBy` або `OrderByDescending`, потім `ThenBy(x => x.Id)`. Без сортування база повертає рядки в довільному порядку, і записи «перескакують» між сторінками.
4. **Сторінка** — `Skip((page - 1) * pageSize).Take(pageSize)`.
5. **Проєкція** — `Select` у DTO і `ToListAsync`.

EF Core перекладає це в один SQL-запит з `WHERE`, `ORDER BY` і `LIMIT ... OFFSET ...`.

**Пошук без урахування регістру** — `b.Title.ToLower().Contains(search.ToLower())`. Вбудована функція `lower()` у SQLite працює лише з латиницею, але kit підключає власний обробник, тому пошук працює будь-якою мовою.

**Об'єкт запиту `[FromQuery]`** — замість кількох параметрів метод приймає один клас, властивості якого заповнюються з рядка запиту: `GET /api/books?authorId=3&search=кобзар&sortBy=year&desc=true&page=2`. На властивості можна ставити атрибути валідації. Параметри, яких немає в запиті, лишаються зі значеннями за замовчуванням.

[learn.microsoft.com/ef/core/querying/pagination](https://learn.microsoft.com/ef/core/querying/pagination) · [learn.microsoft.com/aspnet/core/mvc/models/model-binding](https://learn.microsoft.com/aspnet/core/mvc/models/model-binding)

### Етап 3. Операції

#### Позиції як підресурс

Операція складається з «шапки» і позицій. Позиції не мають сенсу без своєї операції, тому їхні адреси вкладені в адресу операції:

| Метод і маршрут | Що робить |
|---|---|
| `POST /api/loans/5/books` | додати книгу у видачу 5 |
| `PUT /api/loans/5/books/12` | змінити позицію 12 видачі 5 |
| `DELETE /api/loans/5/books/12` | видалити позицію 12 з видачі 5 |

`12` — id **позиції** (рядка таблиці `LoanItems`), а не id книги. Якщо позиція 12 існує, але належить іншій видачі, за цією адресою для клієнта нічого немає, і відповідь — `404`. Тому позицію шукають за парою: `i.Id == lineId && i.LoanId == id`.

#### Дії зі статусом

Зміна статусу — не просте редагування поля: видати можна лише нову видачу, повернути — лише видану. Тому статус не змінюють через `PUT` з довільним значенням, а виділяють кожну дію в окремий ендпоінт: `POST /api/loans/5/issue`, `POST /api/loans/5/return`, `POST /api/loans/5/cancel`. Кожен з них перевіряє поточний статус і повертає `409`, якщо перехід недопустимий, або `204`, якщо статус змінено.

#### `enum` у JSON

Статус у kit — `enum`. Типово він записується в JSON числом (`"status": 1`), і клієнт мусить знати, що `1` означає `Issued`. `JsonStringEnumConverter` записує й читає `enum` рядками (`"status": "Issued"`). Підключається один раз у `Program.cs` (приклад коду №2). У рядку запиту (`?status=Issued`) назву значення ASP.NET Core розпізнає і без нього.

[learn.microsoft.com/dotnet/standard/serialization/system-text-json/customize-properties](https://learn.microsoft.com/dotnet/standard/serialization/system-text-json/customize-properties)

### Типові помилки

- **`try/catch` у контролері** або **`throw new Exception(...)`** замість власного винятку — клієнт отримує відповідь іншого формату або `500` замість `404` чи `409`.
- **`NullReferenceException` у `Select`** — проєкцію винесено в окремий метод, і EF Core не завантажив пов'язаний запис.
- **`ToListAsync` до `Where` чи `Skip`** — уся таблиця завантажується в пам'ять. `ToListAsync` викликається останнім.
- **`CountAsync` після `Skip`/`Take`** — загальна кількість дорівнює розміру сторінки.
- **`Skip`/`Take` без `OrderBy`** — записи повторюються на різних сторінках.
- **Пошук позиції лише за `lineId`** — через адресу однієї операції можна змінити позицію іншої.
- **Статус числом у JSON** — не підключено `JsonStringEnumConverter`.
- **Дублікат унікального значення без перевірки** — унікальний індекс у базі дає `500`. Передбачувані дублікати перевіряють `AnyAsync` до `SaveChangesAsync` і повертають `409`.

## Приклади коду (для орієнтиру — не є готовим розв'язком варіанта)

Фрагменти продовжують бібліотеку з ПР №5. Крім авторів і книг, у бібліотеки є читачі (`Reader`, профіль) і видачі (`Loan`, операція), а книги у видачі (`LoanItem`) — це позиції операції. Будова така сама, як у kit варіантів.

```csharp
// Сутності бібліотеки — для довідки
public enum LoanStatus { New, Issued, Returned, Cancelled }
// New → Issued → Returned; New → Cancelled. Книги у видачі змінюються лише в New.

public class Reader
{
    public int Id { get; set; }
    public string FullName { get; set; } = string.Empty;
    public List<Loan> Loans { get; set; } = [];
}

public class Loan
{
    public int Id { get; set; }
    public int ReaderId { get; set; }
    public Reader Reader { get; set; } = null!;
    public DateOnly IssueDate { get; set; }
    public DateOnly DueDate { get; set; }
    public DateTime CreatedAt { get; set; }
    public LoanStatus Status { get; set; } = LoanStatus.New;
    public List<LoanItem> Items { get; set; } = [];
}

public class LoanItem
{
    public int Id { get; set; }
    public int LoanId { get; set; }
    public Loan Loan { get; set; } = null!;
    public int BookId { get; set; }
    public Book Book { get; set; } = null!;
    public int Quantity { get; set; }  // кількість примірників однієї книги
}
```

Нові й змінені файли API-проєкту:

```
Library.Api/
├── Controllers/
│   ├── BooksController.cs        ← етапи 1–2: винятки, список, деталі
│   └── LoansController.cs        ← етап 3, новий
├── Dtos/
│   ├── BookDtos.cs               ← етапи 1–2: атрибути, BookListItemDto, BookDetailsDto, BookQuery
│   ├── LoanDtos.cs               ← етап 3, новий
│   └── Paging.cs                 ← етап 2: PageQuery, PagedResult<T>
├── Errors/                       ← етап 1
│   ├── AppExceptions.cs
│   └── AppExceptionHandler.cs
├── Extensions/
│   └── QueryableExtensions.cs    ← етап 2: ToPagedResultAsync
└── Program.cs                    ← етапи 1 і 3
```

### Етап 1

#### 1. Власні винятки й обробник

```csharp
namespace Library.Api.Errors;

public class NotFoundException : Exception
{
    public NotFoundException(string entityName, object key)
        : base($"{entityName} з id {key} не знайдено")
    {
    }
}

public class ConflictException : Exception
{
    public ConflictException(string message)
        : base(message)
    {
    }
}

// У цій роботі не кидається: знадобиться для правил предметної області в ПР №8
public class BusinessRuleException : Exception
{
    public BusinessRuleException(string message)
        : base(message)
    {
    }
}
```

```csharp
using Microsoft.AspNetCore.Diagnostics;
using Microsoft.AspNetCore.Mvc;

namespace Library.Api.Errors;

public class AppExceptionHandler : IExceptionHandler
{
    private readonly IProblemDetailsService _problemDetailsService;
    private readonly ILogger<AppExceptionHandler> _logger;

    public AppExceptionHandler(IProblemDetailsService problemDetailsService, ILogger<AppExceptionHandler> logger)
    {
        _problemDetailsService = problemDetailsService;
        _logger = logger;
    }

    public async ValueTask<bool> TryHandleAsync(HttpContext httpContext, Exception exception, CancellationToken ct)
    {
        var (status, title) = exception switch
        {
            NotFoundException => (StatusCodes.Status404NotFound, "Запис не знайдено"),
            ConflictException => (StatusCodes.Status409Conflict, "Конфлікт зі станом даних"),
            BusinessRuleException => (StatusCodes.Status422UnprocessableEntity, "Порушено правило предметної області"),
            _ => (StatusCodes.Status500InternalServerError, "Внутрішня помилка сервера"),
        };

        if (status == StatusCodes.Status500InternalServerError)
        {
            _logger.LogError(exception, "Необроблений виняток під час {Method} {Path}",
                httpContext.Request.Method, httpContext.Request.Path);
        }
        else
        {
            _logger.LogWarning("{Status}: {Message}", status, exception.Message);
        }

        httpContext.Response.StatusCode = status;
        return await _problemDetailsService.TryWriteAsync(new ProblemDetailsContext
        {
            HttpContext = httpContext,
            Exception = exception,
            ProblemDetails = new ProblemDetails
            {
                Status = status,
                Title = title,
                // Повідомлення непередбаченого винятку клієнту не показуємо
                Detail = status == StatusCodes.Status500InternalServerError ? null : exception.Message,
            },
        });
    }
}
```

Відповідь на `GET /api/books/999`:

```json
{
  "type": "https://tools.ietf.org/html/rfc9110#section-15.5.5",
  "title": "Запис не знайдено",
  "status": 404,
  "detail": "Книга з id 999 не знайдено"
}
```

#### 2. Зміни в `Program.cs`

Нові рядки позначено коментарями; решта — як у ПР №5. `JsonStringEnumConverter` потрібен з етапу 3, але його можна підключити одразу.

```csharp
using System.Text.Json.Serialization;   // новий
using Library.Api.Errors;               // новий

// ...

builder.Services.AddControllers()
    .AddJsonOptions(options =>                                                      // новий (етап 3)
        options.JsonSerializerOptions.Converters.Add(new JsonStringEnumConverter()));
builder.Services.AddOpenApi();
builder.Services.AddProblemDetails();
builder.Services.AddExceptionHandler<AppExceptionHandler>();                        // новий
builder.Services.AddDbContext<AppDbContext>(options =>
    options.UseSqlite(builder.Configuration.GetConnectionString("Default")));

var app = builder.Build();

app.UseExceptionHandler();   // уже є з ПР №5, тепер передає винятки в AppExceptionHandler
```

#### 3. Винятки замість `NotFound()` у контролері каталогу

`SaveBookDto` отримує атрибути валідації (див. «Валідація: DataAnnotations»). Метод `Create` перевіряє посилання на автора й унікальність ISBN. `Update` і `Delete` змінюються так само: `return NotFound()` замінюється на `throw new NotFoundException(...)`.

```csharp
// POST /api/books
[HttpPost]
[ProducesResponseType(StatusCodes.Status201Created)]
[ProducesResponseType(StatusCodes.Status400BadRequest)]
[ProducesResponseType(StatusCodes.Status404NotFound)]
[ProducesResponseType(StatusCodes.Status409Conflict)]
public async Task<ActionResult<BookDto>> Create(SaveBookDto dto, CancellationToken ct)
{
    if (!await _db.Authors.AnyAsync(a => a.Id == dto.AuthorId, ct))
    {
        throw new NotFoundException("Автор", dto.AuthorId);
    }

    if (await _db.Books.AnyAsync(b => b.Isbn == dto.Isbn, ct))
    {
        throw new ConflictException($"Книга з ISBN {dto.Isbn} уже існує");
    }

    var book = new Book
    {
        AuthorId = dto.AuthorId,
        Isbn = dto.Isbn,
        Title = dto.Title,
        Year = dto.Year,
        TotalCopies = dto.TotalCopies,
    };
    _db.Books.Add(book);
    await _db.SaveChangesAsync(ct);

    return CreatedAtAction(nameof(GetById), new { id = book.Id }, book.ToDto());
}
```

### Етап 2

#### 4. Пагінація: `PagedResult<T>` і метод розширення

Пагінація однакова для всіх списків, тому її виносять у метод розширення. Запит, переданий у метод, уже відфільтрований і відсортований.

```csharp
using System.ComponentModel.DataAnnotations;

namespace Library.Api.Dtos;

public class PageQuery
{
    [Range(1, int.MaxValue)]
    public int Page { get; set; } = 1;

    [Range(1, 50)]
    public int PageSize { get; set; } = 10;
}

public record PagedResult<T>(List<T> Items, int Page, int PageSize, int TotalCount)
{
    public int TotalPages => (int)Math.Ceiling(TotalCount / (double)PageSize);
}
```

```csharp
using Library.Api.Dtos;
using Microsoft.EntityFrameworkCore;

namespace Library.Api.Extensions;

public static class QueryableExtensions
{
    public static async Task<PagedResult<T>> ToPagedResultAsync<T>(
        this IQueryable<T> query, PageQuery page, CancellationToken ct)
    {
        var totalCount = await query.CountAsync(ct);
        var items = await query
            .Skip((page.Page - 1) * page.PageSize)
            .Take(page.PageSize)
            .ToListAsync(ct);

        return new PagedResult<T>(items, page.Page, page.PageSize, totalCount);
    }
}
```

#### 5. Список і деталі каталогу

```csharp
public record BookListItemDto(int Id, string Title, string AuthorName, int Year, int TotalCopies);

public record BookDetailsDto(int Id, string Isbn, string Title, int Year, int TotalCopies, int AuthorId, string AuthorName);

public class BookQuery : PageQuery
{
    public int? AuthorId { get; set; }

    [StringLength(100)]
    public string? Search { get; set; }

    [RegularExpression("^(title|year)$", ErrorMessage = "sortBy: title або year")]
    public string? SortBy { get; set; }

    public bool Desc { get; set; }
}
```

```csharp
// GET /api/books?authorId=3&search=кобзар&sortBy=year&desc=true&page=1
[HttpGet]
[ProducesResponseType(StatusCodes.Status200OK)]
[ProducesResponseType(StatusCodes.Status400BadRequest)]
public async Task<ActionResult<PagedResult<BookListItemDto>>> GetAll([FromQuery] BookQuery query, CancellationToken ct)
{
    IQueryable<Book> books = _db.Books;

    if (query.AuthorId is not null)
    {
        books = books.Where(b => b.AuthorId == query.AuthorId);
    }

    if (!string.IsNullOrWhiteSpace(query.Search))
    {
        var search = query.Search.Trim().ToLower();
        books = books.Where(b => b.Title.ToLower().Contains(search));
    }

    books = (query.SortBy, query.Desc) switch
    {
        ("year", false) => books.OrderBy(b => b.Year).ThenBy(b => b.Id),
        ("year", true) => books.OrderByDescending(b => b.Year).ThenBy(b => b.Id),
        (_, true) => books.OrderByDescending(b => b.Title).ThenBy(b => b.Id),
        _ => books.OrderBy(b => b.Title).ThenBy(b => b.Id),
    };

    return await books
        .Select(b => new BookListItemDto(b.Id, b.Title, b.Author.FullName, b.Year, b.TotalCopies))
        .ToPagedResultAsync(query, ct);
}

// GET /api/books/5
[HttpGet("{id:int}")]
[ProducesResponseType(StatusCodes.Status200OK)]
[ProducesResponseType(StatusCodes.Status404NotFound)]
public async Task<ActionResult<BookDetailsDto>> GetById(int id, CancellationToken ct)
{
    var book = await _db.Books
        .Where(b => b.Id == id)
        .Select(b => new BookDetailsDto(b.Id, b.Isbn, b.Title, b.Year, b.TotalCopies, b.AuthorId, b.Author.FullName))
        .FirstOrDefaultAsync(ct);

    return book ?? throw new NotFoundException("Книга", id);
}
```

### Етап 3

#### 6. DTO операції

`CreateLoanDto` показує `IValidatableObject`: правило стосується двох полів одразу.

```csharp
using System.ComponentModel.DataAnnotations;
using Library.DAL.Entities;

namespace Library.Api.Dtos;

public record LoanListItemDto(
    int Id, string ReaderName, DateOnly IssueDate, DateOnly DueDate,
    LoanStatus Status, int BooksCount, int CopiesCount);

public record LoanItemDto(int Id, int BookId, string BookTitle, int Quantity);

public record LoanDetailsDto(
    int Id, int ReaderId, string ReaderName, DateOnly IssueDate, DateOnly DueDate,
    DateTime CreatedAt, LoanStatus Status, List<LoanItemDto> Items);

public class LoanQuery : PageQuery
{
    public LoanStatus? Status { get; set; }
    public int? ReaderId { get; set; }
    public bool Desc { get; set; } = true;  // спочатку нові
}

public record CreateLoanDto(
    [Range(1, int.MaxValue)] int ReaderId,
    DateOnly IssueDate,
    DateOnly DueDate) : IValidatableObject
{
    public IEnumerable<ValidationResult> Validate(ValidationContext validationContext)
    {
        if (DueDate <= IssueDate)
        {
            yield return new ValidationResult(
                "Дата повернення має бути пізніше за дату видачі", [nameof(DueDate)]);
        }
    }
}

public record AddLoanItemDto(
    [Range(1, int.MaxValue)] int BookId,
    [Range(1, 5)] int Quantity);

public record UpdateLoanItemDto(
    [Range(1, 5)] int Quantity);
```

Суми в бібліотеці немає. У варіантах вона рахується в проєкції так само, як `CopiesCount`: `o.Items.Sum(i => i.Quantity * i.UnitPrice)`.

#### 7. Повний скелет — контролер операції

Разом із прикладами №1–6 контролер утворює робочий проєкт. Спільні кроки (знайти видачу, знайти позицію, перевірити статус, змінити статус) винесено в приватні методи наприкінці класу. Порядок перевірок у методах позицій однаковий: існування видачі (`404`), її статус (`409`), існування книги чи позиції (`404`).

```csharp
using Library.Api.Dtos;
using Library.Api.Errors;
using Library.Api.Extensions;
using Library.DAL.Data;
using Library.DAL.Entities;
using Microsoft.AspNetCore.Mvc;
using Microsoft.EntityFrameworkCore;

namespace Library.Api.Controllers;

[ApiController]
[Route("api/loans")]
public class LoansController : ControllerBase
{
    private readonly AppDbContext _db;

    public LoansController(AppDbContext db)
    {
        _db = db;
    }

    // GET /api/loans?status=Issued&readerId=2&page=1
    [HttpGet]
    [ProducesResponseType(StatusCodes.Status200OK)]
    [ProducesResponseType(StatusCodes.Status400BadRequest)]
    public async Task<ActionResult<PagedResult<LoanListItemDto>>> GetAll([FromQuery] LoanQuery query, CancellationToken ct)
    {
        IQueryable<Loan> loans = _db.Loans;

        if (query.Status is not null)
        {
            loans = loans.Where(l => l.Status == query.Status);
        }

        if (query.ReaderId is not null)
        {
            loans = loans.Where(l => l.ReaderId == query.ReaderId);
        }

        loans = query.Desc
            ? loans.OrderByDescending(l => l.CreatedAt).ThenByDescending(l => l.Id)
            : loans.OrderBy(l => l.CreatedAt).ThenBy(l => l.Id);

        return await loans
            .Select(l => new LoanListItemDto(
                l.Id, l.Reader.FullName, l.IssueDate, l.DueDate, l.Status,
                l.Items.Count,
                l.Items.Sum(i => i.Quantity)))
            .ToPagedResultAsync(query, ct);
    }

    // GET /api/loans/5
    [HttpGet("{id:int}")]
    [ProducesResponseType(StatusCodes.Status200OK)]
    [ProducesResponseType(StatusCodes.Status404NotFound)]
    public async Task<ActionResult<LoanDetailsDto>> GetById(int id, CancellationToken ct)
    {
        return await LoadDetailsAsync(id, ct) ?? throw new NotFoundException("Видача", id);
    }

    // POST /api/loans
    [HttpPost]
    [ProducesResponseType(StatusCodes.Status201Created)]
    [ProducesResponseType(StatusCodes.Status400BadRequest)]
    [ProducesResponseType(StatusCodes.Status404NotFound)]
    public async Task<ActionResult<LoanDetailsDto>> Create(CreateLoanDto dto, CancellationToken ct)
    {
        if (!await _db.Readers.AnyAsync(r => r.Id == dto.ReaderId, ct))
        {
            throw new NotFoundException("Читач", dto.ReaderId);
        }

        var loan = new Loan
        {
            ReaderId = dto.ReaderId,
            IssueDate = dto.IssueDate,
            DueDate = dto.DueDate,
            CreatedAt = DateTime.UtcNow,
            Status = LoanStatus.New,
        };
        _db.Loans.Add(loan);
        await _db.SaveChangesAsync(ct);

        return CreatedAtAction(nameof(GetById), new { id = loan.Id }, await LoadDetailsAsync(loan.Id, ct));
    }

    // POST /api/loans/5/books
    [HttpPost("{id:int}/books")]
    [ProducesResponseType(StatusCodes.Status201Created)]
    [ProducesResponseType(StatusCodes.Status400BadRequest)]
    [ProducesResponseType(StatusCodes.Status404NotFound)]
    [ProducesResponseType(StatusCodes.Status409Conflict)]
    public async Task<ActionResult<LoanItemDto>> AddItem(int id, AddLoanItemDto dto, CancellationToken ct)
    {
        var loan = await FindLoanAsync(id, ct);
        EnsureItemsEditable(loan);

        var book = await _db.Books.FindAsync([dto.BookId], ct)
            ?? throw new NotFoundException("Книга", dto.BookId);

        // У варіантах тут же копіюється ціна: UnitPrice = product.Price
        var item = new LoanItem { LoanId = loan.Id, BookId = book.Id, Quantity = dto.Quantity };
        _db.LoanItems.Add(item);
        await _db.SaveChangesAsync(ct);

        // Окремого GET для позиції немає, тому Location вказує на видачу
        return CreatedAtAction(nameof(GetById), new { id = loan.Id },
            new LoanItemDto(item.Id, book.Id, book.Title, item.Quantity));
    }

    // PUT /api/loans/5/books/12
    [HttpPut("{id:int}/books/{lineId:int}")]
    [ProducesResponseType(StatusCodes.Status204NoContent)]
    [ProducesResponseType(StatusCodes.Status400BadRequest)]
    [ProducesResponseType(StatusCodes.Status404NotFound)]
    [ProducesResponseType(StatusCodes.Status409Conflict)]
    public async Task<IActionResult> UpdateItem(int id, int lineId, UpdateLoanItemDto dto, CancellationToken ct)
    {
        var loan = await FindLoanAsync(id, ct);
        EnsureItemsEditable(loan);

        var item = await FindItemAsync(loan.Id, lineId, ct);
        item.Quantity = dto.Quantity;
        await _db.SaveChangesAsync(ct);
        return NoContent();
    }

    // DELETE /api/loans/5/books/12
    [HttpDelete("{id:int}/books/{lineId:int}")]
    [ProducesResponseType(StatusCodes.Status204NoContent)]
    [ProducesResponseType(StatusCodes.Status404NotFound)]
    [ProducesResponseType(StatusCodes.Status409Conflict)]
    public async Task<IActionResult> RemoveItem(int id, int lineId, CancellationToken ct)
    {
        var loan = await FindLoanAsync(id, ct);
        EnsureItemsEditable(loan);

        var item = await FindItemAsync(loan.Id, lineId, ct);
        _db.LoanItems.Remove(item);
        await _db.SaveChangesAsync(ct);
        return NoContent();
    }

    // POST /api/loans/5/issue — New → Issued
    [HttpPost("{id:int}/issue")]
    [ProducesResponseType(StatusCodes.Status204NoContent)]
    [ProducesResponseType(StatusCodes.Status404NotFound)]
    [ProducesResponseType(StatusCodes.Status409Conflict)]
    public Task<IActionResult> Issue(int id, CancellationToken ct) =>
        ChangeStatusAsync(id, [LoanStatus.New], LoanStatus.Issued, ct);

    // POST /api/loans/5/return — Issued → Returned (атрибути — як в Issue)
    [HttpPost("{id:int}/return")]
    public Task<IActionResult> Return(int id, CancellationToken ct) =>
        ChangeStatusAsync(id, [LoanStatus.Issued], LoanStatus.Returned, ct);

    // POST /api/loans/5/cancel — New → Cancelled (атрибути — як в Issue)
    [HttpPost("{id:int}/cancel")]
    public Task<IActionResult> Cancel(int id, CancellationToken ct) =>
        ChangeStatusAsync(id, [LoanStatus.New], LoanStatus.Cancelled, ct);

    // ---- Допоміжні методи ----

    private async Task<LoanDetailsDto?> LoadDetailsAsync(int id, CancellationToken ct)
    {
        return await _db.Loans
            .Where(l => l.Id == id)
            .Select(l => new LoanDetailsDto(
                l.Id, l.ReaderId, l.Reader.FullName, l.IssueDate, l.DueDate, l.CreatedAt, l.Status,
                l.Items
                    .OrderBy(i => i.Id)
                    .Select(i => new LoanItemDto(i.Id, i.BookId, i.Book.Title, i.Quantity))
                    .ToList()))
            .FirstOrDefaultAsync(ct);
    }

    private async Task<Loan> FindLoanAsync(int id, CancellationToken ct)
    {
        return await _db.Loans.FindAsync([id], ct)
            ?? throw new NotFoundException("Видача", id);
    }

    // Позиція шукається за парою (видача, позиція): позиція іншої видачі дає 404
    private async Task<LoanItem> FindItemAsync(int loanId, int lineId, CancellationToken ct)
    {
        return await _db.LoanItems.FirstOrDefaultAsync(i => i.Id == lineId && i.LoanId == loanId, ct)
            ?? throw new NotFoundException("Позиція видачі", lineId);
    }

    private static void EnsureItemsEditable(Loan loan)
    {
        if (loan.Status != LoanStatus.New)
        {
            throw new ConflictException(
                $"Книги можна змінювати лише у видачі зі статусом New, поточний статус — {loan.Status}");
        }
    }

    private async Task<IActionResult> ChangeStatusAsync(
        int id, LoanStatus[] allowedFrom, LoanStatus to, CancellationToken ct)
    {
        var loan = await FindLoanAsync(id, ct);
        if (!allowedFrom.Contains(loan.Status))
        {
            throw new ConflictException($"Перехід {loan.Status} → {to} недопустимий");
        }

        loan.Status = to;
        await _db.SaveChangesAsync(ct);
        return NoContent();
    }
}
```

## Порядок виконання

**Етап 1. Помилки й валідація**

1. Створити винятки й `AppExceptionHandler`, зареєструвати обробник у `Program.cs` (приклади №1 і №2). Перевірити: тимчасово кинути `NotFoundException` в одному з методів і подивитися відповідь у Scalar.
2. Додати атрибути валідації на `SaveXxxDto` групи й елемента за правилами свого варіанта. Перевірити в Scalar відповідь `400`.
3. У контролерах ПР №5 замінити `return NotFound()` і `return Conflict(...)` на винятки, додати перевірку існування групи в створенні й зміні елемента (приклад №3). Перевірити `404` для неіснуючої групи в тілі запиту.

**Етап 2. Каталог**

4. Описати `PageQuery`, `PagedResult<T>` і `ToPagedResultAsync` (приклад №4).
5. Переписати `GET` списку елементів і `GET` за id з новими DTO, фільтрами й сортуванням свого варіанта (приклад №5).

**Етап 3. Операції**

6. Підключити `JsonStringEnumConverter` (приклад №2) і описати DTO операції свого варіанта (приклад №6).
7. Створити контролер операції: список, деталі, створення (приклад №7).
8. Додати ендпоінти позицій. Перевірити `404` для позиції іншої операції і `409` для операції в «закритому» статусі.
9. Додати дії зі статусом. Пройти в Scalar увесь шлях операції: створити → додати позиції → кожна дія → спроба недопустимого переходу.

**Наприкінці**

10. Переконатися, що всі методи мають `[ProducesResponseType]`, і закомітити проєкт у Git. Якщо під час перевірок дані в `app.db` зіпсовано, досить скопіювати файл з kit заново.

## Варіанти завдань

Варіант той самий, що й у ПР №5. Сутності, статуси й таблиці операцій уже є в kit, проєкт DAL змінювати не потрібно.

Спільні правила для всіх варіантів:

- Усі списки приймають `page` (від 1), `pageSize` (1–50, типово 10) і `desc`. У таблицях нижче ці параметри не повторюються.
- Назва групи — 2–100 символів, опис — до 500 символів.
- Посилання в тілі запиту на неіснуючий запис (група, елемент, клієнт) — `404`.
- Нова операція отримує початковий статус і `CreatedAt = DateTime.UtcNow`. Клієнт їх не передає.
- Ціна в позиції копіюється з елемента каталогу під час додавання. Пізніша зміна ціни в каталозі не змінює вже створених позицій.
- Створення операції повертає `201` з деталями операції, додавання позиції — `201` з позицією, зміна й видалення позиції та дії зі статусом — `204`.

### Варіант 1. Інтернет-магазин

Покупець оформлює замовлення з товарів, менеджер підтверджує й відправляє його.

**Kit:** `Customer` (клієнт), `Order` (замовлення), `OrderItem` (позиція: `ProductId`, `Quantity`, `UnitPrice`). Статуси `OrderStatus`: New → Confirmed → Shipped; New або Confirmed → Cancelled. Позиції змінюються лише в New.

| Ендпоінт | Параметри або тіло | Відповідь |
|---|---|---|
| `GET /api/products` | `categoryId`, `search`, `sortBy`: `name`, `price` | `ProductListItemDto`: категорія, артикул, назва, ціна, залишок |
| `GET /api/products/{id}` | | `ProductDetailsDto` з назвою категорії |
| `GET /api/orders` | `status`, `customerId`; сортування за `CreatedAt` | `OrderListItemDto`: клієнт, дата, статус, кількість позицій, сума |
| `GET /api/orders/{id}` | | `OrderDetailsDto`: позиції (товар, кількість, ціна, сума позиції) і загальна сума |
| `POST /api/orders` | `customerId` | |
| `POST /api/orders/{id}/items` | `productId`, `quantity` | |
| `PUT /api/orders/{id}/items/{lineId}` | `quantity` | |
| `DELETE /api/orders/{id}/items/{lineId}` | | |
| `POST /api/orders/{id}/confirm` | | New → Confirmed |
| `POST /api/orders/{id}/ship` | | Confirmed → Shipped |
| `POST /api/orders/{id}/cancel` | | New, Confirmed → Cancelled |

**Валідація:** назва товару 2–100 символів; `Price` > 0; `Stock` ≥ 0; `Sku` за шаблоном `^[A-Z0-9-]{3,20}$`; `Quantity` 1–100.

**Граничний випадок для обробки:** скасування замовлення в статусі Shipped і додавання товару в підтверджене замовлення мають повернути `409`, а замовлення не повинне змінитися.

### Варіант 2. Готель

Гість бронює номери на період, адміністратор рецепції заселяє й виселяє гостя.

**Kit:** `Guest` (гість), `Booking` (бронювання: `CheckIn`, `CheckOut` типу `DateOnly`), `BookingRoom` (номер у бронюванні: `RoomId`, `GuestsCount`, `PricePerNight`). Статуси `BookingStatus`: Booked → CheckedIn → CheckedOut; Booked → Cancelled. Номери в бронюванні змінюються лише в Booked.

| Ендпоінт | Параметри або тіло | Відповідь |
|---|---|---|
| `GET /api/rooms` | `roomTypeId`, `minCapacity`, `sortBy`: `pricePerNight`, `floor` | `RoomListItemDto`: номер кімнати, тип, поверх, ціна за ніч, місткість |
| `GET /api/rooms/{id}` | | `RoomDetailsDto` з назвою типу |
| `GET /api/bookings` | `status`, `guestId`; сортування за `CheckIn` | `BookingListItemDto`: гість, дати, ночі, кількість номерів, сума, статус |
| `GET /api/bookings/{id}` | | `BookingDetailsDto`: номери (номер кімнати, тип, гостей, ціна за ніч) і сума |
| `POST /api/bookings` | `guestId`, `checkIn`, `checkOut` | |
| `POST /api/bookings/{id}/rooms` | `roomId`, `guestsCount` | |
| `PUT /api/bookings/{id}/rooms/{lineId}` | `guestsCount` | |
| `DELETE /api/bookings/{id}/rooms/{lineId}` | | |
| `POST /api/bookings/{id}/check-in` | | Booked → CheckedIn |
| `POST /api/bookings/{id}/check-out` | | CheckedIn → CheckedOut |
| `POST /api/bookings/{id}/cancel` | | Booked → Cancelled |

**Валідація:** `Number` за шаблоном `^\d{3,4}$`; `Floor` 0–50; `PricePerNight` > 0; `Capacity` 1–6; `GuestsCount` 1–10; `CheckOut` пізніше за `CheckIn` (`IValidatableObject`, приклад №6).

**Рекомендація:** кількість ночей і суму надійніше рахувати в C# після `ToListAsync`. У проєкції вибрати дати й суму цін за ніч (`Rooms.Sum(r => r.PricePerNight)`), потім ночі = `CheckOut.DayNumber - CheckIn.DayNumber`.

**Граничний випадок для обробки:** бронювання з `checkOut`, що дорівнює `checkIn` або раніше за нього, дає `400` з помилкою для поля `CheckOut`.

### Варіант 3. Автосервіс

Клієнт приїжджає на ремонт: створюється замовлення на ремонт, майстер додає роботи, виконує їх, клієнт оплачує.

**Kit:** `Client` (клієнт), `WorkOrder` (замовлення на ремонт: `CarModel`, `PlateNumber`), `WorkOrderLine` (робота: `ServiceId`, `Price`, `Comment`). Статуси `WorkOrderStatus`: New → InProgress → Done → Paid; New або InProgress → Cancelled. Роботи змінюються в New і InProgress.

| Ендпоінт | Параметри або тіло | Відповідь |
|---|---|---|
| `GET /api/services` | `categoryId`, `search`, `sortBy`: `price`, `normHours` | `ServiceListItemDto`: код, назва, категорія, ціна, нормогодини |
| `GET /api/services/{id}` | | `ServiceDetailsDto` з назвою категорії |
| `GET /api/work-orders` | `status`, `plateNumber`; сортування за `CreatedAt` | `WorkOrderListItemDto`: клієнт, авто, держномер, статус, кількість робіт, сума |
| `GET /api/work-orders/{id}` | | `WorkOrderDetailsDto`: роботи (код і назва послуги, ціна, коментар) і сума |
| `POST /api/work-orders` | `clientId`, `carModel`, `plateNumber` | |
| `POST /api/work-orders/{id}/services` | `serviceId`, `comment` | |
| `PUT /api/work-orders/{id}/services/{lineId}` | `comment` | |
| `DELETE /api/work-orders/{id}/services/{lineId}` | | |
| `POST /api/work-orders/{id}/start` | | New → InProgress |
| `POST /api/work-orders/{id}/complete` | | InProgress → Done |
| `POST /api/work-orders/{id}/pay` | | Done → Paid |
| `POST /api/work-orders/{id}/cancel` | | New, InProgress → Cancelled |

**Валідація:** `Code` за шаблоном `^[A-Z]{2}-\d{3}$`; `Price` > 0; `NormHours` 0,1–40; `PlateNumber` за шаблоном `^[A-ZА-ЯІЇЄ]{2}\d{4}[A-ZА-ЯІЇЄ]{2}$`; `CarModel` 2–100 символів; `Comment` до 500 символів.

**Рекомендація:** фільтр `plateNumber` зручно робити за точним збігом після `Trim().ToUpper()`.

**Граничний випадок для обробки:** роботи змінюються у двох статусах, New і InProgress. Потрібно перевірити обидва (`201`/`204`) і хоча б один заборонений (`409`).

### Варіант 4. Доставка їжі

Клієнт збирає замовлення зі страв, оператор передає його на кухню, потім кур'єру.

**Kit:** `Customer` (клієнт: `DefaultAddress`), `Order` (замовлення: `DeliveryAddress`), `OrderItem` (позиція: `DishId`, `Quantity`, `UnitPrice`). Статуси `OrderStatus`: New → Cooking → OnTheWay → Delivered; New → Cancelled. Позиції змінюються лише в New.

| Ендпоінт | Параметри або тіло | Відповідь |
|---|---|---|
| `GET /api/dishes` | `restaurantId`, `search`, `onlyAvailable`, `sortBy`: `name`, `price` | `DishListItemDto`: назва, ресторан, ціна, вага, доступність |
| `GET /api/dishes/{id}` | | `DishDetailsDto` з назвою ресторану |
| `GET /api/orders` | `status`, `restaurantId`; сортування за `CreatedAt` | `OrderListItemDto`: клієнт, ресторан, дата, статус, сума |
| `GET /api/orders/{id}` | | `OrderDetailsDto`: страви (назва, кількість, ціна, сума позиції), адреса, загальна сума |
| `POST /api/orders` | `customerId`, `deliveryAddress` | |
| `POST /api/orders/{id}/items` | `dishId`, `quantity` | |
| `PUT /api/orders/{id}/items/{lineId}` | `quantity` | |
| `DELETE /api/orders/{id}/items/{lineId}` | | |
| `POST /api/orders/{id}/start-cooking` | | New → Cooking |
| `POST /api/orders/{id}/dispatch` | | Cooking → OnTheWay |
| `POST /api/orders/{id}/deliver` | | OnTheWay → Delivered |
| `POST /api/orders/{id}/cancel` | | New → Cancelled |

**Валідація:** назва страви й ресторану 2–100 символів; `Price` > 0; `WeightGrams` 1–5000; `MinOrderAmount` ≥ 0; `Quantity` 1–20; `DeliveryAddress` 5–200 символів, якщо передано.

**Рекомендація:** ресторану в замовленні немає окремим полем, його визначають за стравами: `o.Items.Select(i => i.Dish.Restaurant.Name).FirstOrDefault()`, а фільтр — `o.Items.Any(i => i.Dish.RestaurantId == query.RestaurantId)`. У порожнього замовлення ресторан — `null`.

**Граничний випадок для обробки:** без `deliveryAddress` (`null`) замовлення отримує адресу з профілю клієнта (`DefaultAddress`). Порожній рядок або рядок з 1–4 символів дає `400`.

## Вимоги до звіту

Звіт з практичної роботи оформлюється у вигляді документа (PDF/DOCX) та має містити:

- титульний аркуш;
- тему, мету та номер варіанта завдання;
- таблицю ендпоінтів (метод, маршрут, опис, можливі коди відповіді);
- лістинг: `AppExceptionHandler`, DTO операції, контролер операції;
- знімки екрана Scalar:
  - список елементів каталогу з фільтром, сортуванням і другою сторінкою;
  - помилка валідації `400` з переліком полів;
  - `404` для посилання на неіснуючий запис у тілі запиту;
  - `409` для недопустимого переходу статусу;
  - деталі операції після додавання позицій;
  - граничний випадок варіанта;
- посилання на репозиторій GitHub;
- висновки (2–4 речення) щодо отриманих результатів.

## Контрольні питання

1. Чим відрізняються коди `400`, `404`, `409` і `422`? Наведіть приклади `400`, `404` і `409` зі свого варіанта. Для яких ситуацій призначено `422`?
2. Чому з цієї роботи контролер кидає винятки замість `return NotFound()`? Як `IExceptionHandler` перетворює виняток на відповідь?
3. Чому для `500` клієнту не показують повідомлення винятку? Навіщо обробнику `ILogger`?
4. Як атрибути DataAnnotations працюють разом з `[ApiController]`? Чи викликається метод контролера з некоректними даними?
5. Коли потрібен `IValidatableObject`? Чому перевірку існування запису в базі не роблять атрибутом валідації?
6. Навіщо кілька DTO для одного ресурсу? Чим `XxxListItemDto` відрізняється від `XxxDetailsDto`?
7. Як EF Core виконує проєкцію `Select` у DTO? Чому вираз у `Select` не виносять у звичайний метод?
8. Коли потрібен `AsNoTracking`, а коли він шкодить?
9. У якому порядку будується запит з фільтрами, сортуванням і пагінацією? Чому `CountAsync` викликається до `Skip`/`Take`?
10. Як ASP.NET Core заповнює об'єкт `[FromQuery]`? Що буде з параметрами, яких немає в запиті?
11. Чому id позиції в маршруті `/api/loans/5/books/12` не можна шукати без id операції?
12. Чому зміну статусу оформлюють окремими ендпоінтами-діями, а не `PUT` з новим значенням статусу?
13. Чому генератор OpenAPI не знає про коди помилок і як їх описати для Scalar?

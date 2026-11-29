# Практична робота №6. REST API: операції, валідація та обробка помилок

## Мета роботи

Навчитися проєктувати ендпоінти Web API під реальні сценарії клієнта: DTO під конкретний ендпоінт, пагінація, фільтрація й сортування колекцій, робота з пов'язаними записами та станом операції. Навчитися перевіряти вхідні дані на рівні API і централізовано перетворювати помилки на коректні коди статусу у форматі ProblemDetails.

## Загальні завдання (обов'язкові для будь-якого варіанта)

Робота продовжує проєкт ПР №5 у тому самому репозиторії й з тим самим варіантом. Data kit не змінюється: таблиці операцій уже є в `app.db`.

- Налаштувати серіалізацію `enum` у JSON рядками (`JsonStringEnumConverter`), щоб статус операції у відповідях мав вигляд `"New"`, а не `0`.
- Створити власні винятки `NotFoundException`, `ConflictException`, `BusinessRuleException` і обробник `IExceptionHandler`, що перетворює їх на `404`, `409` і `422` у форматі ProblemDetails, а решту винятків — на `500` без деталей, і записує помилки в журнал. Контролери не містять `try/catch`.
- Додати атрибути валідації (DataAnnotations) на всі DTO запитів, зокрема на `SaveXxxDto` з ПР №5. Некоректні дані дають `400` з переліком помилок.
- Замінити в контролерах ПР №5 `return NotFound()` і `return Conflict(...)` на винятки. Створення і зміна елемента з неіснуючою групою повертають `404`, а не `500`.
- Каталог: список елементів повертає `PagedResult<XxxListItemDto>` з пагінацією, фільтрами й сортуванням свого варіанта (параметри — одним об'єктом `[FromQuery]`), запит за id повертає `XxxDetailsDto` з назвою групи. Дані вибираються проєкцією `Select` прямо в DTO.
- Операції свого варіанта:
  - список з пагінацією, фільтрами й сортуванням (`XxxListItemDto` з назвою клієнта, кількістю позицій і сумою);
  - деталі за id (`XxxDetailsDto` з позиціями й назвами елементів);
  - створення операції;
  - додавання, зміна й видалення позиції; позиція, що належить іншій операції, дає `404`;
  - дії зі статусом свого варіанта і скасування.
- Перевірки: існування пов'язаних записів (`404`), допустимі переходи статусів (`409`), зміна позицій лише в дозволеному статусі (`409`).
- Описати можливі відповіді ендпоінтів через `ActionResult<T>` і `[ProducesResponseType]`, щоб вони відображалися в Scalar.
- Перевірити через Scalar успішні сценарії і кожен вид помилки: `400`, `404`, `409`.

Автентифікації в цій роботі ще немає: будь-хто може створити операцію для будь-якого клієнта і змінити будь-яку операцію. Це виправляє ПР №7. Правил предметної області (залишок на складі, зайнятість номера тощо) теж ще немає — їх додає ПР №8.

## Теоретичні відомості

Нижче — засоби ASP.NET Core та EF Core, які знадобляться для виконання цієї роботи (детальніше про кожен — за посиланням на MS Learn). Приклади, як і в ПР №5, наведено на домені «Бібліотека»: до авторів і книг додаються читачі й видачі книг.

### Ресурси, підресурси й дії зі станом

У ПР №5 кожен ресурс був незалежною таблицею. Операція складається з «шапки» і **позицій**, тому позиції оформлюються як **підресурс**: їхні адреси вкладені в адресу операції.

| Метод і маршрут | Що робить |
|---|---|
| `POST /api/loans/5/books` | додати книгу у видачу 5 |
| `PUT /api/loans/5/books/12` | змінити позицію 12 видачі 5 |
| `DELETE /api/loans/5/books/12` | видалити позицію 12 з видачі 5 |

`12` — це id **позиції** (рядка таблиці `LoanItems`), а не id книги. Адреса читається так: «позиція 12, яка належить видачі 5». Якщо позиція 12 існує, але належить іншій видачі, для клієнта за цією адресою нічого немає, тому відповідь — `404`.

**Зміна статусу** — це не просте редагування поля, а дія з правилами: видати можна лише нову видачу, повернути — лише видану. Тому статус не змінюють через `PUT` з довільним значенням, а виділяють кожну дію в окремий ендпоінт: `POST /api/loans/5/issue`, `POST /api/loans/5/return`, `POST /api/loans/5/cancel`. Кожен ендпоінт знає, з якого статусу дозволений перехід, і повертає `409`, якщо поточний статус не підходить.

[learn.microsoft.com/azure/architecture/best-practices/api-design](https://learn.microsoft.com/azure/architecture/best-practices/api-design)

### Коди статусу для помилок

| Код | Коли | Приклад |
|---|---|---|
| `400 Bad Request` | дані запиту некоректні за форматом | порожня назва, від'ємна кількість, дата повернення раніше за дату видачі |
| `404 Not Found` | запису за адресою або за id з тіла запиту немає | видачі 999 немає; `bookId` у тілі посилається на неіснуючу книгу |
| `409 Conflict` | запит суперечить поточному стану даних | повернути видачу, яку ще не видали; додати книгу у вже видану видачу; дублікат унікального значення |
| `422 Unprocessable Entity` | дані коректні, але порушують правило предметної області | у ПР №8: книг більше, ніж вільних примірників |
| `500 Internal Server Error` | помилка, яку сервер не передбачив | збій бази даних, помилка в коді |

`400` перевіряється до звернення до бази: дивляться лише на сам запит. `404` і `409` визначаються лише після того, як з бази отримано поточні дані. Відповідь `500` означає помилку сервера, а не клієнта, тому з цієї роботи всі передбачувані помилки мають отримувати свій код.

[developer.mozilla.org/uk/docs/Web/HTTP/Status](https://developer.mozilla.org/uk/docs/Web/HTTP/Status)

### DTO під конкретний ендпоінт

Базові DTO з ПР №5 повторювали поля сутності. Клієнту ж потрібні дані під конкретний екран, і тут таких DTO недостатньо. У таблиці книг клієнт хоче бачити ім'я автора, а не `AuthorId`, і без нього змушений робити окремий запит на кожен рядок. У таблиці видач потрібні ім'я читача й кількість книг, а не повний вміст кожної видачі.

Тому для одного ресурсу створюється кілька DTO, кожен під свій ендпоінт:

| DTO | Ендпоінт | Вміст |
|---|---|---|
| `BookListItemDto` | `GET /api/books` | рядок таблиці: назва, ім'я автора, рік |
| `BookDetailsDto` | `GET /api/books/{id}` | усі поля книги та ім'я автора |
| `LoanListItemDto` | `GET /api/loans` | рядок таблиці: читач, дати, статус, кількість книг |
| `LoanDetailsDto` | `GET /api/loans/{id}` | шапка видачі і список книг з назвами |
| `CreateLoanDto`, `AddLoanItemDto`, `UpdateLoanItemDto` | `POST`, `PUT` | лише ті поля, які клієнт має право передати |

**Проєкція (`Select`)** — DTO заповнюються прямо в запиті до бази. EF Core бачить, які поля потрібні, і генерує SQL, що читає лише їх. Для `b.Author.FullName` він сам додає `JOIN` з таблицею авторів, а для `l.Items.Count` — підзапит `COUNT`:

```csharp
var books = await _db.Books
    .Select(b => new BookListItemDto(b.Id, b.Title, b.Author.FullName, b.Year))
    .ToListAsync(ct);
// SELECT b.Id, b.Title, a.FullName, b.Year FROM Books AS b INNER JOIN Authors AS a ON ...
```

Вираз у `Select` треба писати прямо в запиті. Якщо винести його у звичайний метод, як `ToDto()` у ПР №5, EF Core не бачить, що всередині методу потрібен автор, не завантажує його, і `b.Author` виявляється `null`.

**Відстеження змін і `AsNoTracking`** — EF Core відстежує кожну завантажену **сутність**, щоб потім зберегти її зміни. Результат проєкції в DTO не є сутністю і не відстежується. `AsNoTracking()` потрібен там, де завантажуються самі сутності лише для читання: він вимикає відстеження і зменшує витрати пам'яті. У запитах на зміну (`PUT`, дії зі статусом) `AsNoTracking` використовувати не можна, інакше `SaveChangesAsync` не помітить змін.

[learn.microsoft.com/ef/core/querying/related-data](https://learn.microsoft.com/ef/core/querying/related-data/) · [learn.microsoft.com/ef/core/querying/tracking](https://learn.microsoft.com/ef/core/querying/tracking)

### Пагінація, фільтрація і сортування

Таблиця може містити тисячі записів, і повертати їх усі одним запитом не можна. **Пагінація** ділить результат на сторінки: клієнт передає номер сторінки й розмір, а сервер повертає лише потрібну частину і загальну кількість записів, щоб клієнт міг показати перемикач сторінок.

```csharp
public record PagedResult<T>(List<T> Items, int Page, int PageSize, int TotalCount)
{
    public int TotalPages => (int)Math.Ceiling(TotalCount / (double)PageSize);
}
```

Запит будується по кроках. Поки не викликано `ToListAsync` чи `CountAsync`, до бази нічого не надсилається, тому умови можна додавати в `if`:

1. **Фільтри** — `Where` для кожного переданого параметра.
2. **Загальна кількість** — `CountAsync` по відфільтрованому запиту, **до** `Skip`/`Take`.
3. **Сортування** — `OrderBy`/`OrderByDescending` і `ThenBy(x => x.Id)`, щоб порядок записів з однаковим значенням не змінювався між сторінками. Без сортування база може повертати рядки в довільному порядку, і записи «перескакуватимуть» між сторінками.
4. **Сторінка** — `Skip((page - 1) * pageSize).Take(pageSize)`.
5. **Проєкція** — `Select` у DTO і `ToListAsync`.

EF Core перекладає все це в один SQL-запит з `WHERE`, `ORDER BY` і `LIMIT ... OFFSET ...`.

**Пошук без урахування регістру** — `x.Title.ToLower().Contains(search.ToLower())`. Вбудована функція `lower()` у SQLite змінює регістр лише латинських літер, але в kit для цього підключено обробник (`SqliteUnicodeInterceptor`), тому пошук працює для будь-якої мови: «ноутбук» знаходить і «Ноутбук».

**Об'єкт запиту з `[FromQuery]`** — замість п'яти окремих параметрів методу контролер приймає один клас, властивості якого заповнюються з рядка запиту: `GET /api/books?authorId=3&search=кобзар&sortBy=year&desc=true&page=2`. На властивості цього класу можна ставити атрибути валідації, як на DTO тіла запиту.

```csharp
public class PageQuery
{
    [Range(1, int.MaxValue)]
    public int Page { get; set; } = 1;

    [Range(1, 50)]
    public int PageSize { get; set; } = 10;
}

public class BookQuery : PageQuery
{
    public int? AuthorId { get; set; }

    [StringLength(100)]
    public string? Search { get; set; }

    [RegularExpression("^(title|year)$")]
    public string? SortBy { get; set; }

    public bool Desc { get; set; }
}

[HttpGet]
public async Task<ActionResult<PagedResult<BookListItemDto>>> GetAll([FromQuery] BookQuery query, CancellationToken ct)
```

Параметри, яких немає в рядку запиту, лишаються зі значеннями за замовчуванням: `Page = 1`, `PageSize = 10`, решта — `null` або `false`.

[learn.microsoft.com/ef/core/querying/pagination](https://learn.microsoft.com/ef/core/querying/pagination) · [learn.microsoft.com/aspnet/core/mvc/models/model-binding](https://learn.microsoft.com/aspnet/core/mvc/models/model-binding)

### Валідація вхідних даних

**DataAnnotations** — атрибути з простору імен `System.ComponentModel.DataAnnotations`, що описують вимоги до полів DTO:

| Атрибут | Перевірка |
|---|---|
| `[Required]` | значення передано і рядок не порожній |
| `[StringLength(100, MinimumLength = 2)]` | довжина рядка |
| `[Range(1, 10)]` | число в межах (для `decimal` — `[Range(0.01, 1_000_000)]`) |
| `[RegularExpression("^[A-Z0-9-]{3,20}$")]` | рядок відповідає шаблону |
| `[EmailAddress]`, `[Phone]` | формат email або телефону |

У `record` атрибути ставляться прямо перед параметрами:

```csharp
public record SaveBookDto(
    [Range(1, int.MaxValue)] int AuthorId,
    [RegularExpression(@"^\d{13}$")] string Isbn,
    [StringLength(200, MinimumLength = 1)] string Title,
    [Range(1450, 2100)] int Year,
    [Range(0, 1000)] int TotalCopies);
```

Поле рядкового типу без `?` (`string Title`) ASP.NET Core вважає обов'язковим і без `[Required]`, бо в проєкті ввімкнено nullable reference types. Поле `string? Description` необов'язкове.

**Автоматична відповідь 400** — завдяки `[ApiController]` метод контролера навіть не викликається, якщо дані не пройшли перевірку. Клієнт отримує ProblemDetails з переліком помилок за полями:

```json
{
  "type": "https://tools.ietf.org/html/rfc9110#section-15.5.1",
  "title": "One or more validation errors occurred.",
  "status": 400,
  "errors": {
    "Title": ["The field Title must be a string with a minimum length of 1 and a maximum length of 200."],
    "Year": ["The field Year must be between 1450 and 2100."]
  }
}
```

Текст помилки можна задати українською через параметр `ErrorMessage`: `[Range(1, 5, ErrorMessage = "Кількість має бути від 1 до 5")]`.

**`IValidatableObject`** — для правил, що залежать від кількох полів одразу. DTO реалізує метод `Validate`, який повертає помилки. Він викликається лише тоді, коли всі атрибути вже пройшли перевірку:

```csharp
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
```

**Що не належить до валідації.** Атрибути перевіряють лише сам запит. Чи існує читач з `ReaderId = 42`, атрибут не знає: це з'ясовується запитом до бази в контролері і дає `404`, а не `400`.

[learn.microsoft.com/aspnet/core/mvc/models/validation](https://learn.microsoft.com/aspnet/core/mvc/models/validation)

### Власні винятки і централізована обробка помилок

У ПР №5 контролер сам повертав `NotFound()` чи `Conflict(...)`. Коли перевірок стає багато, кожен метод обростає однаковими `if`, а помилки з різних методів мають різний вигляд. Тому з цієї роботи контролер лише **кидає виняток**, що описує ситуацію, а перетворенням винятку на HTTP-відповідь займається один клас для всього застосунку.

**Власні винятки** — класи, похідні від `Exception`, як у ПР №2. Тип винятку визначає код статусу, а повідомлення стає полем `detail` відповіді:

```csharp
throw new NotFoundException("Книга", dto.BookId);                    // 404: "Книга з id 42 не знайдено"
throw new ConflictException("Повернути можна лише видану видачу");   // 409
```

**`IExceptionHandler`** — інтерфейс обробника винятків. Middleware `UseExceptionHandler` з ПР №5 перехоплює будь-який необроблений виняток і передає його зареєстрованим обробникам. Метод `TryHandleAsync` повертає `true`, якщо обробник сам сформував відповідь. Обробник:

- за типом винятку визначає код статусу і заголовок;
- записує подію в журнал: передбачувані помилки — рівнем `Warning`, непередбачені — `Error` разом зі стеком викликів;
- формує відповідь через `IProblemDetailsService`, щоб вона мала той самий формат ProblemDetails, що й помилки валідації;
- для `500` не показує клієнту повідомлення винятку: воно може містити SQL чи інші внутрішні подробиці.

Обробник реєструється в `Program.cs` разом з `AddProblemDetails`:

```csharp
builder.Services.AddProblemDetails();
builder.Services.AddExceptionHandler<AppExceptionHandler>();
// ...
app.UseExceptionHandler();
```

У .NET 10 middleware не записує в журнал виняток, який обробив власний обробник (метод повернув `true`). Тому журналювання має бути в самому обробнику, інакше про помилки `500` ніхто не дізнається.

Після цього в контролерах немає `try/catch`: виняток перериває метод у місці, де виявлено помилку, а обробник гарантує, що клієнт отримає правильний код і зрозумілий опис.

[learn.microsoft.com/aspnet/core/fundamentals/error-handling-api](https://learn.microsoft.com/aspnet/core/fundamentals/error-handling-api) · [learn.microsoft.com/aspnet/core/fundamentals/error-handling](https://learn.microsoft.com/aspnet/core/fundamentals/error-handling)

### `enum` у JSON

Статус у kit — це `enum`. Типово `System.Text.Json` записує `enum` числом (`"status": 1`), і клієнт мусить знати, що `1` означає `Issued`. `JsonStringEnumConverter` записує й читає `enum` рядками (`"status": "Issued"`). Підключається один раз для всіх контролерів:

```csharp
builder.Services.AddControllers()
    .AddJsonOptions(options =>
        options.JsonSerializerOptions.Converters.Add(new JsonStringEnumConverter()));
```

У рядку запиту (`?status=Issued`) ASP.NET Core розпізнає назву значення `enum` і без цього налаштування, регістр не має значення.

[learn.microsoft.com/dotnet/standard/serialization/system-text-json/customize-properties#enums-as-strings](https://learn.microsoft.com/dotnet/standard/serialization/system-text-json/customize-properties#enums-as-strings)

### Опис відповідей для Scalar

Scalar показує лише те, що знає опис OpenAPI. Тип успішної відповіді генератор бере з `ActionResult<T>`, а про коди помилок він не знає, бо вони з'являються з винятків. Можливі відповіді описують атрибутом `[ProducesResponseType]`:

```csharp
[HttpGet("{id:int}")]
[ProducesResponseType(StatusCodes.Status200OK)]
[ProducesResponseType(StatusCodes.Status404NotFound)]
public async Task<ActionResult<LoanDetailsDto>> GetById(int id, CancellationToken ct)
```

Для коду `200` тип тіла береться з `ActionResult<LoanDetailsDto>`, а для кодів помилок у контролері з `[ApiController]` — `ProblemDetails`.

[learn.microsoft.com/aspnet/core/web-api/action-return-types](https://learn.microsoft.com/aspnet/core/web-api/action-return-types) · [learn.microsoft.com/aspnet/core/fundamentals/openapi/include-metadata](https://learn.microsoft.com/aspnet/core/fundamentals/openapi/include-metadata)

### Типові помилки

- **`NullReferenceException` у `Select`** — проєкцію винесено в метод (`.Select(b => b.ToListItemDto())`), і EF Core не завантажив пов'язаний запис. Вираз у `Select` пишеться прямо в запиті.
- **`ToListAsync` до `Where` чи `Skip`** — уся таблиця завантажується в пам'ять і фільтрується вже там. `ToListAsync` викликається останнім.
- **`CountAsync` після `Skip`/`Take`** — загальна кількість дорівнює розміру сторінки. Кількість рахують по відфільтрованому запиту до пагінації.
- **`Skip`/`Take` без `OrderBy`** — EF Core видає попередження, а записи можуть повторюватися на різних сторінках.
- **Пошук позиції лише за `lineId`** — `FindAsync([lineId])` знайде позицію іншої операції, і її буде змінено через чужу адресу. Позицію шукають за парою: `i.Id == lineId && i.LoanId == id`.
- **`throw new Exception(...)`** замість власного винятку — клієнт отримує `500` замість `404` чи `409`.
- **`try/catch` у контролері** — помилка «з'їдається» або перетворюється на відповідь вручну, і формат відповідей знову різниться. Перехоплює винятки лише обробник.
- **Статус числом у JSON** — не підключено `JsonStringEnumConverter`.
- **`AsNoTracking` перед зміною запису** — `SaveChangesAsync` нічого не зберігає, бо EF Core не відстежує отриману сутність.
- **Вставка дубліката, яку не перевірили заздалегідь** — унікальний індекс у базі дає `DbUpdateException` і `500`. Передбачувані дублікати перевіряються `AnyAsync` до `SaveChangesAsync` і дають `409`.

## Приклади коду (для орієнтиру — не є готовим розв'язком варіанта)

Фрагменти продовжують домен «Бібліотека» з ПР №5. Крім авторів і книг, у бібліотеки є читачі (`Reader`, профіль) і видачі (`Loan`, операція), а книги у видачі (`LoanItem`) — це позиції операції. Будова така сама, як у kit варіантів.

```csharp
// Сутності бібліотеки — для довідки
public enum LoanStatus
{
    New,       // видача формується, книги можна додавати й видаляти
    Issued,    // книги видано читачеві
    Returned,  // книги повернуто
    Cancelled  // видачу скасовано до видачі книг
}
// New → Issued → Returned; New → Cancelled

public class Reader
{
    public int Id { get; set; }
    public int? UserId { get; set; }
    public string FullName { get; set; } = string.Empty;
    public string Phone { get; set; } = string.Empty;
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

Нові файли в API-проєкті:

```
Library.Api/
├── Controllers/
│   ├── AuthorsController.cs
│   ├── BooksController.cs        ← змінено: список, деталі, винятки
│   └── LoansController.cs        ← новий
├── Dtos/
│   ├── AuthorDtos.cs
│   ├── BookDtos.cs               ← додано BookListItemDto, BookDetailsDto, BookQuery
│   ├── LoanDtos.cs               ← новий
│   └── Paging.cs                 ← PageQuery, PagedResult<T>
├── Errors/
│   ├── AppExceptions.cs          ← NotFoundException, ConflictException, BusinessRuleException
│   └── AppExceptionHandler.cs
├── Extensions/
│   └── QueryableExtensions.cs    ← ToPagedResultAsync
└── Program.cs
```

### 1. Власні винятки й обробник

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

// У цій роботі не використовується: знадобиться для правил предметної області в ПР №8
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

Відповідь на `GET /api/loans/999`:

```json
{
  "type": "https://tools.ietf.org/html/rfc9110#section-15.5.5",
  "title": "Запис не знайдено",
  "status": 404,
  "detail": "Видача з id 999 не знайдено",
  "traceId": "00-6f1c...-01"
}
```

### 2. Зміни в `Program.cs`

Порівняно з ПР №5 додаються виклики `AddJsonOptions` і `AddExceptionHandler` та два `using`. Решта лишається без змін.

```csharp
using System.Text.Json.Serialization;
using Library.Api.Errors;
using Library.DAL.Data;
using Microsoft.EntityFrameworkCore;
using Scalar.AspNetCore;

namespace Library.Api;

public class Program
{
    public static void Main(string[] args)
    {
        var builder = WebApplication.CreateBuilder(args);

        builder.Services.AddControllers()
            .AddJsonOptions(options =>
                options.JsonSerializerOptions.Converters.Add(new JsonStringEnumConverter()));
        builder.Services.AddOpenApi();
        builder.Services.AddProblemDetails();
        builder.Services.AddExceptionHandler<AppExceptionHandler>();
        builder.Services.AddDbContext<AppDbContext>(options =>
            options.UseSqlite(builder.Configuration.GetConnectionString("Default")));

        var app = builder.Build();

        app.UseExceptionHandler();

        if (app.Environment.IsDevelopment())
        {
            app.MapOpenApi();
            app.MapScalarApiReference();
        }

        app.UseHttpsRedirection();
        app.MapControllers();

        app.Run();
    }
}
```

### 3. Пагінація: `PagedResult<T>` і метод розширення

Пагінація однакова для всіх списків, тому її зручно винести в метод розширення над `IQueryable<T>`. Запит, переданий у метод, уже має бути відфільтрований і відсортований.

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

### 4. Каталог: список з фільтрами, деталі, перевірка посилань

DTO каталогу. `BookDto` і `SaveBookDto` з ПР №5 лишаються: `BookDto` повертає `POST`, а `SaveBookDto` отримує атрибути валідації.

```csharp
using System.ComponentModel.DataAnnotations;

namespace Library.Api.Dtos;

public record BookListItemDto(int Id, string Title, string AuthorName, int Year, int TotalCopies);

public record BookDetailsDto(int Id, string Isbn, string Title, int Year, int TotalCopies, int AuthorId, string AuthorName);

public record SaveBookDto(
    [Range(1, int.MaxValue)] int AuthorId,
    [RegularExpression(@"^\d{13}$", ErrorMessage = "ISBN має містити 13 цифр")] string Isbn,
    [StringLength(200, MinimumLength = 1)] string Title,
    [Range(1450, 2100)] int Year,
    [Range(0, 1000)] int TotalCopies);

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

Методи `BooksController`, що змінилися. Метод `Update` перевіряє автора так само, як `Create`.

```csharp
// GET /api/books?authorId=3&search=кобзар&sortBy=year&desc=true&page=1&pageSize=10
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

У `GetById` запит повертає `BookDetailsDto?`. Якщо книги немає, `?? throw` кидає виняток, інакше DTO повертається з кодом `200`.

### 5. DTO операції

```csharp
using System.ComponentModel.DataAnnotations;
using Library.DAL.Entities;

namespace Library.Api.Dtos;

// Рядок таблиці видач
public record LoanListItemDto(
    int Id, string ReaderName, DateOnly IssueDate, DateOnly DueDate,
    LoanStatus Status, int BooksCount, int CopiesCount);

// Позиція у деталях видачі
public record LoanItemDto(int Id, int BookId, string BookTitle, int Quantity);

// Видача з усіма книгами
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

        if (DueDate.DayNumber - IssueDate.DayNumber > 60)
        {
            yield return new ValidationResult(
                "Книги видаються не більше ніж на 60 днів", [nameof(DueDate)]);
        }
    }
}

public record AddLoanItemDto(
    [Range(1, int.MaxValue)] int BookId,
    [Range(1, 5, ErrorMessage = "Кількість примірників має бути від 1 до 5")] int Quantity);

public record UpdateLoanItemDto(
    [Range(1, 5, ErrorMessage = "Кількість примірників має бути від 1 до 5")] int Quantity);
```

Сума операції в бібліотеці не потрібна, а у варіантах вона рахується так само, як `CopiesCount`: `o.Items.Sum(i => i.Quantity * i.UnitPrice)`. Суму не зберігають у таблиці, а рахують у проєкції.

### 6. Повний скелет — контролер операції

Контролер видач. Разом із прикладами №1–5 він утворює робочий проєкт. Спільні кроки (знайти видачу, перевірити статус, змінити статус) винесено в приватні методи наприкінці класу.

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
            ? loans.OrderByDescending(l => l.IssueDate).ThenByDescending(l => l.Id)
            : loans.OrderBy(l => l.IssueDate).ThenBy(l => l.Id);

        return await loans
            .Select(l => new LoanListItemDto(
                l.Id,
                l.Reader.FullName,
                l.IssueDate,
                l.DueDate,
                l.Status,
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

        var details = await LoadDetailsAsync(loan.Id, ct);
        return CreatedAtAction(nameof(GetById), new { id = loan.Id }, details);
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

        // Окремого GET для позиції немає, тому Location вказує на видачу, що її містить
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

    // POST /api/loans/5/return — Issued → Returned
    [HttpPost("{id:int}/return")]
    [ProducesResponseType(StatusCodes.Status204NoContent)]
    [ProducesResponseType(StatusCodes.Status404NotFound)]
    [ProducesResponseType(StatusCodes.Status409Conflict)]
    public Task<IActionResult> Return(int id, CancellationToken ct) =>
        ChangeStatusAsync(id, [LoanStatus.Issued], LoanStatus.Returned, ct);

    // POST /api/loans/5/cancel — New → Cancelled
    [HttpPost("{id:int}/cancel")]
    [ProducesResponseType(StatusCodes.Status204NoContent)]
    [ProducesResponseType(StatusCodes.Status404NotFound)]
    [ProducesResponseType(StatusCodes.Status409Conflict)]
    public Task<IActionResult> Cancel(int id, CancellationToken ct) =>
        ChangeStatusAsync(id, [LoanStatus.New], LoanStatus.Cancelled, ct);

    // ---- Допоміжні методи ----

    private async Task<LoanDetailsDto?> LoadDetailsAsync(int id, CancellationToken ct)
    {
        return await _db.Loans
            .Where(l => l.Id == id)
            .Select(l => new LoanDetailsDto(
                l.Id,
                l.ReaderId,
                l.Reader.FullName,
                l.IssueDate,
                l.DueDate,
                l.CreatedAt,
                l.Status,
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

Порядок перевірок у методах позицій однаковий: спочатку існування видачі (`404`), потім її статус (`409`), потім існування книги чи позиції (`404`). Клієнт, який звернувся до неіснуючої видачі, отримує `404` незалежно від того, що в тілі запиту.

## Порядок виконання

1. Підключити `JsonStringEnumConverter` (приклад коду №2). Створити винятки й `AppExceptionHandler` і зареєструвати обробник (приклади №1 і №2). Перевірити: тимчасово кинути `NotFoundException` в одному з методів і подивитися відповідь у Scalar, потім прибрати.
2. Додати атрибути валідації на `SaveXxxDto` групи й елемента за правилами свого варіанта. У контролерах ПР №5 замінити `return NotFound()` і `return Conflict(...)` на винятки, додати перевірку існування групи під час створення й зміни елемента.
3. Описати `PageQuery`, `PagedResult<T>` і `ToPagedResultAsync` (приклад №3).
4. Переписати `GET` списку елементів і `GET` за id з новими DTO, фільтрами й сортуванням свого варіанта (приклад №4). Подивитися в журналі SQL із `JOIN`, `LIMIT` і `OFFSET`.
5. Описати DTO операції свого варіанта (приклад №5).
6. Створити контролер операції: список, деталі, створення (приклад №6).
7. Додати ендпоінти позицій. Перевірити `404` для позиції іншої операції і `409` для операції в «закритому» статусі.
8. Додати дії зі статусом свого варіанта. Перевірити в Scalar увесь шлях операції: створити → додати позиції → кожна дія → спроба недопустимого переходу.
9. Додати `[ProducesResponseType]` на всі методи і перевірити, що Scalar показує можливі відповіді.
10. Закомітити проєкт у Git. Якщо під час перевірок дані в `app.db` зіпсовано, досить скопіювати файл з kit заново.

## Варіанти завдань

Варіант той самий, що й у ПР №5. Сутності, статуси й таблиці операцій уже є в kit: проєкт DAL змінювати не потрібно.

Спільні правила для всіх варіантів:

- Пагінація: `page` (від 1), `pageSize` (1–50, типово 10). Сортування: `sortBy` і `desc`.
- Назва групи: 2–100 символів, опис — до 500 символів.
- Посилання в тілі запиту на неіснуючий запис (група, елемент, клієнт) — `404` з назвою й id відсутнього запису.
- Створена операція завжди отримує початковий статус і `CreatedAt = DateTime.UtcNow`. Ні статус, ні дату клієнт не передає.
- Ціна в позиції копіюється з елемента каталогу під час додавання. Пізніша зміна ціни в каталозі не змінює вже створених позицій.
- Дії зі статусом повертають `204`; недопустимий перехід — `409`.

### Варіант 1. Інтернет-магазин

Покупець оформлює замовлення: вибирає товари й кількість, менеджер підтверджує замовлення й відправляє його.

**Нові сутності (kit `Shop.DAL`):** `Customer` (клієнт: `FullName`, `Phone`, `DeliveryAddress`), `Order` (`CustomerId`, `CreatedAt`, `Status`), `OrderItem` (`OrderId`, `ProductId`, `Quantity`, `UnitPrice`).

**Статуси `OrderStatus`:** New → Confirmed → Shipped; New або Confirmed → Cancelled. Позиції змінюються лише в New.

**Каталог:**

- `GET /api/products` → `PagedResult<ProductListItemDto>` (назва категорії, артикул, назва, ціна, залишок); фільтри `categoryId`, `search` (за назвою); сортування `sortBy`: `name`, `price`;
- `GET /api/products/{id}` → `ProductDetailsDto` з назвою категорії.

**Замовлення:**

- `GET /api/orders` → `PagedResult<OrderListItemDto>` (клієнт, дата, статус, кількість позицій, сума); фільтри `status`, `customerId`; сортування за `createdAt`;
- `GET /api/orders/{id}` → `OrderDetailsDto` з позиціями (назва товару, кількість, ціна, сума позиції) і загальною сумою;
- `POST /api/orders` — `CreateOrderDto`: `customerId`;
- `POST /api/orders/{id}/items` — `AddOrderItemDto`: `productId`, `quantity`;
- `PUT /api/orders/{id}/items/{lineId}` — `UpdateOrderItemDto`: `quantity`;
- `DELETE /api/orders/{id}/items/{lineId}`;
- `POST /api/orders/{id}/confirm`, `POST /api/orders/{id}/ship`, `POST /api/orders/{id}/cancel`.

**Валідація:** `Name` товару 2–100 символів; `Price` > 0; `Stock` ≥ 0; `Sku` за шаблоном `^[A-Z0-9-]{3,20}$`; `Quantity` 1–100.

**Рекомендації щодо реалізації:**

- сума позиції — `Quantity * UnitPrice`, сума замовлення — `Items.Sum(i => i.Quantity * i.UnitPrice)` у проєкції;
- залишок на складі в цій роботі не перевіряється: замовити більше, ніж є, поки можна (правило додає ПР №8);
- за бажанням: `409` на додавання товару, який уже є в замовленні (без перевірки унікальний індекс дасть `500`); `409` на видалення категорії, у якій є товари.

**Граничний випадок для обробки:** скасування замовлення зі статусом Shipped і додавання товару в підтверджене замовлення. Обидва запити мають повернути `409` з поясненням, а замовлення не повинне змінитися.

### Варіант 2. Готель

Гість бронює номери на період, адміністратор рецепції заселяє й виселяє гостя.

**Нові сутності (kit `Hotel.DAL`):** `Guest` (гість: `FullName`, `Phone`), `Booking` (`GuestId`, `CheckIn`, `CheckOut` типу `DateOnly`, `CreatedAt`, `Status`), `BookingRoom` (`BookingId`, `RoomId`, `GuestsCount`, `PricePerNight`).

**Статуси `BookingStatus`:** Booked → CheckedIn → CheckedOut; Booked → Cancelled. Номери в бронюванні змінюються лише в Booked.

**Каталог:**

- `GET /api/rooms` → `PagedResult<RoomListItemDto>` (номер кімнати, назва типу, поверх, ціна за ніч, місткість); фільтри `roomTypeId`, `minCapacity`; сортування `sortBy`: `pricePerNight`, `floor`;
- `GET /api/rooms/{id}` → `RoomDetailsDto` з назвою типу.

**Бронювання:**

- `GET /api/bookings` → `PagedResult<BookingListItemDto>` (гість, дати, кількість ночей, кількість номерів, сума, статус); фільтри `status`, `guestId`; сортування за `checkIn`;
- `GET /api/bookings/{id}` → `BookingDetailsDto` з номерами (номер кімнати, тип, кількість гостей, ціна за ніч);
- `POST /api/bookings` — `CreateBookingDto`: `guestId`, `checkIn`, `checkOut`;
- `POST /api/bookings/{id}/rooms` — `AddBookingRoomDto`: `roomId`, `guestsCount`;
- `PUT /api/bookings/{id}/rooms/{lineId}` — `UpdateBookingRoomDto`: `guestsCount`;
- `DELETE /api/bookings/{id}/rooms/{lineId}`;
- `POST /api/bookings/{id}/check-in`, `POST /api/bookings/{id}/check-out`, `POST /api/bookings/{id}/cancel`.

**Валідація:** `Number` за шаблоном `^\d{3,4}$`; `Floor` 0–50; `PricePerNight` > 0; `Capacity` 1–6; `GuestsCount` 1–10; `CheckOut` пізніше за `CheckIn` (`IValidatableObject`, як `CreateLoanDto` у прикладі №5).

**Рекомендації щодо реалізації:**

- кількість ночей і суму надійніше рахувати в C# після отримання сторінки: у проєкції вибрати `CheckIn`, `CheckOut` і суму цін за ніч (`Rooms.Sum(r => r.PricePerNight)`), а після `ToListAsync` обчислити ночі як `CheckOut.DayNumber - CheckIn.DayNumber` і помножити;
- чи вільний номер на ці дати і чи вміщує він гостей, у цій роботі не перевіряється (правила додає ПР №8);
- за бажанням: `409` на видалення типу номера, у якому є номери.

**Граничний випадок для обробки:** бронювання з `checkOut`, що дорівнює `checkIn` або раніше за нього, має дати `400` з помилкою саме для поля `CheckOut`, а не `500` і не порожнє бронювання на нуль ночей.

### Варіант 3. Автосервіс

Клієнт приїжджає на ремонт: створюється замовлення на ремонт авто, майстер додає роботи, виконує їх, а клієнт оплачує.

**Нові сутності (kit `CarService.DAL`):** `Client` (клієнт: `FullName`, `Phone`), `WorkOrder` (замовлення на ремонт: `ClientId`, `CarModel`, `PlateNumber`, `CreatedAt`, `Status`), `WorkOrderLine` (робота: `WorkOrderId`, `ServiceId`, `Price`, `Comment`).

**Статуси `WorkOrderStatus`:** New → InProgress → Done → Paid; New або InProgress → Cancelled. Роботи змінюються в New і InProgress.

**Каталог:**

- `GET /api/services` → `PagedResult<ServiceListItemDto>` (код, назва, назва категорії, ціна, нормогодини); фільтри `categoryId`, `search` (за назвою); сортування `sortBy`: `price`, `normHours`;
- `GET /api/services/{id}` → `ServiceDetailsDto` з назвою категорії.

**Замовлення на ремонт:**

- `GET /api/work-orders` → `PagedResult<WorkOrderListItemDto>` (клієнт, авто, держномер, статус, кількість робіт, сума); фільтри `status`, `plateNumber`; сортування за `createdAt`;
- `GET /api/work-orders/{id}` → `WorkOrderDetailsDto` з роботами (код і назва послуги, ціна, коментар) і сумою;
- `POST /api/work-orders` — `CreateWorkOrderDto`: `clientId`, `carModel`, `plateNumber`;
- `POST /api/work-orders/{id}/services` — `AddWorkOrderLineDto`: `serviceId`, `comment`;
- `PUT /api/work-orders/{id}/services/{lineId}` — `UpdateWorkOrderLineDto`: `comment`;
- `DELETE /api/work-orders/{id}/services/{lineId}`;
- `POST /api/work-orders/{id}/start`, `POST /api/work-orders/{id}/complete`, `POST /api/work-orders/{id}/pay`, `POST /api/work-orders/{id}/cancel`.

**Валідація:** `Code` послуги за шаблоном `^[A-Z]{2}-\d{3}$`; `Price` > 0; `NormHours` 0,1–40; `PlateNumber` за шаблоном `^[A-ZА-ЯІЇЄ]{2}\d{4}[A-ZА-ЯІЇЄ]{2}$`; `CarModel` 2–100 символів; `Comment` до 500 символів.

**Рекомендації щодо реалізації:**

- у позиції одне поле, яке можна змінити, — коментар, тому `UpdateWorkOrderLineDto` складається з нього одного;
- фільтр `plateNumber` зручно робити за точним збігом після `Trim().ToUpper()`;
- те, що одна послуга двічі в замовленні не додається і що на один держномер може бути лише одне активне замовлення, у цій роботі ще не перевіряється (правила додає ПР №8); дубль послуги поки дає `500` через унікальний індекс;
- за бажанням: `409` на видалення категорії, у якій є послуги.

**Граничний випадок для обробки:** роботи можна додавати й змінювати в двох статусах, New і InProgress, а в Done, Paid і Cancelled — ні. Потрібно перевірити обидва дозволені статуси (`201`/`204`) і хоча б один заборонений (`409`).

### Варіант 4. Доставка їжі

Клієнт збирає замовлення зі страв, оператор передає його на кухню, потім кур'єру, і замовлення доставляється.

**Нові сутності (kit `FoodDelivery.DAL`):** `Customer` (клієнт: `FullName`, `Phone`, `DefaultAddress`), `Order` (`CustomerId`, `DeliveryAddress`, `CreatedAt`, `Status`), `OrderItem` (`OrderId`, `DishId`, `Quantity`, `UnitPrice`).

**Статуси `OrderStatus`:** New → Cooking → OnTheWay → Delivered; New → Cancelled. Позиції змінюються лише в New.

**Каталог:**

- `GET /api/dishes` → `PagedResult<DishListItemDto>` (назва, назва ресторану, ціна, вага, доступність); фільтри `restaurantId`, `search` (за назвою), `onlyAvailable`; сортування `sortBy`: `name`, `price`;
- `GET /api/dishes/{id}` → `DishDetailsDto` з назвою ресторану.

**Замовлення:**

- `GET /api/orders` → `PagedResult<OrderListItemDto>` (клієнт, ресторан, дата, статус, сума); фільтри `status`, `restaurantId`; сортування за `createdAt`;
- `GET /api/orders/{id}` → `OrderDetailsDto` зі стравами (назва, кількість, ціна, сума позиції), адресою доставки й загальною сумою;
- `POST /api/orders` — `CreateOrderDto`: `customerId`, `deliveryAddress`;
- `POST /api/orders/{id}/items` — `AddOrderItemDto`: `dishId`, `quantity`;
- `PUT /api/orders/{id}/items/{lineId}` — `UpdateOrderItemDto`: `quantity`;
- `DELETE /api/orders/{id}/items/{lineId}`;
- `POST /api/orders/{id}/start-cooking`, `POST /api/orders/{id}/dispatch`, `POST /api/orders/{id}/deliver`, `POST /api/orders/{id}/cancel`.

**Валідація:** `Name` страви й ресторану 2–100 символів; `Price` > 0; `WeightGrams` 1–5000; `MinOrderAmount` ≥ 0; `Quantity` 1–20; `DeliveryAddress` 5–200 символів, якщо передано.

**Рекомендації щодо реалізації:**

- ресторану в замовленні немає окремим полем: його визначають за стравами (`o.Items.Select(i => i.Dish.Restaurant.Name).FirstOrDefault()`), а фільтр `restaurantId` — через `o.Items.Any(i => i.Dish.RestaurantId == query.RestaurantId)`; у порожнього замовлення ресторану немає (`null`);
- те, що всі страви мають бути з одного ресторану, страва доступна, а сума не менша за мінімальну, у цій роботі не перевіряється (правила додає ПР №8);
- за бажанням: `409` на додавання страви, яка вже є в замовленні; `409` на видалення ресторану, у якому є страви.

**Граничний випадок для обробки:** `deliveryAddress` не передано (`null`) — замовлення отримує адресу з профілю клієнта (`DefaultAddress`). Передано порожній рядок або рядок з 1–4 символів — `400`.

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

1. Що таке підресурс? Чому id позиції в маршруті `/api/loans/5/books/12` не можна шукати без id операції?
2. Чому зміну статусу оформлюють окремими ендпоінтами-діями, а не `PUT` з новим значенням статусу?
3. Чим відрізняються коди `400`, `404`, `409` і `422`? Наведіть приклад для кожного зі свого варіанта.
4. Навіщо кілька DTO для одного ресурсу? Чим `XxxListItemDto` відрізняється від `XxxDetailsDto`?
5. Як EF Core виконує проєкцію `Select` у DTO? Чому вираз у `Select` не варто виносити у звичайний метод?
6. Коли потрібен `AsNoTracking`, а коли він шкодить?
7. У якому порядку будується запит з фільтрами, сортуванням і пагінацією? Чому `CountAsync` викликається до `Skip`/`Take`, а `OrderBy` — обов'язково?
8. Як ASP.NET Core заповнює об'єкт, позначений `[FromQuery]`? Що станеться, якщо параметр не передано?
9. Як працюють атрибути DataAnnotations разом з `[ApiController]`? Що отримає клієнт і чи буде викликано метод контролера?
10. Коли потрібен `IValidatableObject`? Чому перевірку існування запису в базі не роблять атрибутом валідації?
11. Як `IExceptionHandler` перетворює виняток на HTTP-відповідь? Чому для `500` клієнту не показують повідомлення винятку?
12. Навіщо обробнику винятків `ILogger`? Що буде записано в журнал для `404` і для `500`?
13. Як за замовчуванням серіалізується `enum` у JSON і що змінює `JsonStringEnumConverter`?
14. Навіщо `[ProducesResponseType]`, якщо тип відповіді вже вказано в `ActionResult<T>`?

# Практична робота №8. Трирівнева архітектура, CQRS через MediatR і модульні тести

## Мета роботи

Навчитися розділяти Web API на рівні з однонапрямленими залежностями (API, BLL, DAL) і переносити логіку з контролерів в обробники команд і запитів MediatR. Навчитися реалізовувати правила предметної області, отримувати дані поточного користувача й поточний час через абстракції і перевіряти обробники модульними тестами xUnit + Moq.

## Загальні завдання (обов'язкові для будь-якого варіанта)

Робота завершує проєкт ПР №5–7 у тому самому репозиторії й з тим самим варіантом. Data kit не змінюється. Нових ендпоінтів немає: змінюється структура проєкту, з'являються правила предметної області і тести.

### Частина A. Рівень бізнес-логіки

**Етап 1. Проєкт BLL і каталог**

- Створити проєкт бібліотеки класів `<Варіант>.BLL`. Залежності: `Api` → `BLL` → `DAL`. BLL не посилається на ASP.NET Core.
- Додати NuGet пакет `MediatR`.
- Перенести в BLL DTO, `PageQuery`, `PagedResult<T>`, `ToPagedResultAsync` і власні винятки. `AppExceptionHandler` лишається в API.
- Перенести в обробники всі ендпоінти групи й елемента каталогу: одна команда або запит і один обробник на кожну дію. Контролери отримують лише `IMediator`, без `AppDbContext`.

**Етап 2. Операції, профілі, користувачі**

- Описати в BLL інтерфейс `ICurrentUser` (id і роль поточного користувача), а в API — його реалізацію через `IHttpContextAccessor`.
- Перенести в обробники всі інші ендпоінти, крім `auth`: операції, позиції, дії зі статусом, профілі, `/api/me`, користувачів. Перевірка «власника» переходить з контролерів в обробники через `ICurrentUser`. Перевірка ролей лишається в атрибутах `[Authorize]` контролерів.

**Етап 3. Правила предметної області**

- Реалізувати правила свого варіанта (розділ «Варіанти завдань»). Порушення правила дає `BusinessRuleException` (`422`) або `ConflictException` (`409`).
- Поточний час обробники отримують через `TimeProvider`, а не `DateTime.UtcNow`.

### Частина B. Модульні тести

**Етап 4. Тести обробників**

- Створити проєкт `<Варіант>.Tests` (xUnit + Moq) з посиланням на BLL.
- `AppDbContext` не мокається: кожен тест працює з окремою порожньою базою SQLite в пам'яті через готовий хелпер (приклад коду №9) і сам додає потрібні дані.
- `ICurrentUser` (і `TimeProvider`, якщо потрібно) мокаються через Moq.
- Щонайменше 8 тестів:
  - для двох обробників команд з правилами — успіх, відсутній запис (`NotFoundException`), порушення правила (`ConflictException` або `BusinessRuleException`);
  - для запиту списку операцій — `Customer` отримує лише свої, `Staff` — усі.
- `dotnet test` (або Test Explorer в IDE) проходить без помилок.

**На кожному етапі** поведінка API для клієнта не змінюється: ті самі маршрути, коди статусу й тіла відповідей. Після кожного етапу ендпоінти перевіряються в Scalar так само, як у ПР №7.

### Додаткові завдання (для вищої оцінки)

Виконується одне або кілька на вибір:

- pipeline behavior MediatR для логування або валідації (FluentValidation) усіх запитів;
- `FakeTimeProvider` (пакет `Microsoft.Extensions.TimeProvider.Testing`) замість мока `TimeProvider`;
- тести контролерів із замоканим `IMediator`;
- `register` і `login` теж через обробники (`TokenService` і `IPasswordHasher` за інтерфейсами в BLL);
- архітектурний тест (NetArchTest.Rules): BLL не посилається на `Microsoft.AspNetCore`, контролери не залежать від `AppDbContext`;
- правила зі стовпця «Р» свого варіанта.

## Необхідні NuGet-пакети

| Пакет | Версія | Проєкт | Навіщо |
|---|---|---|---|
| `MediatR` | **`12.5.0`**, вибрати вручну | `<Варіант>.BLL` | `IRequest`, `IRequestHandler`, `IMediator`, `AddMediatR`. В API-проєкт потрапляє транзитивно через посилання на BLL, окремо не встановлювати |
| `Moq` | остання стабільна | `<Варіант>.Tests` | моки `ICurrentUser` і `TimeProvider` |
| `xunit`, `xunit.runner.visualstudio`, `Microsoft.NET.Test.Sdk`, `coverlet.collector` | як у шаблоні | `<Варіант>.Tests` | xUnit і запуск тестів. **Додає шаблон xUnit Test Project**, встановлювати не потрібно |
| `Microsoft.EntityFrameworkCore.Sqlite` | `10.0.15` | `<Варіант>.DAL` | у BLL і Tests потрапляє транзитивно (BLL → DAL). У BLL і Tests не встановлювати |

Посилання між проєктами: `Api` → `BLL`, `BLL` → `DAL`, `Tests` → `BLL`. Посилання `Api` → `DAL` з ПР №5 можна прибрати: DAL доступний транзитивно.

## Теоретичні відомості

Нижче — засоби й підходи, які знадобляться для виконання цієї роботи (детальніше — за посиланнями на MS Learn і документацію бібліотек). Приклади, як і в ПР №5–7, наведено на домені «Бібліотека».

### Частина A

#### Трирівнева архітектура

Після ПР №7 контролер видач робить усе: читає токен, шукає записи, перевіряє статуси й власника, зберігає зміни і формує HTTP-відповідь. Такий код важко перевірити без запуску сервера, а правила, які стосуються однієї видачі, розкидано по методах контролера. Тому застосунок ділять на рівні, кожен у своєму проєкті:

| Рівень | Проєкт | Що містить | Чого не знає |
|---|---|---|---|
| Представлення (API) | `Library.Api` | контролери, `Program.cs`, JWT, `AppExceptionHandler`, реалізація `ICurrentUser` | як влаштовано правила |
| Бізнес-логіка (BLL - Business Logic Layer) | `Library.BLL` | команди, запити, обробники, DTO, винятки, `ICurrentUser` | HTTP, контролери, токени |
| Доступ до даних (DAL - Data Access Layer) | `Library.DAL` | сутності, `AppDbContext` (з kit) | що з даними роблять |

**Залежності йдуть в один бік:** `Api` → `BLL` → `DAL`. BLL не посилається на ASP.NET Core, тому обробник не може повернути `NotFound()` чи прочитати `HttpContext`. Обробник однаково працює з контролера, з тесту чи з консольної програми.

Посилання на проєкт транзитивне: API, що посилається на BLL, бачить і DAL. Тому компілятор не завадить контролеру взяти `AppDbContext` у конструктор. Правило «контролер викликає лише `IMediator`» тримається на дисципліні й перевіряється на захисті роботи.

**Чому без Repository і Unit of Work.** `DbSet<T>` уже є репозиторієм (додати, знайти, видалити), а `AppDbContext` з `SaveChangesAsync` — одиницею роботи: усі зміни зберігаються разом або жодна. Власний `IRepository<T>` поверх EF Core дублює ці можливості і ховає `Include`, `Select` і `AsNoTracking`. Патерни Repository і Unit of Work, а також Clean Architecture розглядаються на лекціях, у практичних роботах не використовуються.

[learn.microsoft.com/dotnet/architecture/modern-web-apps-azure/common-web-application-architectures](https://learn.microsoft.com/dotnet/architecture/modern-web-apps-azure/common-web-application-architectures)

#### CQRS: команди й запити

**CQRS** (Command Query Responsibility Segregation) — поділ операцій на два види:

| | Запит (query) | Команда (command) |
|---|---|---|
| Що робить | читає дані | змінює дані |
| Повертає | DTO або сторінку DTO | нічого, id або створений запис |
| Приклади | `GetLoansQuery`, `GetLoanByIdQuery` | `CreateLoanCommand`, `IssueLoanCommand` |
| Особливості | проєкція `Select`, без відстеження | завантаження сутностей, перевірки, `SaveChangesAsync` |

Кожна дія API — окремий клас-запит (повідомлення) з даними і окремий обробник з логікою. Обробник робить одну дію, тому він короткий, і його легко знайти за назвою: `IssueLoanHandler` видає видачу і більше нічого.

У цьому курсі CQRS застосовується лише на рівні коду: база одна, моделі для читання й запису ті самі.

[learn.microsoft.com/azure/architecture/patterns/cqrs](https://learn.microsoft.com/azure/architecture/patterns/cqrs)

#### MediatR

**MediatR** — бібліотека-посередник (патерн Mediator): контролер передає їй повідомлення, а вона знаходить і викликає його обробник. Контролер не знає, який клас виконує дію.

| Тип | Призначення |
|---|---|
| `IRequest<TResponse>` | повідомлення, що повертає `TResponse` |
| `IRequest` | повідомлення без результату (дія зі статусом, видалення) |
| `IRequestHandler<TRequest, TResponse>` | обробник з методом `Task<TResponse> Handle(TRequest request, CancellationToken ct)` |
| `IRequestHandler<TRequest>` | обробник повідомлення без результату, `Handle` повертає `Task` |
| `IMediator` | служба з методом `Send(request, ct)`, яку отримує контролер |

```csharp
public record GetLoanByIdQuery(int Id) : IRequest<LoanDetailsDto>;

// у контролері
return await _mediator.Send(new GetLoanByIdQuery(id), ct);
```

Обробники реєструються в DI автоматично: `AddMediatR` знаходить у збірці всі класи, що реалізують `IRequestHandler`. Обробник отримує залежності (`AppDbContext`, `ICurrentUser`, `TimeProvider`) через конструктор, як контролер.

**Версія.** MediatR з версії 13 розповсюджується за власною ліцензією автора і потребує ліцензійного ключа (для навчання — безкоштовного, але його треба отримувати й налаштовувати). У курсі використовується версія **12.5.0** — остання з відкритою ліцензією Apache 2.0. Менеджер пакетів типово пропонує найновішу версію, тому `12.5.0` треба вибрати у списку версій вручну. API реєстрації й обробників, використане в цій роботі, у версіях 12 і новіших однакове.

[github.com/jbogard/MediatR/wiki](https://github.com/jbogard/MediatR/wiki)

#### Організація коду в BLL

Повідомлення й обробник однієї дії лежать в одному файлі, файли згруповано за ресурсами: `Features/Loans/IssueLoan.cs` містить `IssueLoanCommand` і `IssueLoanHandler`. Щоб змінити дію, досить відкрити один файл. Код, спільний для кількох обробників одного ресурсу (пошук видачі з перевіркою власника, перевірка статусу), виноситься в статичний клас поруч, наприклад `Features/Loans/LoanAccess.cs`.

Команда з тілом запиту містить DTO цілком, а дані з маршруту — окремими полями:

```csharp
public record AddLoanItemCommand(int LoanId, AddLoanItemDto Dto) : IRequest<LoanItemDto>;
```

DTO з атрибутами DataAnnotations переїжджають у BLL без змін: простір імен `System.ComponentModel.DataAnnotations` входить до .NET, а не до ASP.NET Core. Перевіряє їх і далі `[ApiController]` — до того, як контролер надішле команду.

#### Поточний користувач: `ICurrentUser`

У ПР №7 контролер брав id і роль з `User` (`ClaimsPrincipal`). Обробник у BLL `HttpContext` не бачить. Тому BLL оголошує, що їй потрібно, інтерфейсом, а реалізує його API:

```csharp
// BLL — що потрібно
public interface ICurrentUser
{
    int UserId { get; }
    string Role { get; }
}

// API — як отримати: з клеймів токена поточного запиту
public class CurrentUser : ICurrentUser { /* IHttpContextAccessor */ }
```

Так залежність від HTTP лишається в API, а BLL залежить лише від абстракції (принцип інверсії залежностей). У тестах замість `CurrentUser` підставляється мок з потрібними id і роллю.

**Розподіл перевірок доступу:**

- **роль** («чи може `Customer` видавати книги») — у контролері, атрибутом `[Authorize(Policy = ...)]`: вона визначається токеном до виклику обробника;
- **власник** («чи це видача цього читача») — в обробнику через `ICurrentUser`: для неї потрібні дані з бази.

[learn.microsoft.com/aspnet/core/fundamentals/http-context](https://learn.microsoft.com/aspnet/core/fundamentals/http-context)

#### Правила предметної області

Перевірки з ПР №6 стосуються самого запиту (`400`) або стану однієї операції (`404`, `409`). **Правило предметної області** залежить від інших записів і від змісту даних: чи є вільні примірники книги, скільки книг уже на руках у читача. Такі правила описують предметну область і не залежать від того, як до застосунку звертаються.

| Ситуація | Виняток | Код |
|---|---|---|
| Дані коректні, але правило їх не дозволяє (немає вільних примірників, ліміт книг) | `BusinessRuleException` | `422` |
| Дія суперечить стану даних (номер зайнятий, перехід статусу недопустимий, дата минула) | `ConflictException` | `409` |

Правило перевіряється в обробнику команди до `SaveChangesAsync`. Якщо одне правило потрібне кільком обробникам, його виносять в окремий клас (`LoanAccess`, `Rules/...`).

**`TimeProvider`.** Правило «дата повернення не може бути в минулому» залежить від сьогоднішньої дати. Обробник з `DateTime.UtcNow` неможливо перевірити тестом: результат залежить від дня запуску. Абстрактний клас `TimeProvider` (входить до .NET) повертає поточний час методом `GetUtcNow()`. У застосунку реєструється `TimeProvider.System` (справжній годинник), у тестах — мок з фіксованою датою.

[learn.microsoft.com/dotnet/standard/datetime/timeprovider-overview](https://learn.microsoft.com/dotnet/standard/datetime/timeprovider-overview)

### Частина B

#### Модульний тест

**Модульний тест** (unit test) перевіряє одну одиницю коду — тут один обробник — окремо від решти застосунку: без сервера, HTTP і токенів. Тест складається з трьох частин (**AAA**):

1. **Arrange** — підготувати дані й залежності: додати в базу читача й книгу, налаштувати мок користувача, створити обробник.
2. **Act** — викликати `handler.Handle(...)`.
3. **Assert** — перевірити результат: повернене значення, стан бази або тип винятку.

| Засіб xUnit | Призначення |
|---|---|
| `[Fact]` | тест без параметрів |
| `[Theory]` + `[InlineData(...)]` | один тест для кількох наборів даних |
| `Assert.Equal(expected, actual)` | значення збігаються |
| `await Assert.ThrowsAsync<T>(() => ...)` | асинхронний виклик кидає виняток типу `T` |

Назва тесту описує сценарій: `Handle_NotEnoughCopies_ThrowsBusinessRule` — метод, умова, очікуваний результат. Тест упав — з назви видно, що саме зламалося.

xUnit створює новий екземпляр тестового класу для кожного тесту, тому поля класу (зокрема база) не переходять з одного тесту в інший. Прибирання після тесту виконується в `Dispose`.

[learn.microsoft.com/dotnet/core/testing/unit-testing-csharp-with-xunit](https://learn.microsoft.com/dotnet/core/testing/unit-testing-csharp-with-xunit) · [learn.microsoft.com/dotnet/core/testing/unit-testing-best-practices](https://learn.microsoft.com/dotnet/core/testing/unit-testing-best-practices)

#### База для тестів: SQLite у пам'яті

Обробник працює з `AppDbContext` через LINQ: `Where`, `Select`, `SumAsync`. Замокати `DbSet` так, щоб ці запити працювали, складно, і такий мок не перевіряє, чи EF Core зможе перекласти запит у SQL. Провайдер EF Core InMemory теж не підходить: це не реляційна база, він не перевіряє зовнішні ключі й унікальні індекси і виконує деякі запити інакше, ніж SQLite.

Тому тест створює справжню базу **SQLite в пам'яті** (`Data Source=:memory:`):

- база існує, поки відкрите з'єднання, тому з'єднання відкривають вручну і закривають після тесту;
- `EnsureCreated()` створює таблиці за моделлю з DAL — ту саму схему, що в `app.db`, але без даних;
- кожен тест отримує нову порожню базу і сам додає те, що йому потрібно. Тести не залежать один від одного і від порядку запуску.

Після Act тест перевіряє стан бази, а не об'єкти в пам'яті: `ChangeTracker.Clear()` «забуває» завантажені сутності, і наступний запит читає дані з бази.

[learn.microsoft.com/ef/core/testing/choosing-a-testing-strategy](https://learn.microsoft.com/ef/core/testing/choosing-a-testing-strategy) · [learn.microsoft.com/ef/core/testing/testing-without-the-database](https://learn.microsoft.com/ef/core/testing/testing-without-the-database)

#### Моки: Moq

**Мок** — об'єкт-замінник залежності, поведінку якого задає тест. `Mock<T>` з бібліотеки **Moq** створює реалізацію інтерфейсу (або абстрактного класу) на льоту:

```csharp
var user = new Mock<ICurrentUser>();
user.Setup(u => u.UserId).Returns(10);
user.Setup(u => u.Role).Returns(RoleNames.Customer);

var handler = new GetLoansHandler(db, user.Object);   // .Object — сам замінник
```

Властивість або метод без `Setup` повертає значення за замовчуванням (`0`, `null`), тому все, що читає обробник, треба налаштувати. `TimeProvider` — абстрактний клас з віртуальним `GetUtcNow()`, тому він мокається так само.

Мокаються лише залежності, які важко або неможливо отримати в тесті: поточний користувач, годинник. `AppDbContext` замінюється справжньою базою в пам'яті.

[github.com/devlooped/moq/wiki/Quickstart](https://github.com/devlooped/moq/wiki/Quickstart)

### Типові помилки

- **`No handler was found for request of type ...`** — `AddMediatR` сканує іншу збірку, або тип у `IRequest<T>` не збігається з типом в `IRequestHandler<TRequest, T>`.
- **Встановлено MediatR 13+** — під час запуску в журналі попередження про відсутній ліцензійний ключ. Потрібна версія 12.5.0.
- **`HttpContext`, `IActionResult` чи `ControllerBase` у BLL** — BLL потребує посилання на ASP.NET Core, і обробник уже не протестувати без сервера.
- **Контролер і далі отримує `AppDbContext`** — частина логіки лишилася поза обробниками.
- **Перевірку власника загублено під час перенесення** — `Customer` знову бачить чужі операції. Тест «`Customer` бачить лише свої» це виявляє.
- **`DateTime.UtcNow` в обробнику з правилом дат** — тест проходить сьогодні і падає завтра.
- **`no such table` у тесті** — з'єднання з базою в пам'яті закрилося до `EnsureCreated()` або до запиту. Для кожного тесту — одне відкрите з'єднання.
- **Спільна статична база для всіх тестів** — результат тесту залежить від того, які тести виконалися раніше.
- **Перевірка відстеженого об'єкта замість бази** — тест проходить, хоча `SaveChangesAsync` не викликано. Перед Assert — `ChangeTracker.Clear()` і новий запит.
- **Мок без `Setup`** — `UserId` дорівнює `0`, і тест перевіряє не той сценарій, що описано в назві.
- **`Assert.ThrowsAsync` без `await`** або тест `async void` — тест завершується до перевірки і завжди «проходить».

## Приклади коду (для орієнтиру — не є готовим розв'язком варіанта)

Фрагменти продовжують бібліотеку з ПР №7. Правила предметної області бібліотеки для прикладів:

- книгу можна додати у видачу, лише якщо вистачає вільних примірників: `TotalCopies` мінус примірники у видачах зі статусом Issued (`422`);
- порожню видачу не можна видати (`422`);
- у читача на руках не більше 5 примірників разом з новою видачею (`422`);
- видачу з датою повернення в минулому не можна видати (`409`).

Рішення після ПР №8:

```
Library.sln
├── Library.Api/                        ← посилається на Library.BLL
│   ├── Auth/
│   │   ├── CurrentUser.cs              ← новий: реалізація ICurrentUser
│   │   └── ...                         ← без змін з ПР №7
│   ├── Controllers/                    ← лише IMediator (крім AuthController)
│   ├── Dtos/AuthDtos.cs                ← лишаються лише DTO auth
│   ├── Errors/AppExceptionHandler.cs   ← + ValidationException → 400
│   └── Program.cs
├── Library.BLL/                        ← новий, посилається на Library.DAL
│   ├── Common/
│   │   ├── AppExceptions.cs            ← з API
│   │   ├── ICurrentUser.cs
│   │   ├── Paging.cs                   ← з API: PageQuery, PagedResult<T>
│   │   └── QueryableExtensions.cs      ← з API
│   ├── Dtos/                           ← з API: BookDtos, LoanDtos, ReaderDtos, UserDtos, MeDto
│   └── Features/
│       ├── Authors/                    ← GetAuthors.cs, CreateAuthor.cs, ...
│       ├── Books/                      ← GetBooks.cs, GetBookById.cs, CreateBook.cs, ...
│       ├── Loans/
│       │   ├── LoanAccess.cs           ← спільні перевірки
│       │   ├── GetLoans.cs, GetReaderLoans.cs, GetLoanById.cs
│       │   ├── CreateLoan.cs, AddLoanItem.cs, UpdateLoanItem.cs, RemoveLoanItem.cs
│       │   └── IssueLoan.cs, ReturnLoan.cs, CancelLoan.cs
│       ├── Readers/GetReaders.cs
│       ├── Me/GetMe.cs
│       └── Users/GetUsers.cs, ChangeUserRole.cs
├── Library.DAL/                        ← з kit, без змін
└── Library.Tests/                      ← новий, посилається на Library.BLL
    ├── TestDb.cs
    ├── TestData.cs
    ├── AddLoanItemHandlerTests.cs
    ├── IssueLoanHandlerTests.cs
    └── GetLoansHandlerTests.cs
```

### Частина A. Етап 1

#### 1. Проєкт BLL

Створити проєкт **Class Library** (.NET 10) `Library.BLL`, додати посилання на `Library.DAL` і NuGet-пакет `MediatR` версії 12.5.0. В API-проєкті замінити посилання на `Library.DAL` посиланням на `Library.BLL`: DAL буде доступний транзитивно.

```xml
<!-- Library.BLL.csproj -->
<ItemGroup>
  <PackageReference Include="MediatR" Version="12.5.0" />
</ItemGroup>
<ItemGroup>
  <ProjectReference Include="..\Library.DAL\Library.DAL.csproj" />
</ItemGroup>
```

Файли DTO, пагінації й винятків переносяться з API в BLL без змін коду, змінюється лише простір імен (`Library.Api.Dtos` → `Library.BLL.Dtos`, `Library.Api.Errors` → `Library.BLL.Common`). Після перенесення IDE підкаже, де оновити `using`.

#### 2. Запит і команда каталогу

```csharp
using Library.BLL.Common;
using Library.BLL.Dtos;
using Library.DAL.Data;
using Library.DAL.Entities;
using MediatR;

namespace Library.BLL.Features.Books;

public record GetBooksQuery(BookQuery Query) : IRequest<PagedResult<BookListItemDto>>;

public class GetBooksHandler : IRequestHandler<GetBooksQuery, PagedResult<BookListItemDto>>
{
    private readonly AppDbContext _db;

    public GetBooksHandler(AppDbContext db)
    {
        _db = db;
    }

    public async Task<PagedResult<BookListItemDto>> Handle(GetBooksQuery request, CancellationToken ct)
    {
        var query = request.Query;
        IQueryable<Book> books = _db.Books;

        // Фільтри, сортування й проєкція — тіло GetAll контролера з ПР №6 без змін
        // ...

        return await books
            .Select(b => new BookListItemDto(b.Id, b.Title, b.Author.FullName, b.Year, b.TotalCopies))
            .ToPagedResultAsync(query, ct);
    }
}
```

```csharp
using Library.BLL.Common;
using Library.BLL.Dtos;
using Library.DAL.Data;
using Library.DAL.Entities;
using MediatR;
using Microsoft.EntityFrameworkCore;

namespace Library.BLL.Features.Books;

public record CreateBookCommand(SaveBookDto Dto) : IRequest<BookDto>;

public class CreateBookHandler : IRequestHandler<CreateBookCommand, BookDto>
{
    private readonly AppDbContext _db;

    public CreateBookHandler(AppDbContext db)
    {
        _db = db;
    }

    public async Task<BookDto> Handle(CreateBookCommand request, CancellationToken ct)
    {
        var dto = request.Dto;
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

        return book.ToDto();
    }
}
```

Контролер каталогу після перенесення. `CreatedAtAction` лишається в контролері: заголовок `Location` — частина HTTP, про яку BLL не знає.

```csharp
[ApiController]
[Route("api/books")]
[Authorize(Policy = Policies.AdminOnly)]
public class BooksController : ControllerBase
{
    private readonly IMediator _mediator;

    public BooksController(IMediator mediator)
    {
        _mediator = mediator;
    }

    // GET /api/books — атрибути [ProducesResponseType] як у ПР №7
    [HttpGet]
    [AllowAnonymous]
    public async Task<ActionResult<PagedResult<BookListItemDto>>> GetAll([FromQuery] BookQuery query, CancellationToken ct)
    {
        return await _mediator.Send(new GetBooksQuery(query), ct);
    }

    // POST /api/books
    [HttpPost]
    public async Task<ActionResult<BookDto>> Create(SaveBookDto dto, CancellationToken ct)
    {
        var book = await _mediator.Send(new CreateBookCommand(dto), ct);
        return CreatedAtAction(nameof(GetById), new { id = book.Id }, book);
    }

    // DELETE /api/books/5
    [HttpDelete("{id:int}")]
    public async Task<IActionResult> Delete(int id, CancellationToken ct)
    {
        await _mediator.Send(new DeleteBookCommand(id), ct);
        return NoContent();
    }

    // GetById, Update — так само
}
```

#### 3. Зміни в `Program.cs`

```csharp
using Library.BLL.Common;                   // новий
using Library.BLL.Features.Books;           // новий

// ...

builder.Services.AddMediatR(cfg =>          // новий: усі обробники зі збірки BLL
    cfg.RegisterServicesFromAssemblyContaining<GetBooksQuery>());
builder.Services.AddHttpContextAccessor();                    // новий (етап 2)
builder.Services.AddScoped<ICurrentUser, CurrentUser>();      // новий (етап 2)
builder.Services.AddSingleton(TimeProvider.System);           // новий (етап 3)
```

### Частина A. Етап 2

#### 4. `ICurrentUser` і його реалізація

```csharp
using Library.DAL.Entities;

namespace Library.BLL.Common;

// Поточний користувач. Використовується лише в обробниках ендпоінтів з [Authorize]
public interface ICurrentUser
{
    int UserId { get; }
    string Role { get; }
}

public static class CurrentUserExtensions
{
    public static bool IsStaff(this ICurrentUser user) =>
        user.Role is RoleNames.Staff or RoleNames.Admin;
}
```

```csharp
using System.Security.Claims;
using Library.BLL.Common;

namespace Library.Api.Auth;

public class CurrentUser : ICurrentUser
{
    private readonly IHttpContextAccessor _accessor;

    public CurrentUser(IHttpContextAccessor accessor)
    {
        _accessor = accessor;
    }

    private ClaimsPrincipal Principal =>
        _accessor.HttpContext?.User ?? throw new InvalidOperationException("Немає поточного HTTP-запиту");

    public int UserId => Principal.GetUserId();   // метод розширення з ПР №7

    public string Role => Principal.FindFirstValue(AppClaims.Role) ?? string.Empty;
}
```

#### 5. Спільні перевірки видач

Допоміжні методи контролера з ПР №7 переходять у статичний клас. Замість `User` вони отримують `ICurrentUser`.

```csharp
using Library.BLL.Common;
using Library.BLL.Dtos;
using Library.DAL.Data;
using Library.DAL.Entities;
using Microsoft.EntityFrameworkCore;

namespace Library.BLL.Features.Loans;

internal static class LoanAccess
{
    public static Task<int?> FindCurrentReaderIdAsync(AppDbContext db, ICurrentUser user, CancellationToken ct)
    {
        return db.Readers
            .Where(r => r.UserId == user.UserId)
            .Select(r => (int?)r.Id)
            .FirstOrDefaultAsync(ct);
    }

    // Обмеження «власник»: null — без обмеження (Staff, Admin), інакше id профілю читача
    public static async Task<int?> GetOwnReaderIdAsync(AppDbContext db, ICurrentUser user, CancellationToken ct)
    {
        if (user.IsStaff())
        {
            return null;
        }

        return await FindCurrentReaderIdAsync(db, user, ct)
            ?? throw new ForbiddenException("Обліковий запис не має профілю читача");
    }

    public static async Task EnsureOwnerAsync(AppDbContext db, ICurrentUser user, int readerId, CancellationToken ct)
    {
        var ownReaderId = await GetOwnReaderIdAsync(db, user, ct);
        if (ownReaderId is not null && ownReaderId != readerId)
        {
            throw new ForbiddenException("Видача належить іншому читачу");
        }
    }

    // 404, якщо видачі немає; 403, якщо вона чужа
    public static async Task<Loan> FindLoanAsync(AppDbContext db, ICurrentUser user, int id, CancellationToken ct)
    {
        var loan = await db.Loans.FindAsync([id], ct)
            ?? throw new NotFoundException("Видача", id);
        await EnsureOwnerAsync(db, user, loan.ReaderId, ct);
        return loan;
    }

    public static void EnsureItemsEditable(Loan loan)
    {
        if (loan.Status != LoanStatus.New)
        {
            throw new ConflictException(
                $"Книги можна змінювати лише у видачі зі статусом New, поточний статус — {loan.Status}");
        }
    }

    public static void EnsureCanChangeStatus(Loan loan, LoanStatus[] allowedFrom, LoanStatus to)
    {
        if (!allowedFrom.Contains(loan.Status))
        {
            throw new ConflictException($"Перехід {loan.Status} → {to} недопустимий");
        }
    }

    // Тіло QueryLoansAsync з ПР №7 без змін
    public static async Task<PagedResult<LoanListItemDto>> QueryLoansAsync(
        AppDbContext db, LoanQuery query, int? readerId, CancellationToken ct)
    {
        IQueryable<Loan> loans = db.Loans;
        // ... фільтри за статусом і readerId, сортування, проєкція в LoanListItemDto
        return await loans
            .Select(l => new LoanListItemDto(
                l.Id, l.Reader.FullName, l.IssueDate, l.DueDate, l.Status,
                l.Items.Count, l.Items.Sum(i => i.Quantity)))
            .ToPagedResultAsync(query, ct);
    }

    // LoadDetailsAsync — з ПР №6 без змін
}
```

#### 6. Запит списку і команда створення

Один запит обслуговує і `/api/loans`, і `/api/me/loans`: різниця лише в тому, чий профіль береться для фільтра.

```csharp
namespace Library.BLL.Features.Loans;

public record GetLoansQuery(LoanQuery Query, bool OnlyMine = false) : IRequest<PagedResult<LoanListItemDto>>;

public class GetLoansHandler : IRequestHandler<GetLoansQuery, PagedResult<LoanListItemDto>>
{
    private readonly AppDbContext _db;
    private readonly ICurrentUser _user;

    public GetLoansHandler(AppDbContext db, ICurrentUser user)
    {
        _db = db;
        _user = user;
    }

    public async Task<PagedResult<LoanListItemDto>> Handle(GetLoansQuery request, CancellationToken ct)
    {
        var query = request.Query;

        if (request.OnlyMine)
        {
            var myReaderId = await LoanAccess.FindCurrentReaderIdAsync(_db, _user, ct);
            return myReaderId is null   // у бібліотекаря й адміністратора профілю читача немає
                ? new PagedResult<LoanListItemDto>([], query.Page, query.PageSize, 0)
                : await LoanAccess.QueryLoansAsync(_db, query, myReaderId, ct);
        }

        // Customer — лише свої, фільтр readerId для нього не діє
        var ownReaderId = await LoanAccess.GetOwnReaderIdAsync(_db, _user, ct);
        return await LoanAccess.QueryLoansAsync(_db, query, ownReaderId ?? query.ReaderId, ct);
    }
}
```

У ПР №7 контролер повертав `ValidationProblem()`, якщо бібліотекар не вказав читача. Обробник не знає про `ModelState`, тому кидає стандартний `ValidationException` з `System.ComponentModel.DataAnnotations`, а `AppExceptionHandler` перетворює його на `400`.

```csharp
using System.ComponentModel.DataAnnotations;

namespace Library.BLL.Features.Loans;

public record CreateLoanCommand(CreateLoanDto Dto) : IRequest<LoanDetailsDto>;

public class CreateLoanHandler : IRequestHandler<CreateLoanCommand, LoanDetailsDto>
{
    private readonly AppDbContext _db;
    private readonly ICurrentUser _user;
    private readonly TimeProvider _time;

    public CreateLoanHandler(AppDbContext db, ICurrentUser user, TimeProvider time)
    {
        _db = db;
        _user = user;
        _time = time;
    }

    public async Task<LoanDetailsDto> Handle(CreateLoanCommand request, CancellationToken ct)
    {
        var dto = request.Dto;

        // Customer — профіль з токена, Staff і Admin — з тіла запиту
        var readerId = await LoanAccess.GetOwnReaderIdAsync(_db, _user, ct)
            ?? dto.ReaderId
            ?? throw new ValidationException("Вкажіть читача (readerId)");

        if (!await _db.Readers.AnyAsync(r => r.Id == readerId, ct))
        {
            throw new NotFoundException("Читач", readerId);
        }

        var loan = new Loan
        {
            ReaderId = readerId,
            IssueDate = dto.IssueDate,
            DueDate = dto.DueDate,
            CreatedAt = _time.GetUtcNow().UtcDateTime,
            Status = LoanStatus.New,
        };
        _db.Loans.Add(loan);
        await _db.SaveChangesAsync(ct);

        return (await LoanAccess.LoadDetailsAsync(_db, loan.Id, ct))!;
    }
}
```

```csharp
// AppExceptionHandler.cs — новий рядок у switch
ValidationException => (StatusCodes.Status400BadRequest, "Некоректні дані"),
```

### Частина A. Етап 3

#### 7. Команди з правилами предметної області

```csharp
namespace Library.BLL.Features.Loans;

public record AddLoanItemCommand(int LoanId, AddLoanItemDto Dto) : IRequest<LoanItemDto>;

public class AddLoanItemHandler : IRequestHandler<AddLoanItemCommand, LoanItemDto>
{
    private readonly AppDbContext _db;
    private readonly ICurrentUser _user;

    public AddLoanItemHandler(AppDbContext db, ICurrentUser user)
    {
        _db = db;
        _user = user;
    }

    public async Task<LoanItemDto> Handle(AddLoanItemCommand request, CancellationToken ct)
    {
        var dto = request.Dto;

        // Перевірки з ПР №6–7: видача існує (404), вона своя (403), статус New (409)
        var loan = await LoanAccess.FindLoanAsync(_db, _user, request.LoanId, ct);
        LoanAccess.EnsureItemsEditable(loan);

        var book = await _db.Books.FindAsync([dto.BookId], ct)
            ?? throw new NotFoundException("Книга", dto.BookId);

        // ПР №8, правило: вистачає вільних примірників
        var issuedCopies = await _db.LoanItems
            .Where(i => i.BookId == book.Id && i.Loan.Status == LoanStatus.Issued)
            .SumAsync(i => i.Quantity, ct);
        var freeCopies = book.TotalCopies - issuedCopies;
        if (dto.Quantity > freeCopies)
        {
            throw new BusinessRuleException(
                $"Вільних примірників книги «{book.Title}»: {freeCopies}, запитано {dto.Quantity}");
        }

        var item = new LoanItem { LoanId = loan.Id, BookId = book.Id, Quantity = dto.Quantity };
        _db.LoanItems.Add(item);
        await _db.SaveChangesAsync(ct);

        return new LoanItemDto(item.Id, book.Id, book.Title, item.Quantity);
    }
}
```

```csharp
namespace Library.BLL.Features.Loans;

public record IssueLoanCommand(int Id) : IRequest;

public class IssueLoanHandler : IRequestHandler<IssueLoanCommand>
{
    private const int MaxCopiesPerReader = 5;

    private readonly AppDbContext _db;
    private readonly ICurrentUser _user;
    private readonly TimeProvider _time;

    public IssueLoanHandler(AppDbContext db, ICurrentUser user, TimeProvider time)
    {
        _db = db;
        _user = user;
        _time = time;
    }

    public async Task Handle(IssueLoanCommand request, CancellationToken ct)
    {
        var loan = await LoanAccess.FindLoanAsync(_db, _user, request.Id, ct);
        LoanAccess.EnsureCanChangeStatus(loan, [LoanStatus.New], LoanStatus.Issued);

        // Правило: порожню видачу не видають
        var copies = await _db.LoanItems
            .Where(i => i.LoanId == loan.Id)
            .SumAsync(i => i.Quantity, ct);
        if (copies == 0)
        {
            throw new BusinessRuleException("Не можна видати видачу без книг");
        }

        // Правило: не більше 5 примірників на руках
        var alreadyIssued = await _db.LoanItems
            .Where(i => i.Loan.ReaderId == loan.ReaderId && i.Loan.Status == LoanStatus.Issued)
            .SumAsync(i => i.Quantity, ct);
        if (alreadyIssued + copies > MaxCopiesPerReader)
        {
            throw new BusinessRuleException(
                $"У читача може бути не більше {MaxCopiesPerReader} книг, на руках уже {alreadyIssued}");
        }

        // Правило з датою: «сьогодні» — з TimeProvider
        var today = DateOnly.FromDateTime(_time.GetUtcNow().UtcDateTime);
        if (loan.DueDate < today)
        {
            throw new ConflictException($"Дата повернення {loan.DueDate} уже минула");
        }

        loan.Status = LoanStatus.Issued;
        await _db.SaveChangesAsync(ct);
    }
}
```

`ReturnLoan` і `CancelLoan` — такі самі короткі обробники без правил: `FindLoanAsync`, `EnsureCanChangeStatus`, зміна статусу, `SaveChangesAsync`.

#### 8. Повний скелет — контролер видач

Разом з обробниками (приклади №5–7 і аналогічні для решти дій) утворює робочий проєкт. Атрибути `[Authorize]` з перевіркою ролей лишаються тут, атрибути `[ProducesResponseType]` — як у ПР №7 (тут пропущено для стислості).

```csharp
using Library.Api.Auth;
using Library.BLL.Common;
using Library.BLL.Dtos;
using Library.BLL.Features.Loans;
using MediatR;
using Microsoft.AspNetCore.Authorization;
using Microsoft.AspNetCore.Mvc;

namespace Library.Api.Controllers;

[ApiController]
[Route("api/loans")]
[Authorize]
public class LoansController : ControllerBase
{
    private readonly IMediator _mediator;

    public LoansController(IMediator mediator)
    {
        _mediator = mediator;
    }

    [HttpGet]
    public async Task<ActionResult<PagedResult<LoanListItemDto>>> GetAll([FromQuery] LoanQuery query, CancellationToken ct) =>
        await _mediator.Send(new GetLoansQuery(query), ct);

    [HttpGet("/api/me/loans")]
    public async Task<ActionResult<PagedResult<LoanListItemDto>>> GetMine([FromQuery] LoanQuery query, CancellationToken ct) =>
        await _mediator.Send(new GetLoansQuery(query, OnlyMine: true), ct);

    [HttpGet("/api/readers/{readerId:int}/loans")]
    [Authorize(Policy = Policies.StaffOnly)]
    public async Task<ActionResult<PagedResult<LoanListItemDto>>> GetByReader(
        int readerId, [FromQuery] LoanQuery query, CancellationToken ct) =>
        await _mediator.Send(new GetReaderLoansQuery(readerId, query), ct);

    [HttpGet("{id:int}")]
    public async Task<ActionResult<LoanDetailsDto>> GetById(int id, CancellationToken ct) =>
        await _mediator.Send(new GetLoanByIdQuery(id), ct);

    [HttpPost]
    public async Task<ActionResult<LoanDetailsDto>> Create(CreateLoanDto dto, CancellationToken ct)
    {
        var loan = await _mediator.Send(new CreateLoanCommand(dto), ct);
        return CreatedAtAction(nameof(GetById), new { id = loan.Id }, loan);
    }

    [HttpPost("{id:int}/books")]
    public async Task<ActionResult<LoanItemDto>> AddItem(int id, AddLoanItemDto dto, CancellationToken ct)
    {
        var item = await _mediator.Send(new AddLoanItemCommand(id, dto), ct);
        return CreatedAtAction(nameof(GetById), new { id }, item);
    }

    [HttpPut("{id:int}/books/{lineId:int}")]
    public async Task<IActionResult> UpdateItem(int id, int lineId, UpdateLoanItemDto dto, CancellationToken ct)
    {
        await _mediator.Send(new UpdateLoanItemCommand(id, lineId, dto), ct);
        return NoContent();
    }

    [HttpDelete("{id:int}/books/{lineId:int}")]
    public async Task<IActionResult> RemoveItem(int id, int lineId, CancellationToken ct)
    {
        await _mediator.Send(new RemoveLoanItemCommand(id, lineId), ct);
        return NoContent();
    }

    [HttpPost("{id:int}/issue")]
    [Authorize(Policy = Policies.StaffOnly)]
    public async Task<IActionResult> Issue(int id, CancellationToken ct)
    {
        await _mediator.Send(new IssueLoanCommand(id), ct);
        return NoContent();
    }

    [HttpPost("{id:int}/return")]
    [Authorize(Policy = Policies.StaffOnly)]
    public async Task<IActionResult> Return(int id, CancellationToken ct)
    {
        await _mediator.Send(new ReturnLoanCommand(id), ct);
        return NoContent();
    }

    [HttpPost("{id:int}/cancel")]
    public async Task<IActionResult> Cancel(int id, CancellationToken ct)
    {
        await _mediator.Send(new CancelLoanCommand(id), ct);
        return NoContent();
    }
}
```

### Частина B. Етап 4

#### 9. Проєкт тестів і хелпер бази

Створити проєкт за шаблоном **xUnit Test Project** (.NET 10) `Library.Tests`, додати посилання на `Library.BLL` і NuGet-пакет `Moq`. EF Core і SQLite підтягнуться транзитивно через BLL і DAL.

Хелпер створює для кожного тесту окрему порожню базу в пам'яті з тією самою схемою, що й `app.db`. Ролі — довідкові дані, тому хелпер додає їх одразу.

```csharp
using Library.DAL.Data;
using Library.DAL.Entities;
using Microsoft.Data.Sqlite;
using Microsoft.EntityFrameworkCore;

namespace Library.Tests;

public sealed class TestDb : IDisposable
{
    private readonly SqliteConnection _connection;

    public TestDb()
    {
        // База в пам'яті існує, поки відкрите з'єднання
        _connection = new SqliteConnection("Data Source=:memory:");
        _connection.Open();

        var options = new DbContextOptionsBuilder<AppDbContext>()
            .UseSqlite(_connection)
            .Options;
        Context = new AppDbContext(options);
        Context.Database.EnsureCreated();   // таблиці за моделлю з DAL, без даних

        Context.Roles.AddRange(
            new Role { Name = RoleNames.Admin },
            new Role { Name = RoleNames.Staff },
            new Role { Name = RoleNames.Customer });
        Context.SaveChanges();
    }

    public AppDbContext Context { get; }

    public void Dispose()
    {
        Context.Dispose();
        _connection.Dispose();
    }
}
```

З'єднання відкриває хелпер, а не EF Core, тому перехоплювач кирилиці з kit (`SqliteUnicodeInterceptor`) у тестах не спрацьовує. Для тестів обробників з правилами це неважливо; пошук кирилицею в тестах перевіряти не потрібно.

Методи для Arrange: кожен додає запис з мінімальним набором полів і повертає його. Зберігає зміни сам тест.

```csharp
using Library.BLL.Common;
using Library.DAL.Data;
using Library.DAL.Entities;
using Moq;

namespace Library.Tests;

public static class TestData
{
    private static int _counter;

    public static Book AddBook(AppDbContext db, int totalCopies = 3)
    {
        var n = Interlocked.Increment(ref _counter);
        var book = new Book
        {
            Author = new Author { FullName = $"Автор {n}" },
            Isbn = n.ToString("D13"),   // унікальний ISBN з 13 цифр
            Title = $"Книга {n}",
            Year = 2000,
            TotalCopies = totalCopies,
        };
        db.Books.Add(book);
        return book;
    }

    // userId задано — читач з обліковим записом Customer з цим id
    public static Reader AddReader(AppDbContext db, int? userId = null)
    {
        var n = Interlocked.Increment(ref _counter);
        var reader = new Reader { FullName = $"Читач {n}" };
        if (userId is not null)
        {
            reader.User = new User
            {
                Id = userId.Value,
                Email = $"reader{n}@test.com",
                PasswordHash = "-",
                RoleId = db.Roles.Single(r => r.Name == RoleNames.Customer).Id,
                CreatedAt = DateTime.UtcNow,
            };
        }

        db.Readers.Add(reader);
        return reader;
    }

    public static Loan AddLoan(AppDbContext db, Reader reader, LoanStatus status = LoanStatus.New)
    {
        var loan = new Loan
        {
            Reader = reader,
            IssueDate = new DateOnly(2026, 12, 1),
            DueDate = new DateOnly(2026, 12, 15),
            CreatedAt = new DateTime(2026, 12, 1, 9, 0, 0, DateTimeKind.Utc),
            Status = status,
        };
        db.Loans.Add(loan);
        return loan;
    }

    public static ICurrentUser CurrentUser(int userId, string role)
    {
        var mock = new Mock<ICurrentUser>();
        mock.Setup(u => u.UserId).Returns(userId);
        mock.Setup(u => u.Role).Returns(role);
        return mock.Object;
    }

    public static TimeProvider Clock(DateTime utcNow)
    {
        var mock = new Mock<TimeProvider>();
        mock.Setup(t => t.GetUtcNow()).Returns(new DateTimeOffset(utcNow, TimeSpan.Zero));
        return mock.Object;
    }
}
```

#### 10. Тести команди: успіх, відсутній запис, порушення правила

```csharp
using Library.BLL.Common;
using Library.BLL.Dtos;
using Library.BLL.Features.Loans;
using Library.DAL.Entities;
using Microsoft.EntityFrameworkCore;

namespace Library.Tests;

public class AddLoanItemHandlerTests : IDisposable
{
    private readonly TestDb _db = new();   // нова база для кожного тесту

    public void Dispose() => _db.Dispose();

    [Fact]
    public async Task Handle_EnoughCopies_AddsItem()
    {
        // Arrange
        var book = TestData.AddBook(_db.Context, totalCopies: 3);
        var reader = TestData.AddReader(_db.Context, userId: 10);
        var loan = TestData.AddLoan(_db.Context, reader);
        await _db.Context.SaveChangesAsync();

        var handler = new AddLoanItemHandler(_db.Context, TestData.CurrentUser(10, RoleNames.Customer));

        // Act
        var result = await handler.Handle(
            new AddLoanItemCommand(loan.Id, new AddLoanItemDto(book.Id, 2)), CancellationToken.None);

        // Assert — читаємо з бази, а не з відстежених об'єктів
        _db.Context.ChangeTracker.Clear();
        var saved = await _db.Context.LoanItems.SingleAsync();
        Assert.Equal(result.Id, saved.Id);
        Assert.Equal(loan.Id, saved.LoanId);
        Assert.Equal(2, saved.Quantity);
    }

    [Fact]
    public async Task Handle_LoanNotFound_ThrowsNotFound()
    {
        // Arrange
        var book = TestData.AddBook(_db.Context);
        await _db.Context.SaveChangesAsync();

        var handler = new AddLoanItemHandler(_db.Context, TestData.CurrentUser(1, RoleNames.Staff));

        // Act + Assert
        await Assert.ThrowsAsync<NotFoundException>(() => handler.Handle(
            new AddLoanItemCommand(999, new AddLoanItemDto(book.Id, 1)), CancellationToken.None));
    }

    [Fact]
    public async Task Handle_NotEnoughCopies_ThrowsBusinessRule()
    {
        // Arrange: обидва примірники вже на руках в іншого читача
        var book = TestData.AddBook(_db.Context, totalCopies: 2);
        var otherLoan = TestData.AddLoan(_db.Context, TestData.AddReader(_db.Context), LoanStatus.Issued);
        otherLoan.Items.Add(new LoanItem { Book = book, Quantity = 2 });

        var loan = TestData.AddLoan(_db.Context, TestData.AddReader(_db.Context, userId: 10));
        await _db.Context.SaveChangesAsync();

        var handler = new AddLoanItemHandler(_db.Context, TestData.CurrentUser(10, RoleNames.Customer));

        // Act + Assert
        await Assert.ThrowsAsync<BusinessRuleException>(() => handler.Handle(
            new AddLoanItemCommand(loan.Id, new AddLoanItemDto(book.Id, 1)), CancellationToken.None));
    }
}
```

#### 11. `[Theory]` і мок `TimeProvider`

```csharp
public class IssueLoanHandlerTests : IDisposable
{
    private readonly TestDb _db = new();
    private readonly TimeProvider _clock = TestData.Clock(new DateTime(2026, 12, 5, 12, 0, 0, DateTimeKind.Utc));

    public void Dispose() => _db.Dispose();

    [Fact]
    public async Task Handle_EmptyLoan_ThrowsBusinessRule()
    {
        var loan = TestData.AddLoan(_db.Context, TestData.AddReader(_db.Context));
        await _db.Context.SaveChangesAsync();

        var handler = new IssueLoanHandler(_db.Context, TestData.CurrentUser(1, RoleNames.Staff), _clock);

        await Assert.ThrowsAsync<BusinessRuleException>(() =>
            handler.Handle(new IssueLoanCommand(loan.Id), CancellationToken.None));
    }

    // На руках уже alreadyIssued примірників, у новій видачі — inLoan
    [Theory]
    [InlineData(5, 1)]
    [InlineData(3, 3)]
    public async Task Handle_MoreThanFiveCopies_ThrowsBusinessRule(int alreadyIssued, int inLoan)
    {
        var reader = TestData.AddReader(_db.Context);
        var issued = TestData.AddLoan(_db.Context, reader, LoanStatus.Issued);
        issued.Items.Add(new LoanItem { Book = TestData.AddBook(_db.Context, totalCopies: 10), Quantity = alreadyIssued });

        var loan = TestData.AddLoan(_db.Context, reader);
        loan.Items.Add(new LoanItem { Book = TestData.AddBook(_db.Context, totalCopies: 10), Quantity = inLoan });
        await _db.Context.SaveChangesAsync();

        var handler = new IssueLoanHandler(_db.Context, TestData.CurrentUser(1, RoleNames.Staff), _clock);

        await Assert.ThrowsAsync<BusinessRuleException>(() =>
            handler.Handle(new IssueLoanCommand(loan.Id), CancellationToken.None));
    }
}
```

Дата в моку (5 грудня) раніше за `DueDate` з `TestData.AddLoan` (15 грудня), тому правило дати в цих тестах не спрацьовує, і тест перевіряє саме те правило, що в назві.

#### 12. Тести запиту: власник і бібліотекар

```csharp
public class GetLoansHandlerTests : IDisposable
{
    private readonly TestDb _db = new();

    public void Dispose() => _db.Dispose();

    [Fact]
    public async Task Handle_Customer_ReturnsOnlyOwnLoans()
    {
        // Arrange: дві видачі поточного читача і одна чужа
        var me = TestData.AddReader(_db.Context, userId: 10);
        var own1 = TestData.AddLoan(_db.Context, me);
        var own2 = TestData.AddLoan(_db.Context, me);
        TestData.AddLoan(_db.Context, TestData.AddReader(_db.Context, userId: 20));
        await _db.Context.SaveChangesAsync();

        var handler = new GetLoansHandler(_db.Context, TestData.CurrentUser(10, RoleNames.Customer));

        // Act
        var result = await handler.Handle(new GetLoansQuery(new LoanQuery()), CancellationToken.None);

        // Assert
        Assert.Equal(2, result.TotalCount);
        Assert.Equal(new[] { own1.Id, own2.Id }, result.Items.Select(l => l.Id).Order());
    }

    [Fact]
    public async Task Handle_Staff_ReturnsAllLoans()
    {
        TestData.AddLoan(_db.Context, TestData.AddReader(_db.Context, userId: 10));
        TestData.AddLoan(_db.Context, TestData.AddReader(_db.Context, userId: 20));
        TestData.AddLoan(_db.Context, TestData.AddReader(_db.Context));
        await _db.Context.SaveChangesAsync();

        var handler = new GetLoansHandler(_db.Context, TestData.CurrentUser(1, RoleNames.Staff));

        var result = await handler.Handle(new GetLoansQuery(new LoanQuery()), CancellationToken.None);

        Assert.Equal(3, result.TotalCount);
    }
}
```

## Порядок виконання

### Частина A

**Етап 1. Проєкт BLL і каталог**

1. Створити проєкт `<Варіант>.BLL` (Class Library, .NET 10), налаштувати посилання `Api` → `BLL` → `DAL`, встановити в BLL пакет `MediatR` версії 12.5.0 (приклад №1).
2. Перенести в BLL DTO, пагінацію й винятки, оновити простори імен. Зібрати рішення.
3. Зареєструвати MediatR у `Program.cs` (приклад №3).
4. Створити обробники групи й елемента каталогу, переписати їхні контролери на `IMediator` (приклад №2). Перевірити каталог у Scalar: відповіді мають бути такими самими, як до перенесення.

**Етап 2. Операції, профілі, користувачі**

5. Описати `ICurrentUser` у BLL і `CurrentUser` в API, зареєструвати їх (приклади №3 і №4).
6. Перенести допоміжні методи контролера операції в `<Операція>Access` (приклад №5).
7. Створити обробники операції, позицій, дій зі статусом, профілів, `/api/me` і користувачів; переписати контролери (приклади №6 і №8). Додати `ValidationException` в `AppExceptionHandler`.
8. Переконатися, що жоден контролер, крім `AuthController`, не отримує `AppDbContext`. Повторити в Scalar сценарії доступу з ПР №7.

**Етап 3. Правила предметної області**

9. Зареєструвати `TimeProvider.System` і реалізувати правила свого варіанта в обробниках (приклад №7). Перевірити кожне правило в Scalar: і порушення (`409`/`422`), і успіх.

### Частина B

**Етап 4. Тести обробників**

10. Створити проєкт `<Варіант>.Tests` (xUnit Test Project), додати посилання на BLL і пакет `Moq`, перенести `TestDb` і `TestData`, замінивши сутності бібліотеки на сутності свого варіанта (приклад №9).
11. Написати тести обробників зі стовпця «ПР №8: тести» свого варіанта (приклади №10–12).
12. Запустити тести: Test Explorer у Visual Studio або Rider чи `dotnet test` у папці рішення. Перевірити, що тест справді щось перевіряє: тимчасово закоментувати правило в обробнику — відповідний тест має впасти.

**Наприкінці**

13. Закомітити проєкт у Git. Перевірити, що `app.db` у робочому стані, а всі тести проходять.

## Варіанти завдань

Варіант той самий, що й у ПР №5–7. Нових ендпоінтів і змін у DAL немає.

Спільні правила для всіх варіантів:

- В обробники переносяться всі ендпоінти, крім `POST /api/auth/register` і `POST /api/auth/login`.
- Назви повідомлень і обробників — за ресурсами й діями свого варіанта:

| Ресурс | Запити | Команди |
|---|---|---|
| Група | `GetXxxs`, `GetXxxById`, `GetXxxItems` | `CreateXxx`, `UpdateXxx`, `DeleteXxx` |
| Елемент | `GetXxxs`, `GetXxxById` | `CreateXxx`, `UpdateXxx`, `DeleteXxx` |
| Профіль | `GetXxxs`, `GetXxxOperations` | — |
| Операція | `GetXxxs` (і для `/api/me/…`), `GetXxxById` | `CreateXxx`, `AddXxxLine`, `UpdateXxxLine`, `RemoveXxxLine`, по команді на кожну дію зі статусом |
| Користувач | `GetMe`, `GetUsers` | `ChangeUserRole` |

Наприклад, у магазині: `GetProductsQuery`, `ConfirmOrderCommand`, `AddOrderItemCommand`; у готелі: `CheckInBookingCommand`, `AddBookingRoomCommand`.

- Повідомлення винятку правила пояснює, що саме не так, з конкретними значеннями: «Залишок товару "Ноутбук": 2, запитано 5».
- Правила зі стовпця «Р» — для вищої оцінки.

### Варіант 1. Інтернет-магазин

| Правило | | Помилка |
|---|---|---|
| Кількість у позиції не більша за залишок товару (`Stock`) — під час додавання і зміни позиції | М | `422` |
| Порожнє замовлення не підтверджується | М | `422` |
| Підтвердження (`confirm`) списує залишок товарів замовлення | М | — |
| Скасування підтвердженого замовлення повертає залишок; скасування нового залишку не змінює | М | — |

| Обробник | Тести |
|---|---|
| `AddOrderItemHandler` | успіх; замовлення немає (`NotFoundException`); кількість більша за залишок (`BusinessRuleException`) |
| `ConfirmOrderHandler` | успіх і залишок зменшено; замовлення немає; порожнє замовлення (`BusinessRuleException`) |
| `GetOrdersHandler` | `Customer` бачить лише свої; `Staff` — усі |

**Рекомендація:** зміна статусу і зміна залишків зберігаються одним `SaveChangesAsync`: якщо збереження не вдалося, не змінюється ні те, ні інше. У тесті підтвердження перевірити залишок товару після `ChangeTracker.Clear()`.

### Варіант 2. Готель

| Правило | | Помилка |
|---|---|---|
| Номер вільний на дати бронювання: немає іншого бронювання зі статусом Booked або CheckedIn, дати якого перетинаються | М | `409` |
| `GuestsCount` не більший за `Capacity` номера — під час додавання і зміни | М | `422` |
| Вартість бронювання = кількість ночей × сума цін номерів (поле `TotalPrice` у `BookingDetailsDto`) | М | — |
| Скасування лише до дати заїзду (`TimeProvider`) | М | `409` |

| Обробник | Тести |
|---|---|
| `AddBookingRoomHandler` | успіх; бронювання немає; номер зайнятий на ці дати (`ConflictException`) |
| `CancelBookingHandler` | успіх; бронювання немає; дата заїзду минула (`ConflictException`) |
| `GetBookingsHandler` | `Customer` бачить лише свої; `Staff` — усі |

**Рекомендація:** два періоди перетинаються, якщо `інший.CheckIn < цей.CheckOut && цей.CheckIn < інший.CheckOut`. Виїзд одного гостя в день заїзду іншого — не перетин. Поточне бронювання з перевірки виключається. У тестах скасування дата в моку `TimeProvider` задається відносно `CheckIn` тестового бронювання.

### Варіант 3. Автосервіс

| Правило | | Помилка |
|---|---|---|
| Одна послуга не додається в замовлення двічі | М | `409` |
| Роботу не почати (`start`) з порожнім замовленням | М | `422` |
| На один держномер лише одне активне замовлення (New або InProgress) — під час створення | М | `409` |
| Сума замовлення в `WorkOrderDetailsDto` | М | — |
| Знижка 10 % для клієнта з 5+ оплаченими замовленнями (поле в `WorkOrderDetailsDto`) | Р | — |

| Обробник | Тести |
|---|---|
| `AddWorkOrderLineHandler` | успіх; замовлення немає; послуга вже є в замовленні (`ConflictException`) |
| `StartWorkOrderHandler` | успіх; замовлення немає; замовлення порожнє (`BusinessRuleException`) |
| `GetWorkOrdersHandler` | `Customer` бачить лише свої; `Staff` — усі |

**Рекомендація:** дубль послуги перевіряється `AnyAsync` до збереження. Унікальний індекс (`WorkOrderId`, `ServiceId`) у kit теж не пропустить дубль, але дасть `500`, а не `409`. Держномер порівнюється після `Trim().ToUpper()`, як фільтр з ПР №6.

### Варіант 4. Доставка їжі

| Правило | | Помилка |
|---|---|---|
| Усі страви замовлення з одного ресторану | М | `422` |
| Страва доступна (`IsAvailable`), а її ресторан відкритий (`IsOpen`) | М | `422` |
| У Cooking (`start-cooking`) лише непорожнє замовлення із сумою ≥ `MinOrderAmount` ресторану | М | `422` |
| Скасування лише в New | М | `409` |

| Обробник | Тести |
|---|---|
| `AddOrderItemHandler` | успіх; замовлення немає; страва з іншого ресторану (`BusinessRuleException`) |
| `StartCookingHandler` | успіх; замовлення немає; сума менша за мінімальну (`BusinessRuleException`) |
| `GetOrdersHandler` | `Customer` бачить лише свої; `Staff` — усі |

**Рекомендація:** ресторан замовлення визначається за першою позицією, як у ПР №6. Для першої страви в порожньому замовленні правило «один ресторан» не перевіряється. Сума рахується як `Sum(i => i.Quantity * i.UnitPrice)`.

## Вимоги до звіту

Звіт з практичної роботи оформлюється у вигляді документа (PDF/DOCX) та має містити:

- титульний аркуш;
- тему, мету та номер варіанта завдання;
- схему рішення: проєкти, посилання між ними, вміст кожного проєкту (знімок Solution Explorer або діаграма);
- таблицю «ендпоінт → команда або запит → обробник» для всіх ендпоінтів;
- таблицю правил предметної області свого варіанта з кодами помилок;
- лістинг: два обробники з правилами, `ICurrentUser` і `CurrentUser`, один контролер після перенесення, тестовий клас;
- знімки екрана:
  - Scalar: порушення кожного правила (`409`/`422`) з повідомленням;
  - Test Explorer або вивід `dotnet test`: усі тести пройшли;
  - тест, що впав після тимчасового вимкнення правила (етап 4, крок 12);
- посилання на репозиторій GitHub;
- висновки (2–4 речення) щодо отриманих результатів.

## Контрольні питання

1. Які рівні має застосунок після цієї роботи? Що лежить у кожному проєкті і в який бік ідуть залежності?
2. Чому BLL не посилається на ASP.NET Core? Що це дає для тестування?
3. Чому в курсі не використовуються Repository і Unit of Work поверх EF Core?
4. Чим команда відрізняється від запиту в CQRS? Наведіть по два приклади зі свого варіанта.
5. Як MediatR знаходить обробник для повідомлення? Що станеться, якщо обробника немає?
6. Чому контролер викликає лише `IMediator`? Що в контролері лишається і чому (`CreatedAtAction`, `[Authorize]`)?
7. Навіщо `ICurrentUser`? Чому інтерфейс оголошено в BLL, а реалізацію — в API?
8. Яку перевірку доступу виконує атрибут `[Authorize]`, а яку — обробник? Чому їх не можна поміняти місцями?
9. Чим правило предметної області відрізняється від валідації DTO? Коли правило дає `409`, а коли `422`?
10. Навіщо `TimeProvider`? Що станеться з тестом правила дат, якщо обробник використовує `DateTime.UtcNow`?
11. З яких частин складається модульний тест? Чим `[Theory]` відрізняється від `[Fact]`?
12. Чому в тестах `AppDbContext` не мокається, а замінюється базою SQLite в пам'яті? Чому кожен тест отримує окрему базу?
13. Що таке мок? Що поверне властивість мока без `Setup`?
14. Як переконатися, що тест справді перевіряє правило, а не проходить за будь-якого коду?

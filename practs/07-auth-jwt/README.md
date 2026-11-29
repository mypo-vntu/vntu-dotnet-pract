# Практична робота №7. Автентифікація та авторизація: JWT і ролі

## Мета роботи

Навчитися реалізовувати автентифікацію користувачів у ASP.NET Core Web API за допомогою JWT: реєстрацію, вхід, зберігання паролів у вигляді хешу, видачу й перевірку токена. Навчитися розмежовувати доступ до ендпоінтів за ролями й політиками авторизації, обмежувати користувача його власними записами і використовувати статус коди `401` і `403`.

## Загальні завдання (обов'язкові для будь-якого варіанта)

Робота продовжує проєкт ПР №6 у тому самому репозиторії й з тим самим варіантом. Data kit не змінюється: таблиці `Roles` і `Users` уже є в `app.db`, а в базі є чотири користувачі з відомими паролями (див. «Користувачі в базі» нижче). Робота складається з трьох етапів, кожен спирається на попередній.

**Етап 1. Вхід і токен**

- Описати параметри JWT (видавець, отримувач, ключ, термін дії) класом Options і секцією `Jwt` в `appsettings.json`. Ключ підпису зберігається в User Secrets, а не в `appsettings.json`.
- Створити службу `TokenService`, що видає JWT з клеймами: id користувача, email, роль, термін дії.
- `POST /api/auth/register` — реєстрація. Новий користувач завжди отримує роль `Customer`, а разом з ним створюється профіль клієнта (одним `SaveChangesAsync`). Пароль зберігається лише як хеш від `PasswordHasher`.
- `POST /api/auth/login` — вхід. Повертає токен або `401` з однаковим повідомленням для неіснуючого email і неправильного пароля.
- `GET /api/me` — дані поточного користувача і його профілю. Id користувача береться з токена.
- Налаштувати в Scalar передавання токена в заголовку `Authorization: Bearer ...`.

**Етап 2. Ролі й політики**

- Описати політики `AdminOnly` (лише `Admin`) і `StaffOnly` (`Staff` і `Admin`).
- Захистити всі ендпоінти ПР №5–6 атрибутами `[Authorize]` і `[AllowAnonymous]` за матрицею доступу (розділ «Варіанти завдань»).
- Відмови `401` і `403` повертаються у форматі ProblemDetails. Додати виняток `ForbiddenException` і його обробку в `AppExceptionHandler` (`403`).
- Адміністрування: `GET /api/users` з пагінацією і `PUT /api/users/{id}/role` (лише `Admin`). Адміністратор не може зняти роль `Admin` із себе (`409`).

**Етап 3. Власні записи**

- Правило «власник»: `Customer` бачить і змінює лише операції свого профілю. Список повертає лише його операції, а звернення до чужої операції за id дає `403`.
- Під час створення операції `Customer` не вказує профіль: він береться з токена. `Staff` і `Admin` вказують профіль у тілі запиту.
- `GET /api/me/<операції>` — операції поточного користувача.
- Профілі клієнтів лише для читання (`StaffOnly`): список з пагінацією і операції обраного профілю (`404`, якщо профілю немає).

**На кожному етапі:** захищені методи позначаються `[ProducesResponseType]` з кодами `401` і `403` і перевіряються в Scalar від імені різних користувачів: без токена, `Customer`, `Staff`, `Admin`.

## Необхідні NuGet-пакети

| Пакет | Версія | Проєкт | Навіщо |
|---|---|---|---|
| `Microsoft.AspNetCore.Authentication.JwtBearer` | остання `10.0.x`, **не** `11.x` | `<Варіант>.Api` | перевірка токена (`AddJwtBearer`) і видача токена (`JsonWebTokenHandler`, `SymmetricSecurityKey` підтягуються разом з ним) |

Не потребують пакетів:

- `PasswordHasher<TUser>` — входить до ASP.NET Core (простір імен `Microsoft.AspNetCore.Identity`). Пакет `Microsoft.AspNetCore.Identity.EntityFrameworkCore` **не** встановлювати: він додає власні таблиці Identity, а таблиці `Users` і `Roles` уже є в kit.
- Додаткові завдання: обмеження частоти запитів (`AddRateLimiter`) і CORS (`AddCors`) теж входять до ASP.NET Core.

Пакети з ПР №5 лишаються без змін.

## Теоретичні відомості

Нижче — засоби ASP.NET Core, які знадобляться для виконання цієї роботи (детальніше про кожен — за посиланням на MS Learn). Розділи йдуть у порядку етапів. Приклади, як і в ПР №5–6, наведено на домені «Бібліотека»: читач (`Customer`) бере книги, бібліотекар (`Staff`) видає їх і приймає назад.

### Етап 1. Вхід і токен

#### Автентифікація й авторизація

**Автентифікація** відповідає на питання «хто це?»: сервер перевіряє email і пароль і запам'ятовує, хто надіслав запит. **Авторизація** відповідає на питання «чи можна йому це?»: сервер перевіряє, чи дозволена дія користувачу з цією роллю і над цим записом.

| Код | Коли | Приклад |
|---|---|---|
| `401 Unauthorized` | сервер не знає, хто надіслав запит: токена немає, він прострочений або підроблений | `POST /api/books` без заголовка `Authorization` |
| `403 Forbidden` | користувача впізнано, але дія йому заборонена | читач викликає `POST /api/books`; читач відкриває чужу видачу |

P.S. Назва `401 Unauthorized` історично неточна: насправді вона означає «не автентифіковано».

[learn.microsoft.com/aspnet/core/security/authentication](https://learn.microsoft.com/aspnet/core/security/authentication/) · [learn.microsoft.com/aspnet/core/security/authorization/introduction](https://learn.microsoft.com/aspnet/core/security/authorization/introduction)

#### Вхід за токеном

HTTP не зберігає стану між запитами: сервер не пам'ятає, що минулий запит надіслав той самий клієнт. Тому після входу клієнт має доводити, хто він, у кожному запиті. Вхід за токеном відбувається так:

1. Клієнт надсилає email і пароль на `POST /api/auth/login`.
2. Сервер знаходить користувача, перевіряє пароль і повертає **токен** — рядок, підписаний секретним ключем сервера.
3. Клієнт додає токен до кожного наступного запиту в заголовку `Authorization: Bearer <токен>`.
4. Middleware автентифікації перевіряє підпис і термін дії токена і заповнює `User` — дані поточного користувача, доступні в контролері.

Сервер не зберігає виданих токенів: щоб упізнати користувача, йому досить перевірити підпис. Звідси наслідок: токен діє до кінця свого терміну, навіть якщо роль користувача вже змінили в базі. Нову роль користувач отримає з наступним входом.

#### JWT

**JWT** (JSON Web Token) — формат токена з трьох частин, розділених крапками: `header.payload.signature`.

- **header** — алгоритм підпису, наприклад `{"alg": "HS256", "typ": "JWT"}`;
- **payload** — **клейми** (claims), тобто твердження про користувача;
- **signature** — підпис перших двох частин секретним ключем сервера.

Кожна частина закодована Base64Url. Це кодування, а не шифрування: payload може прочитати будь-хто, наприклад на [jwt.io](https://jwt.io). Тому в токен не кладуть паролів і персональних даних. Підробити токен не можна: зміна будь-якого символу в payload робить підпис недійсним, а підписати заново без ключа неможливо.

Payload токена читача з цієї роботи:

```json
{
  "sub": "3",
  "email": "customer@example.com",
  "role": "Customer",
  "exp": 1767225600,
  "iss": "Library.Api",
  "aud": "Library.Client"
}
```

| Клейм | Значення |
|---|---|
| `sub` (subject) | id користувача |
| `email`, `role` | email і роль |
| `exp` (expiration) | момент, після якого токен недійсний (секунди від 01.01.1970, UTC) |
| `iss` (issuer) | хто видав токен |
| `aud` (audience) | для кого токен призначений |

[learn.microsoft.com/aspnet/core/security/authentication/configure-jwt-bearer-authentication](https://learn.microsoft.com/aspnet/core/security/authentication/configure-jwt-bearer-authentication)

#### Хешування паролів

Пароль не зберігають у базі ні у відкритому вигляді, ні зашифрованим: якщо базу вкрадуть, паролі не мають бути відомі навіть адміністратору. Зберігається **хеш** — результат односторонньої функції, з якого пароль не відновити. Під час входу сервер хешує введений пароль і порівнює результат зі збереженим.

**`PasswordHasher<TUser>`** — клас з ASP.NET Core Identity. Він додає до кожного пароля випадкову **сіль**, тому однакові паролі мають різні хеші, і застосовує алгоритм PBKDF2 з великою кількістю повторів, щоб перебір паролів був повільним. Сіль і параметри алгоритму зберігаються в тому самому рядку, що й хеш.

| Метод | Що робить |
|---|---|
| `HashPassword(user, password)` | повертає рядок для `User.PasswordHash` |
| `VerifyHashedPassword(user, hash, password)` | повертає `Success`, `SuccessRehashNeeded` або `Failed` |

Клас входить до ASP.NET Core, окремий NuGet-пакет для нього не потрібен. Хеші seed-користувачів у kit створено ним же, тому їхні паролі перевіряються без змін.

Однакова відповідь на неіснуючий email і неправильний пароль не дає зловмиснику дізнатися, які email зареєстровано в системі.

[learn.microsoft.com/dotnet/api/microsoft.aspnetcore.identity.passwordhasher-1](https://learn.microsoft.com/dotnet/api/microsoft.aspnetcore.identity.passwordhasher-1)

#### Параметри JWT: Options і User Secrets

Параметри токена зручно описати класом і прив'язати до секції конфігурації (**Options pattern**): `builder.Services.Configure<JwtOptions>(builder.Configuration.GetSection("Jwt"))`. Служба, якій вони потрібні, отримує їх через конструктор як `IOptions<JwtOptions>`.

**Ключ підпису** — секретні дані. Хто його знає, той може формувати й видати токени. Оскільки файл `appsettings.json` потрапляє в Git, а далі у віддалений репозиторій на сторонньому ресурсі, таким чином, якщо зловмисник отримає доступ до вашого репозиторію або файлу конфігурації, то він знатиме всі ваші "секретні змінні". Через це під час розробки ключ зберігають в **User Secrets** (файл в профілі користувача ОС, поза папкою проєкту). У середовищі Development (тобто при розробці) значення з User Secrets автоматично додаються до конфігурації й перекривають значення з `appsettings.json`. 

**P.S.** При реальному розгортанні проєкту такого роду інформація або зберігається в змінних середовища (ENV Variables) або у спеціальному сховищі накшталт Azure KeyVaul.

Управління **User Secrets** в різних IDE:

- **Visual Studio** — контекстне меню API-проєкту → **Manage User Secrets**, у файл `secrets.json` додати `{ "Jwt": { "Key": "..." } }`.
- **Rider** — контекстне меню проєкту → **Tools** → **.NET User Secrets**.
- **Термінал** — у папці API-проєкту: `dotnet user-secrets init`, потім `dotnet user-secrets set "Jwt:Key" "..."`.

Для алгоритму HS256 ключ має бути не коротшим за 32 байти (32 латинські символи).

[learn.microsoft.com/aspnet/core/security/app-secrets](https://learn.microsoft.com/aspnet/core/security/app-secrets) · [learn.microsoft.com/aspnet/core/fundamentals/configuration/options](https://learn.microsoft.com/aspnet/core/fundamentals/configuration/options)

#### Middleware автентифікації JwtBearer

Перевірку токена виконує схема автентифікації **JwtBearer** з NuGet-пакета `Microsoft.AspNetCore.Authentication.JwtBearer` (останньої версії 10.0.x: версія 11.x призначена для .NET 11 і на проєкт .NET 10 не встановиться). Для неї задають `TokenValidationParameters` — що саме перевіряти: видавця, отримувача, ключ підпису. Термін дії перевіряється завжди, з допуском 5 хвилин на розбіжність годинників.

Типово схема перейменовує короткі назви клеймів на довгі (`role` → `http://schemas.microsoft.com/ws/2008/06/identity/claims/role`). У цій роботі перейменування вимкнено (`MapInboundClaims = false`), щоб у коді й на jwt.io клейми називалися однаково. Тоді схемі треба сказати, у якому клеймі роль: `RoleClaimType = "role"`.

У конвеєрі `UseAuthentication()` (хто це?) стоїть перед `UseAuthorization()` (чи можна?), і обидва — перед `MapControllers()`.

У контролері дані користувача доступні через властивість `User` (тип `ClaimsPrincipal`): `User.FindFirstValue("sub")` — значення клейму, `User.IsInRole("Admin")` — перевірка ролі.

#### Bearer у Scalar

Щоб Scalar показав поле для токена, опис OpenAPI має містити **схему безпеки** (security scheme) типу `http` / `bearer`. Генератор OpenAPI у .NET 10 сам її не додає, тому її дописує **трансформер документа** — клас, що змінює вже згенерований опис (приклад коду №4). Після цього в Scalar з'являється блок **Authentication**, куди вставляється токен без слова `Bearer`.

[learn.microsoft.com/aspnet/core/fundamentals/openapi/customize-openapi](https://learn.microsoft.com/aspnet/core/fundamentals/openapi/customize-openapi)

### Етап 2. Ролі й політики

#### `[Authorize]` і `[AllowAnonymous]`

| Атрибут | Значення |
|---|---|
| `[Authorize]` | потрібен дійсний токен, роль будь-яка |
| `[Authorize(Policy = "StaffOnly")]` | потрібен токен і виконання політики |
| `[AllowAnonymous]` | доступ без токена, навіть якщо клас позначено `[Authorize]` |

Атрибут на класі діє на всі методи контролера, атрибут на методі додає ще одну вимогу. Тому типовий контролер каталогу позначається `[Authorize(Policy = "AdminOnly")]` на класі і `[AllowAnonymous]` на методах читання.

Ендпоінт без жодного атрибута доступний усім. Пропущений атрибут не дає помилки компіляції, тому кожен ендпоінт треба перевірити без токена.

[learn.microsoft.com/aspnet/core/security/authorization/simple](https://learn.microsoft.com/aspnet/core/security/authorization/simple)

#### Ролі й політики

Роль — значення клейму `role` у токені. Перевірку ролі можна записати прямо в атрибуті: `[Authorize(Roles = "Admin,Staff")]`. Але назви ролей тоді повторюються в десятках атрибутів, і щоб змінити правило, треба знайти їх усі.

**Політика** — правило доступу з назвою, яке описують один раз у `Program.cs`, а в атрибуті вказують лише назву:

```csharp
builder.Services.AddAuthorizationBuilder()
    .AddPolicy(Policies.AdminOnly, policy => policy.RequireRole(RoleNames.Admin))
    .AddPolicy(Policies.StaffOnly, policy => policy.RequireRole(RoleNames.Admin, RoleNames.Staff));
```

`RequireRole` з кількома ролями означає «будь-яка з них». Крім ролей, політика може вимагати певний клейм (`RequireClaim`) або виконувати власну перевірку (`RequireAssertion`, власна вимога з обробником).

[learn.microsoft.com/aspnet/core/security/authorization/roles](https://learn.microsoft.com/aspnet/core/security/authorization/roles) · [learn.microsoft.com/aspnet/core/security/authorization/policies](https://learn.microsoft.com/aspnet/core/security/authorization/policies)

#### `401` і `403` у форматі ProblemDetails

Коли токена немає або доступ заборонено, middleware повертає `401` чи `403` з порожнім тілом: контролер навіть не викликається, і `AppExceptionHandler` про запит не знає. Middleware **`UseStatusCodePages`** доповнює такі відповіді: якщо код помилковий (400–599), а тіло порожнє, він записує ProblemDetails через ту саму службу, що й обробник винятків.

```json
{
  "type": "https://tools.ietf.org/html/rfc9110#section-15.5.4",
  "title": "Forbidden",
  "status": 403
}
```

Відмову, яку визначає сам контролер (чужа видача), оформлюють винятком `ForbiddenException`, як і решту помилок з ПР №6.

[learn.microsoft.com/aspnet/core/fundamentals/error-handling-api](https://learn.microsoft.com/aspnet/core/fundamentals/error-handling-api)

### Етап 3. Власні записи

#### Перевірка власника

Політика перевіряє лише токен: «чи є в користувача роль `Customer`». Чи належить видача 5 саме цьому читачу, можна дізнатися лише з бази, тому ця перевірка виконується в контролері після завантаження запису. Таку авторизацію називають **авторизацією на основі ресурсу** (resource-based authorization).

Помилка, коли сервер перевіряє лише токен, але не власника запису, — одна з найпоширеніших вразливостей API (IDOR, insecure direct object reference): читач змінює `5` на `6` в адресі і бачить чужу видачу. Тому власника перевіряють у **кожному** методі, що отримує id операції: деталі, позиції, дії зі статусом.

У цій роботі порядок перевірок такий: видачі немає — `404`, видача чужа — `403`. Деякі API повертають на чужий запис `404`, щоб не розкривати, що він існує. Обидва підходи коректні, у курсі використовується `403`.

Дані, від яких залежить доступ, беруться з токена, а не з тіла запиту. Якщо читач передає `readerId` у тілі `POST /api/loans`, він може оформити видачу на будь-кого. Тому для `Customer` профіль визначається за id користувача з токена, а поле з тіла ігнорується.

[learn.microsoft.com/aspnet/core/security/authorization/resourcebased](https://learn.microsoft.com/aspnet/core/security/authorization/resourcebased)

#### Абсолютні маршрути в контролері

Маршрут методу, що починається з `/`, не додається до префікса контролера. Так в одному контролері можна оголосити `/api/me/loans` і `/api/readers/{readerId}/loans` поруч з `/api/loans` і використати спільний код вибірки видач.

```csharp
[Route("api/loans")]
public class LoansController : ControllerBase
{
    [HttpGet]                     // GET /api/loans
    [HttpGet("/api/me/loans")]    // у окремому методі: GET /api/me/loans
}
```

[learn.microsoft.com/aspnet/core/mvc/controllers/routing](https://learn.microsoft.com/aspnet/core/mvc/controllers/routing)

### Типові помилки

- **Завжди `401` з правильним токеном** — немає `UseAuthentication()` або він стоїть після `UseAuthorization()`. Причину `401` показує заголовок відповіді `WWW-Authenticate` (`error="invalid_token", error_description="The token expired..."`).
- **Застосунок не запускається: «Jwt:Key не задано»** — User Secrets не налаштовано для API-проєкту, назва ключа не `Jwt:Key` або ключ коротший за 32 байти (без перевірки в `Program.cs` це дало б помилку `IDX10720` лише під час першого входу).
- **`Bearer Bearer ...`** — у Scalar токен вставлено разом зі словом `Bearer`. Scalar додає його сам.
- **Роль у токені є, а `[Authorize(Policy = ...)]` дає `403`** — не задано `RoleClaimType = "role"`, або клейм у токені названо інакше, ніж у `TokenValidationParameters`.
- **`FindFirstValue("sub")` повертає `null`** — не вимкнено `MapInboundClaims`, і клейм перейменовано на `ClaimTypes.NameIdentifier`.
- **Ключ підпису в `appsettings.json`** — ключ потрапляє в Git, і будь-хто з доступом до репозиторію може видати собі токен адміністратора.
- **Профіль з тіла запиту для `Customer`** — читач оформлює операції на чужий профіль.
- **Власника перевірено лише в списку** — деталі, позиції й дії зі статусом чужої операції доступні за прямою адресою.
- **Змінена роль «не діє»** — старий токен містить стару роль до кінця терміну дії. Треба увійти заново.
- **Різні повідомлення для «немає email» і «неправильний пароль»** — за відповіддю можна перевірити, чи зареєстрований email.

## Приклади коду (для орієнтиру — не є готовим розв'язком варіанта)

Фрагменти продовжують бібліотеку з ПР №6. Таблиці `Roles` і `Users` у бібліотеки такі самі, як у kit варіантів, а профіль читача пов'язаний з обліковим записом через `UserId`.

```csharp
// Сутності бібліотеки — для довідки (такі самі є в kit кожного варіанта)
public static class RoleNames
{
    public const string Admin = "Admin";
    public const string Staff = "Staff";
    public const string Customer = "Customer";
}

public class Role
{
    public int Id { get; set; }
    public string Name { get; set; } = string.Empty;
    public List<User> Users { get; set; } = [];
}

public class User
{
    public int Id { get; set; }
    public string Email { get; set; } = string.Empty;
    public string PasswordHash { get; set; } = string.Empty;   // хеш від PasswordHasher
    public int RoleId { get; set; }
    public Role Role { get; set; } = null!;
    public bool IsActive { get; set; } = true;
    public DateTime CreatedAt { get; set; }
}

public class Reader
{
    public int Id { get; set; }
    public int? UserId { get; set; }   // null — читач без облікового запису
    public User? User { get; set; }
    public string FullName { get; set; } = string.Empty;
    public List<Loan> Loans { get; set; } = [];
}
```

Нові й змінені файли API-проєкту:

```
Library.Api/
├── Auth/                                  ← етап 1, нова папка
│   ├── AppClaims.cs
│   ├── BearerSecuritySchemeTransformer.cs
│   ├── ClaimsPrincipalExtensions.cs
│   ├── JwtOptions.cs
│   ├── Policies.cs                        ← етап 2
│   └── TokenService.cs
├── Controllers/
│   ├── AuthController.cs                  ← етап 1, новий
│   ├── MeController.cs                    ← етап 1, новий
│   ├── AuthorsController.cs               ← етап 2: атрибути
│   ├── BooksController.cs                 ← етап 2: атрибути
│   ├── UsersController.cs                 ← етап 2, новий
│   ├── ReadersController.cs               ← етап 3, новий
│   └── LoansController.cs                 ← етап 3: власник, /api/me/loans
├── Dtos/
│   ├── AuthDtos.cs                        ← етап 1, новий
│   ├── UserDtos.cs                        ← етап 2, новий
│   ├── ReaderDtos.cs                      ← етап 3, новий
│   └── LoanDtos.cs                        ← етап 3: ReaderId необов'язковий
├── Errors/
│   ├── AppExceptions.cs                   ← етап 2: ForbiddenException
│   └── AppExceptionHandler.cs             ← етап 2: 403
├── appsettings.json                       ← етап 1: секція Jwt
└── Program.cs                             ← етапи 1 і 2
```

### Етап 1

#### 1. Параметри JWT

`appsettings.json` — усе, крім ключа:

```json
{
  "ConnectionStrings": {
    "Default": "Data Source=app.db"
  },
  "Jwt": {
    "Issuer": "Library.Api",
    "Audience": "Library.Client",
    "ExpiresMinutes": 60,
    "Key": ""
  }
}
```

User Secrets (`secrets.json`) — лише ключ, власний випадковий рядок з 32+ символів:

```json
{
  "Jwt": {
    "Key": "замініть-на-власний-випадковий-рядок-32+"
  }
}
```

```csharp
namespace Library.Api.Auth;

public class JwtOptions
{
    public const string SectionName = "Jwt";

    public string Issuer { get; set; } = string.Empty;
    public string Audience { get; set; } = string.Empty;
    public string Key { get; set; } = string.Empty;
    public int ExpiresMinutes { get; set; } = 60;
}
```

Назви клеймів і доступ до них з контролера зібрано в одному місці:

```csharp
using Microsoft.IdentityModel.JsonWebTokens;

namespace Library.Api.Auth;

public static class AppClaims
{
    public const string UserId = JwtRegisteredClaimNames.Sub;   // "sub"
    public const string Email = JwtRegisteredClaimNames.Email;  // "email"
    public const string Role = "role";
}
```

```csharp
using System.Security.Claims;
using Library.DAL.Entities;

namespace Library.Api.Auth;

public static class ClaimsPrincipalExtensions
{
    // Викликається лише в методах з [Authorize]: там клейм sub гарантовано є
    public static int GetUserId(this ClaimsPrincipal user) =>
        int.Parse(user.FindFirstValue(AppClaims.UserId)!);

    public static bool IsStaff(this ClaimsPrincipal user) =>
        user.IsInRole(RoleNames.Staff) || user.IsInRole(RoleNames.Admin);
}
```

#### 2. Видача токена

`JsonWebTokenHandler` і `SecurityTokenDescriptor` підтягуються разом з пакетом `Microsoft.AspNetCore.Authentication.JwtBearer`.

```csharp
using System.Security.Claims;
using System.Text;
using Library.Api.Dtos;
using Library.DAL.Entities;
using Microsoft.Extensions.Options;
using Microsoft.IdentityModel.JsonWebTokens;
using Microsoft.IdentityModel.Tokens;

namespace Library.Api.Auth;

public class TokenService
{
    private readonly JwtOptions _options;
    private readonly JsonWebTokenHandler _handler = new();

    public TokenService(IOptions<JwtOptions> options)
    {
        _options = options.Value;
    }

    // user.Role має бути завантажено (Include)
    public TokenDto CreateToken(User user)
    {
        var expiresAt = DateTime.UtcNow.AddMinutes(_options.ExpiresMinutes);
        var key = new SymmetricSecurityKey(Encoding.UTF8.GetBytes(_options.Key));

        var descriptor = new SecurityTokenDescriptor
        {
            Issuer = _options.Issuer,
            Audience = _options.Audience,
            Expires = expiresAt,
            Subject = new ClaimsIdentity(
            [
                new Claim(AppClaims.UserId, user.Id.ToString()),
                new Claim(AppClaims.Email, user.Email),
                new Claim(AppClaims.Role, user.Role.Name),
            ]),
            SigningCredentials = new SigningCredentials(key, SecurityAlgorithms.HmacSha256),
        };

        return new TokenDto(_handler.CreateToken(descriptor), expiresAt);
    }
}
```

#### 3. Реєстрація, вхід і `/api/me`

```csharp
using System.ComponentModel.DataAnnotations;

namespace Library.Api.Dtos;

public record RegisterDto(
    [EmailAddress, StringLength(100)] string Email,
    [StringLength(100, MinimumLength = 8, ErrorMessage = "Пароль має містити щонайменше 8 символів")] string Password,
    [StringLength(100, MinimumLength = 2)] string FullName);

public record LoginDto(
    [EmailAddress] string Email,
    string Password);

public record TokenDto(string AccessToken, DateTime ExpiresAt);

// ReaderId і FullName — null для бібліотекаря й адміністратора: профілю читача в них немає
public record MeDto(int UserId, string Email, string Role, int? ReaderId, string? FullName);
```

Профіль читача додається разом з користувачем через навігаційну властивість `reader.User`, тому обидва записи зберігаються одним `SaveChangesAsync`: або обидва, або жоден.

```csharp
using Library.Api.Auth;
using Library.Api.Dtos;
using Library.Api.Errors;
using Library.DAL.Data;
using Library.DAL.Entities;
using Microsoft.AspNetCore.Identity;
using Microsoft.AspNetCore.Mvc;
using Microsoft.EntityFrameworkCore;

namespace Library.Api.Controllers;

[ApiController]
[Route("api/auth")]
public class AuthController : ControllerBase
{
    private readonly AppDbContext _db;
    private readonly IPasswordHasher<User> _hasher;
    private readonly TokenService _tokens;

    public AuthController(AppDbContext db, IPasswordHasher<User> hasher, TokenService tokens)
    {
        _db = db;
        _hasher = hasher;
        _tokens = tokens;
    }

    // POST /api/auth/register
    [HttpPost("register")]
    [ProducesResponseType(StatusCodes.Status201Created)]
    [ProducesResponseType(StatusCodes.Status400BadRequest)]
    [ProducesResponseType(StatusCodes.Status409Conflict)]
    public async Task<ActionResult<MeDto>> Register(RegisterDto dto, CancellationToken ct)
    {
        var email = dto.Email.Trim().ToLowerInvariant();
        if (await _db.Users.AnyAsync(u => u.Email == email, ct))
        {
            throw new ConflictException($"Користувач з email {email} уже існує");
        }

        // Роль не приймається з запиту: інакше будь-хто зареєструється адміністратором
        var role = await _db.Roles.FirstAsync(r => r.Name == RoleNames.Customer, ct);
        var user = new User { Email = email, RoleId = role.Id, CreatedAt = DateTime.UtcNow };
        user.PasswordHash = _hasher.HashPassword(user, dto.Password);

        var reader = new Reader { FullName = dto.FullName.Trim(), User = user };
        _db.Readers.Add(reader);   // user додається разом з профілем
        await _db.SaveChangesAsync(ct);

        return Created("/api/me", new MeDto(user.Id, user.Email, role.Name, reader.Id, reader.FullName));
    }

    // POST /api/auth/login
    [HttpPost("login")]
    [ProducesResponseType(StatusCodes.Status200OK)]
    [ProducesResponseType(StatusCodes.Status400BadRequest)]
    [ProducesResponseType(StatusCodes.Status401Unauthorized)]
    public async Task<ActionResult<TokenDto>> Login(LoginDto dto, CancellationToken ct)
    {
        var email = dto.Email.Trim().ToLowerInvariant();
        var user = await _db.Users
            .Include(u => u.Role)
            .FirstOrDefaultAsync(u => u.Email == email, ct);

        // Одне повідомлення на всі причини: не підказуємо, який email зареєстровано
        if (user is null
            || !user.IsActive
            || _hasher.VerifyHashedPassword(user, user.PasswordHash, dto.Password) == PasswordVerificationResult.Failed)
        {
            return Problem(
                statusCode: StatusCodes.Status401Unauthorized,
                title: "Не вдалося увійти",
                detail: "Неправильний email або пароль");
        }

        return _tokens.CreateToken(user);
    }
}
```

Невдалий вхід — звичайна відповідь цього ендпоінта, а не помилка в даних, тому тут `Problem(...)` замість винятку.

```csharp
// MeController.cs
[ApiController]
[Route("api/me")]
[Authorize]
public class MeController : ControllerBase
{
    private readonly AppDbContext _db;

    public MeController(AppDbContext db)
    {
        _db = db;
    }

    // GET /api/me
    [HttpGet]
    [ProducesResponseType(StatusCodes.Status200OK)]
    [ProducesResponseType(StatusCodes.Status401Unauthorized)]
    public async Task<ActionResult<MeDto>> Get(CancellationToken ct)
    {
        var userId = User.GetUserId();

        // Користувача могли видалити, поки токен ще діє
        var user = await _db.Users.Include(u => u.Role).FirstOrDefaultAsync(u => u.Id == userId, ct)
            ?? throw new NotFoundException("Користувач", userId);
        var reader = await _db.Readers.FirstOrDefaultAsync(r => r.UserId == userId, ct);

        return new MeDto(user.Id, user.Email, user.Role.Name, reader?.Id, reader?.FullName);
    }
}
```

#### 4. Bearer у Scalar

Трансформер з документації MS Learn: додає схему безпеки `Bearer` і вимогу токена для всіх операцій.

```csharp
using Microsoft.AspNetCore.Authentication;
using Microsoft.AspNetCore.OpenApi;
using Microsoft.OpenApi;

namespace Library.Api.Auth;

public class BearerSecuritySchemeTransformer : IOpenApiDocumentTransformer
{
    private readonly IAuthenticationSchemeProvider _schemes;

    public BearerSecuritySchemeTransformer(IAuthenticationSchemeProvider schemes)
    {
        _schemes = schemes;
    }

    public async Task TransformAsync(OpenApiDocument document, OpenApiDocumentTransformerContext context, CancellationToken ct)
    {
        var all = await _schemes.GetAllSchemesAsync();
        if (!all.Any(s => s.Name == "Bearer"))
        {
            return;
        }

        document.Components ??= new OpenApiComponents();
        document.Components.SecuritySchemes = new Dictionary<string, IOpenApiSecurityScheme>
        {
            ["Bearer"] = new OpenApiSecurityScheme
            {
                Type = SecuritySchemeType.Http,
                Scheme = "bearer",
                In = ParameterLocation.Header,
                BearerFormat = "JWT",
            },
        };

        foreach (var operation in document.Paths.Values.SelectMany(path => path.Operations))
        {
            operation.Value.Security ??= [];
            operation.Value.Security.Add(new OpenApiSecurityRequirement
            {
                [new OpenApiSecuritySchemeReference("Bearer", document)] = [],
            });
        }
    }
}
```

### Етап 2

#### 5. Повний скелет — `Program.cs`

Разом з прикладами №1–4 утворює робочий проєкт. Нові рядки ПР №7 позначено коментарями.

```csharp
using System.Text;
using System.Text.Json.Serialization;
using Library.Api.Auth;                                   // новий
using Library.Api.Errors;
using Library.DAL.Data;
using Library.DAL.Entities;                               // новий
using Microsoft.AspNetCore.Authentication.JwtBearer;      // новий
using Microsoft.AspNetCore.Identity;                      // новий
using Microsoft.EntityFrameworkCore;
using Microsoft.IdentityModel.Tokens;                     // новий
using Scalar.AspNetCore;

namespace Library.Api;

public class Program
{
    public static void Main(string[] args)
    {
        var builder = WebApplication.CreateBuilder(args);

        // ---- Параметри JWT (новий) ----
        var jwtSection = builder.Configuration.GetSection(JwtOptions.SectionName);
        var jwt = jwtSection.Get<JwtOptions>() ?? new JwtOptions();
        if (Encoding.UTF8.GetByteCount(jwt.Key) < 32)
        {
            throw new InvalidOperationException("Jwt:Key не задано або він коротший за 32 байти. Перевірте User Secrets.");
        }

        builder.Services.Configure<JwtOptions>(jwtSection);
        builder.Services.AddSingleton<TokenService>();
        builder.Services.AddSingleton<IPasswordHasher<User>, PasswordHasher<User>>();

        // ---- Автентифікація й авторизація (новий) ----
        builder.Services.AddAuthentication(JwtBearerDefaults.AuthenticationScheme)
            .AddJwtBearer(options =>
            {
                options.MapInboundClaims = false;   // клейми лишаються з короткими назвами: sub, email, role
                options.TokenValidationParameters = new TokenValidationParameters
                {
                    ValidIssuer = jwt.Issuer,
                    ValidAudience = jwt.Audience,
                    IssuerSigningKey = new SymmetricSecurityKey(Encoding.UTF8.GetBytes(jwt.Key)),
                    NameClaimType = AppClaims.Email,
                    RoleClaimType = AppClaims.Role,
                };
            });

        builder.Services.AddAuthorizationBuilder()
            .AddPolicy(Policies.AdminOnly, policy => policy.RequireRole(RoleNames.Admin))
            .AddPolicy(Policies.StaffOnly, policy => policy.RequireRole(RoleNames.Admin, RoleNames.Staff));

        // ---- Як у ПР №5–6 ----
        builder.Services.AddControllers()
            .AddJsonOptions(options =>
                options.JsonSerializerOptions.Converters.Add(new JsonStringEnumConverter()));
        builder.Services.AddOpenApi(options =>
            options.AddDocumentTransformer<BearerSecuritySchemeTransformer>());   // змінений
        builder.Services.AddProblemDetails();
        builder.Services.AddExceptionHandler<AppExceptionHandler>();
        builder.Services.AddDbContext<AppDbContext>(options =>
            options.UseSqlite(builder.Configuration.GetConnectionString("Default")));

        var app = builder.Build();

        app.UseExceptionHandler();
        app.UseStatusCodePages();   // новий: ProblemDetails для 401 і 403 з порожнім тілом

        if (app.Environment.IsDevelopment())
        {
            app.MapOpenApi();
            app.MapScalarApiReference(options =>
                options.AddPreferredSecuritySchemes(["Bearer"]));   // змінений
        }

        app.UseHttpsRedirection();
        app.UseAuthentication();   // новий: хто це?
        app.UseAuthorization();    // новий: чи можна?
        app.MapControllers();

        app.Run();
    }
}
```

```csharp
namespace Library.Api.Auth;

public static class Policies
{
    public const string AdminOnly = "AdminOnly";
    public const string StaffOnly = "StaffOnly";
}
```

#### 6. Атрибути на контролері каталогу і `ForbiddenException`

```csharp
[ApiController]
[Route("api/books")]
[Authorize(Policy = Policies.AdminOnly)]   // ПР №7: змінювати каталог може лише Admin
public class BooksController : ControllerBase
{
    // GET /api/books
    [HttpGet]
    [AllowAnonymous]                        // читати каталог можуть усі
    public async Task<ActionResult<PagedResult<BookListItemDto>>> GetAll([FromQuery] BookQuery query, CancellationToken ct)
    {
        // без змін
    }

    // POST /api/books
    [HttpPost]
    [ProducesResponseType(StatusCodes.Status201Created)]
    [ProducesResponseType(StatusCodes.Status400BadRequest)]
    [ProducesResponseType(StatusCodes.Status401Unauthorized)]   // новий
    [ProducesResponseType(StatusCodes.Status403Forbidden)]      // новий
    [ProducesResponseType(StatusCodes.Status404NotFound)]
    [ProducesResponseType(StatusCodes.Status409Conflict)]
    public async Task<ActionResult<BookDto>> Create(SaveBookDto dto, CancellationToken ct)
    {
        // без змін
    }

    // ...
}
```

```csharp
// AppExceptions.cs — новий виняток
public class ForbiddenException : Exception
{
    public ForbiddenException(string message)
        : base(message)
    {
    }
}

// AppExceptionHandler.cs — новий рядок у switch
ForbiddenException => (StatusCodes.Status403Forbidden, "Доступ заборонено"),
```

#### 7. Адміністрування користувачів

```csharp
public record UserListItemDto(int Id, string Email, string Role, bool IsActive, DateTime CreatedAt);

public record ChangeRoleDto(
    [RegularExpression("^(Admin|Staff|Customer)$", ErrorMessage = "Роль: Admin, Staff або Customer")] string Role);
```

```csharp
[ApiController]
[Route("api/users")]
[Authorize(Policy = Policies.AdminOnly)]
public class UsersController : ControllerBase
{
    private readonly AppDbContext _db;

    public UsersController(AppDbContext db)
    {
        _db = db;
    }

    // GET /api/users?page=1
    [HttpGet]
    [ProducesResponseType(StatusCodes.Status200OK)]
    [ProducesResponseType(StatusCodes.Status401Unauthorized)]
    [ProducesResponseType(StatusCodes.Status403Forbidden)]
    public async Task<ActionResult<PagedResult<UserListItemDto>>> GetAll([FromQuery] PageQuery query, CancellationToken ct)
    {
        return await _db.Users
            .OrderBy(u => u.Id)
            .Select(u => new UserListItemDto(u.Id, u.Email, u.Role.Name, u.IsActive, u.CreatedAt))
            .ToPagedResultAsync(query, ct);
    }

    // PUT /api/users/5/role
    [HttpPut("{id:int}/role")]
    [ProducesResponseType(StatusCodes.Status204NoContent)]
    [ProducesResponseType(StatusCodes.Status400BadRequest)]
    [ProducesResponseType(StatusCodes.Status401Unauthorized)]
    [ProducesResponseType(StatusCodes.Status403Forbidden)]
    [ProducesResponseType(StatusCodes.Status404NotFound)]
    [ProducesResponseType(StatusCodes.Status409Conflict)]
    public async Task<IActionResult> ChangeRole(int id, ChangeRoleDto dto, CancellationToken ct)
    {
        var user = await _db.Users.FindAsync([id], ct)
            ?? throw new NotFoundException("Користувач", id);

        // Інакше в системі може не лишитися жодного адміністратора
        if (id == User.GetUserId() && dto.Role != RoleNames.Admin)
        {
            throw new ConflictException("Не можна зняти роль Admin із себе");
        }

        var role = await _db.Roles.FirstAsync(r => r.Name == dto.Role, ct);
        user.RoleId = role.Id;
        await _db.SaveChangesAsync(ct);
        return NoContent();   // нова роль діятиме з наступним входом користувача
    }
}
```

### Етап 3

#### 8. Профілі читачів

```csharp
public record ReaderListItemDto(int Id, string FullName, string? Email, int LoansCount);
```

```csharp
[ApiController]
[Route("api/readers")]
[Authorize(Policy = Policies.StaffOnly)]
public class ReadersController : ControllerBase
{
    private readonly AppDbContext _db;

    public ReadersController(AppDbContext db)
    {
        _db = db;
    }

    // GET /api/readers?page=1
    [HttpGet]
    [ProducesResponseType(StatusCodes.Status200OK)]
    [ProducesResponseType(StatusCodes.Status401Unauthorized)]
    [ProducesResponseType(StatusCodes.Status403Forbidden)]
    public async Task<ActionResult<PagedResult<ReaderListItemDto>>> GetAll([FromQuery] PageQuery query, CancellationToken ct)
    {
        return await _db.Readers
            .OrderBy(r => r.FullName).ThenBy(r => r.Id)
            .Select(r => new ReaderListItemDto(
                r.Id, r.FullName, r.User != null ? r.User.Email : null, r.Loans.Count))
            .ToPagedResultAsync(query, ct);
    }
}
```

Видачі обраного читача (`GET /api/readers/{readerId}/loans`) оголошено в контролері видач (приклад №9), щоб не повторювати вибірку.

#### 9. Контролер видач: власник і `/api/me/loans`

`CreateLoanDto` змінюється: `ReaderId` стає необов'язковим, бо читач його не передає.

```csharp
public record CreateLoanDto(
    [Range(1, int.MaxValue)] int? ReaderId,   // ПР №7: обов'язковий лише для Staff і Admin
    DateOnly IssueDate,
    DateOnly DueDate) : IValidatableObject
{
    // Validate — без змін
}
```

Нижче — лише нові й змінені члени контролера з ПР №6. Головна зміна — у `FindLoanAsync`: він тепер перевіряє власника, тому методи позицій і дій зі статусом отримують цю перевірку без змін у власному коді.

```csharp
[ApiController]
[Route("api/loans")]
[Authorize]   // ПР №7: усі методи — лише з токеном
public class LoansController : ControllerBase
{
    // GET /api/loans — Customer отримує лише свої видачі, фільтр readerId для нього не діє
    [HttpGet]
    [ProducesResponseType(StatusCodes.Status200OK)]
    [ProducesResponseType(StatusCodes.Status400BadRequest)]
    [ProducesResponseType(StatusCodes.Status401Unauthorized)]
    public async Task<ActionResult<PagedResult<LoanListItemDto>>> GetAll([FromQuery] LoanQuery query, CancellationToken ct)
    {
        var ownReaderId = await GetOwnReaderIdAsync(ct);
        return await QueryLoansAsync(query, ownReaderId ?? query.ReaderId, ct);
    }

    // GET /api/me/loans — маршрут з "/" не додається до префікса api/loans
    [HttpGet("/api/me/loans")]
    [ProducesResponseType(StatusCodes.Status200OK)]
    [ProducesResponseType(StatusCodes.Status401Unauthorized)]
    public async Task<ActionResult<PagedResult<LoanListItemDto>>> GetMine([FromQuery] LoanQuery query, CancellationToken ct)
    {
        var readerId = await FindCurrentReaderIdAsync(ct);
        if (readerId is null)   // у бібліотекаря й адміністратора профілю читача немає
        {
            return new PagedResult<LoanListItemDto>([], query.Page, query.PageSize, 0);
        }

        return await QueryLoansAsync(query, readerId, ct);
    }

    // GET /api/readers/2/loans
    [HttpGet("/api/readers/{readerId:int}/loans")]
    [Authorize(Policy = Policies.StaffOnly)]
    [ProducesResponseType(StatusCodes.Status200OK)]
    [ProducesResponseType(StatusCodes.Status401Unauthorized)]
    [ProducesResponseType(StatusCodes.Status403Forbidden)]
    [ProducesResponseType(StatusCodes.Status404NotFound)]
    public async Task<ActionResult<PagedResult<LoanListItemDto>>> GetByReader(
        int readerId, [FromQuery] LoanQuery query, CancellationToken ct)
    {
        if (!await _db.Readers.AnyAsync(r => r.Id == readerId, ct))
        {
            throw new NotFoundException("Читач", readerId);
        }

        return await QueryLoansAsync(query, readerId, ct);
    }

    // GET /api/loans/5
    [HttpGet("{id:int}")]
    [ProducesResponseType(StatusCodes.Status200OK)]
    [ProducesResponseType(StatusCodes.Status401Unauthorized)]
    [ProducesResponseType(StatusCodes.Status403Forbidden)]
    [ProducesResponseType(StatusCodes.Status404NotFound)]
    public async Task<ActionResult<LoanDetailsDto>> GetById(int id, CancellationToken ct)
    {
        var loan = await LoadDetailsAsync(id, ct) ?? throw new NotFoundException("Видача", id);
        await EnsureOwnerAsync(loan.ReaderId, ct);
        return loan;
    }

    // POST /api/loans — читач оформлює видачу на себе, бібліотекар — на вказаного читача
    [HttpPost]
    [ProducesResponseType(StatusCodes.Status201Created)]
    [ProducesResponseType(StatusCodes.Status400BadRequest)]
    [ProducesResponseType(StatusCodes.Status401Unauthorized)]
    [ProducesResponseType(StatusCodes.Status404NotFound)]
    public async Task<ActionResult<LoanDetailsDto>> Create(CreateLoanDto dto, CancellationToken ct)
    {
        // Для Customer — профіль з токена, поле з тіла ігнорується
        var readerId = await GetOwnReaderIdAsync(ct) ?? dto.ReaderId;
        if (readerId is null)
        {
            ModelState.AddModelError(nameof(dto.ReaderId), "Вкажіть читача");
            return ValidationProblem();
        }

        if (!await _db.Readers.AnyAsync(r => r.Id == readerId, ct))
        {
            throw new NotFoundException("Читач", readerId);
        }

        var loan = new Loan
        {
            ReaderId = readerId.Value,
            IssueDate = dto.IssueDate,
            DueDate = dto.DueDate,
            CreatedAt = DateTime.UtcNow,
            Status = LoanStatus.New,
        };
        _db.Loans.Add(loan);
        await _db.SaveChangesAsync(ct);

        return CreatedAtAction(nameof(GetById), new { id = loan.Id }, await LoadDetailsAsync(loan.Id, ct));
    }

    // AddItem, UpdateItem, RemoveItem — без змін, лише [ProducesResponseType] для 401 і 403.
    // Власника перевіряє FindLoanAsync.

    // POST /api/loans/5/issue — лише бібліотекар
    [HttpPost("{id:int}/issue")]
    [Authorize(Policy = Policies.StaffOnly)]
    public Task<IActionResult> Issue(int id, CancellationToken ct) =>
        ChangeStatusAsync(id, [LoanStatus.New], LoanStatus.Issued, ct);

    // POST /api/loans/5/return — лише бібліотекар
    [HttpPost("{id:int}/return")]
    [Authorize(Policy = Policies.StaffOnly)]
    public Task<IActionResult> Return(int id, CancellationToken ct) =>
        ChangeStatusAsync(id, [LoanStatus.Issued], LoanStatus.Returned, ct);

    // POST /api/loans/5/cancel — читач скасовує свою видачу, бібліотекар — будь-яку.
    // Без змін: власника перевіряє FindLoanAsync усередині ChangeStatusAsync.

    // ---- Допоміжні методи ----

    // Тіло GetAll з ПР №6: фільтр за статусом із query, за читачем — з параметра
    private async Task<PagedResult<LoanListItemDto>> QueryLoansAsync(
        LoanQuery query, int? readerId, CancellationToken ct)
    {
        IQueryable<Loan> loans = _db.Loans;

        if (query.Status is not null)
        {
            loans = loans.Where(l => l.Status == query.Status);
        }

        if (readerId is not null)
        {
            loans = loans.Where(l => l.ReaderId == readerId);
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

    // Id профілю поточного користувача або null, якщо профілю немає
    private async Task<int?> FindCurrentReaderIdAsync(CancellationToken ct)
    {
        var userId = User.GetUserId();
        return await _db.Readers
            .Where(r => r.UserId == userId)
            .Select(r => (int?)r.Id)
            .FirstOrDefaultAsync(ct);
    }

    // Обмеження «власник»: null — без обмеження (Staff, Admin), інакше id профілю читача
    private async Task<int?> GetOwnReaderIdAsync(CancellationToken ct)
    {
        if (User.IsStaff())
        {
            return null;
        }

        return await FindCurrentReaderIdAsync(ct)
            ?? throw new ForbiddenException("Обліковий запис не має профілю читача");
    }

    private async Task EnsureOwnerAsync(int readerId, CancellationToken ct)
    {
        var ownReaderId = await GetOwnReaderIdAsync(ct);
        if (ownReaderId is not null && ownReaderId != readerId)
        {
            throw new ForbiddenException("Видача належить іншому читачу");
        }
    }

    // ПР №7: після пошуку перевіряє власника
    private async Task<Loan> FindLoanAsync(int id, CancellationToken ct)
    {
        var loan = await _db.Loans.FindAsync([id], ct)
            ?? throw new NotFoundException("Видача", id);
        await EnsureOwnerAsync(loan.ReaderId, ct);
        return loan;
    }

    // LoadDetailsAsync, FindItemAsync, EnsureItemsEditable, ChangeStatusAsync — без змін
}
```

Для читача профіль шукається в базі в кожному запиті. У ПР №8 це перейде в службу `ICurrentUser`, а перевірки — в обробники.

## Порядок виконання

**Етап 1. Вхід і токен**

1. Встановити в API-проєкт NuGet-пакет `Microsoft.AspNetCore.Authentication.JwtBearer`, вибравши у списку версій останню `10.0.x`, а не `11.x`. Додати секцію `Jwt` в `appsettings.json`, ключ — у User Secrets (приклад №1).
2. Створити папку `Auth` з `JwtOptions`, `AppClaims`, `ClaimsPrincipalExtensions` і `TokenService` (приклади №1 і №2).
3. Доповнити `Program.cs`: параметри JWT, `PasswordHasher`, `AddAuthentication`/`AddJwtBearer`, `UseAuthentication`/`UseAuthorization` (приклад №5, без політик). Запустити проєкт: якщо ключ не налаштовано, застосунок зупиниться з повідомленням.
4. Створити `AuthController` і `MeController` (приклад №3). Увійти в Scalar як `customer@example.com`, скопіювати токен і розібрати його payload на jwt.io.
5. Підключити трансформер і `AddPreferredSecuritySchemes` (приклади №4 і №5). Перевірити `GET /api/me` з токеном (`200`) і без нього (`401`). Зареєструвати нового користувача і перевірити в DB Browser for SQLite, що з'явилися запис у `Users` з хешем замість пароля і профіль з його `UserId`.

**Етап 2. Ролі й політики**

6. Описати політики і підключити `UseStatusCodePages` (приклад №5). Додати `ForbiddenException` у винятки й обробник (приклад №6).
7. Розставити атрибути на контролерах групи, елемента й операції за матрицею доступу свого варіанта (приклад №6). Додати `[ProducesResponseType]` для `401` і `403`.
8. Створити `UsersController` (приклад №7). Перевірити, що `Staff` отримує `403`, а адміністратор не може зняти роль `Admin` із себе.

**Етап 3. Власні записи**

9. Змінити контролер операції: `[Authorize]`, допоміжні методи власника, `GetAll`, `GetById`, `Create`, `FindLoanAsync` (приклад №9). Зробити `XxxId` профілю в `CreateXxxDto` необов'язковим.
10. Додати контролер профілів і ендпоінти `/api/me/...` та `/api/<профілі>/{id}/...` (приклади №8 і №9).
11. Пройти в Scalar сценарії зі звіту для всіх користувачів з kit, зокрема граничний випадок свого варіанта.

**Наприкінці**

12. Перевірити кожен ендпоінт без токена: захищені мають повертати `401`, каталог — `200`. Переконатися, що ключ підпису не потрапив у Git (`appsettings.json` містить `"Key": ""`), і закомітити проєкт.

## Варіанти завдань

Варіант той самий, що й у ПР №5–6. Таблиці `Roles` і `Users` та зв'язок профілю з користувачем (`UserId`) уже є в kit, проєкт DAL змінювати не потрібно.

### Користувачі в базі

Однакові в усіх варіантах:

| Email | Пароль | Роль | Профіль |
|---|---|---|---|
| `admin@example.com` | `Admin123!` | `Admin` | — |
| `staff@example.com` | `Staff123!` | `Staff` | — |
| `customer@example.com` | `Customer123!` | `Customer` | профіль з `Id = 1` |
| `customer2@example.com` | `Customer123!` | `Customer` | профіль з `Id = 2` |

Другий клієнт потрібен, щоб перевірити, що `Customer` не бачить чужих записів.

### Спільні правила для всіх варіантів

Матриця доступу:

| Можливість | Без токена | Customer | Staff | Admin |
|---|---|---|---|---|
| Читати каталог (`GET` груп і елементів) | ✔ | ✔ | ✔ | ✔ |
| Змінювати каталог (`POST`, `PUT`, `DELETE`) | `401` | `403` | `403` | ✔ |
| Створити операцію | `401` | ✔ для себе | ✔ для будь-кого | ✔ для будь-кого |
| Читати операції, змінювати позиції | `401` | лише свої (чужа — `403`) | усі | усі |
| Скасувати операцію | `401` | свою | усі | усі |
| Інші дії зі статусом | `401` | `403` | ✔ | ✔ |
| Профілі (`GET /api/<профілі>…`) | `401` | `403` | ✔ | ✔ |
| `GET /api/me`, `GET /api/me/<операції>` | `401` | ✔ | ✔ | ✔ |
| Користувачі (`/api/users…`) | `401` | `403` | `403` | ✔ |

Спільні ендпоінти:

| Ендпоінт | Тіло | Відповідь |
|---|---|---|
| `POST /api/auth/register` | `email`, `password` (≥ 8 символів), `fullName`, `phone` + поле профілю варіанта | `201`, дані користувача й профілю; email зайнятий — `409` |
| `POST /api/auth/login` | `email`, `password` | `200` + токен або `401` |
| `GET /api/me` | | id, email, роль, id і ім'я профілю (для `Staff` і `Admin` — `null`) |
| `GET /api/users` | `page`, `pageSize` | `UserListItemDto`: email, роль, активність, дата створення |
| `PUT /api/users/{id}/role` | `role` | `204`; зняти `Admin` із себе — `409` |

Інші правила:

- Email зберігається в нижньому регістрі; вхід з `Customer@Example.com` працює.
- `phone` за шаблоном `^\+380\d{9}$`, `fullName` — 2–100 символів.
- Термін дії токена — 60 хвилин.
- `Customer` під час створення операції не передає id профілю: він визначається з токена. `Staff` і `Admin` без id профілю отримують `400`.

### Варіант 1. Інтернет-магазин

`Staff` — менеджер магазину. Профіль — `Customer` (клієнт).

**Реєстрація:** додатково `deliveryAddress` (5–200 символів) — стає `Customer.DeliveryAddress`.

| Ендпоінт | Доступ |
|---|---|
| `GET /api/customers` (пагінація) | Staff+ |
| `GET /api/customers/{id}/orders` | Staff+, `404`, якщо клієнта немає |
| `GET /api/me/orders` | будь-який з токеном |
| `GET /api/orders`, `GET /api/orders/{id}` | власник / Staff+ |
| `POST /api/orders` | Customer (для себе) / Staff+ (`customerId` у тілі) |
| `POST`, `PUT`, `DELETE /api/orders/{id}/items…` | власник / Staff+ |
| `POST /api/orders/{id}/confirm`, `/ship` | Staff+ |
| `POST /api/orders/{id}/cancel` | власник / Staff+ |

**Граничний випадок для обробки:** `customer2@example.com` відкриває замовлення клієнта з `Id = 1` і додає в нього товар — обидва запити дають `403`, замовлення не змінюється. Фільтр `customerId=1` у `GET /api/orders` від імені `customer2` повертає лише його власні замовлення.

### Варіант 2. Готель

`Staff` — адміністратор рецепції. Профіль — `Guest` (гість).

**Реєстрація:** лише спільні поля (`fullName`, `phone`).

| Ендпоінт | Доступ |
|---|---|
| `GET /api/guests` (пагінація) | Staff+ |
| `GET /api/guests/{id}/bookings` | Staff+, `404`, якщо гостя немає |
| `GET /api/me/bookings` | будь-який з токеном |
| `GET /api/bookings`, `GET /api/bookings/{id}` | власник / Staff+ |
| `POST /api/bookings` | Customer (для себе) / Staff+ (`guestId` у тілі) |
| `POST`, `PUT`, `DELETE /api/bookings/{id}/rooms…` | власник / Staff+ |
| `POST /api/bookings/{id}/check-in`, `/check-out` | Staff+ |
| `POST /api/bookings/{id}/cancel` | власник / Staff+ |

**Граничний випадок для обробки:** `customer@example.com` створює бронювання з `"guestId": 2` у тілі — бронювання створюється на його власний профіль (`Id = 1`), а не на гостя 2. Спроба заселити гостя (`check-in`) від імені `Customer` дає `403`.

### Варіант 3. Автосервіс

`Staff` — майстер. Профіль — `Client` (клієнт).

**Реєстрація:** лише спільні поля (`fullName`, `phone`).

На відміну від інших варіантів, роботи в замовлення на ремонт додає лише майстер: клієнт створює замовлення, бачить його і може скасувати.

| Ендпоінт | Доступ |
|---|---|
| `GET /api/clients` (пагінація) | Staff+ |
| `GET /api/clients/{id}/work-orders` | Staff+, `404`, якщо клієнта немає |
| `GET /api/me/work-orders` | будь-який з токеном |
| `GET /api/work-orders`, `GET /api/work-orders/{id}` | власник / Staff+ |
| `POST /api/work-orders` | Customer (для себе) / Staff+ (`clientId` у тілі) |
| `POST`, `PUT`, `DELETE /api/work-orders/{id}/services…` | **Staff+** |
| `POST /api/work-orders/{id}/start`, `/complete`, `/pay` | Staff+ |
| `POST /api/work-orders/{id}/cancel` | власник / Staff+ |

**Граничний випадок для обробки:** `customer@example.com` додає послугу у **власне** замовлення на ремонт — `403`, хоча замовлення його. Той самий запит від `staff@example.com` — `201`.

### Варіант 4. Доставка їжі

`Staff` — оператор. Профіль — `Customer` (клієнт).

**Реєстрація:** додатково `defaultAddress` (5–200 символів) — стає `Customer.DefaultAddress`.

| Ендпоінт | Доступ |
|---|---|
| `GET /api/customers` (пагінація) | Staff+ |
| `GET /api/customers/{id}/orders` | Staff+, `404`, якщо клієнта немає |
| `GET /api/me/orders` | будь-який з токеном |
| `GET /api/orders`, `GET /api/orders/{id}` | власник / Staff+ |
| `POST /api/orders` | Customer (для себе) / Staff+ (`customerId` у тілі) |
| `POST`, `PUT`, `DELETE /api/orders/{id}/items…` | власник / Staff+ |
| `POST /api/orders/{id}/start-cooking`, `/dispatch`, `/deliver` | Staff+ |
| `POST /api/orders/{id}/cancel` | власник / Staff+ |

**Граничний випадок для обробки:** новий користувач реєструється з `defaultAddress` і створює замовлення без `deliveryAddress` — замовлення отримує адресу з його профілю, визначеного за токеном. `GET /api/me` показує цей профіль.

## Вимоги до звіту

Звіт з практичної роботи оформлюється у вигляді документа (PDF/DOCX) та має містити:

- титульний аркуш;
- тему, мету та номер варіанта завдання;
- таблицю доступу: ендпоінт → хто має доступ (без токена, `Customer`, `Staff`, `Admin`);
- лістинг: `TokenService`, `AuthController`, зміни в `Program.cs`, допоміжні методи власника в контролері операції;
- розкодований payload свого токена (з jwt.io або Scalar) з поясненням кожного клейму;
- знімки екрана Scalar:
  - успішний вхід і відповідь `401` на неправильний пароль;
  - `401` без токена на захищеному ендпоінті;
  - `403` для `Customer` на зміні каталогу і на дії зі статусом;
  - `200` для того самого запиту від `Staff` або `Admin`;
  - `403` для `customer2` на операції `customer`;
  - `GET /api/me/<операції>` для `customer` і `customer2`: різні списки;
  - граничний випадок варіанта;
- посилання на репозиторій GitHub;
- висновки (2–4 речення) щодо отриманих результатів.

## Контрольні питання

1. Чим автентифікація відрізняється від авторизації? Який код статусу означає помилку кожної з них?
2. З яких частин складається JWT? Чи можна прочитати payload без ключа? Що станеться, якщо змінити payload, і чому підробити токен без ключа неможливо?
3. Чому після зміни ролі користувач отримує нові права лише після наступного входу?
4. Чому пароль зберігають як хеш, а не зашифрованим? Навіщо `PasswordHasher` додає сіль?
5. Чому `login` повертає однакове повідомлення для неіснуючого email і неправильного пароля?
6. Чому ключ підпису зберігають в User Secrets? Що може зробити той, хто його знає?
7. Що перевіряє middleware JwtBearer у вхідному токені? Чому `UseAuthentication` має стояти перед `UseAuthorization`?
8. Чим політика відрізняється від `[Authorize(Roles = "...")]`? Як `[AllowAnonymous]` поєднується з `[Authorize]` на класі?
9. Чому `401` і `403` від middleware без `UseStatusCodePages` мають порожнє тіло? Чому їх не обробляє `AppExceptionHandler`?
10. Чому правило «власник» не можна описати звичайною політикою з ролями? Де і коли воно перевіряється?
11. Що таке IDOR? Наведіть приклад зі свого варіанта і поясніть, як його уникнуто. Чому на чужу операцію повертається `403`, а не `404`, і який підхід ще використовують?
12. Чому профіль для нової операції `Customer` береться з токена, а не з тіла запиту?

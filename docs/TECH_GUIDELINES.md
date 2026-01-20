# 技術指南 (Tech Guidelines)

> 跨專案通用的開發規範，適用於所有 C# / .NET Core 專案。

## 文件資訊

| 項目 | 內容 |
|------|------|
| 版本 | v1.0 |
| 技術棧 | C# / .NET Core |
| 建立日期 | [填入] |
| 最後更新 | [填入] |

---

## 1. 程式碼風格規範

### 1.1 命名規範

| 類型 | 規範 | 範例 |
|------|------|------|
| Namespace | PascalCase | `MyApp.Services`, `MyApp.Data.Repositories` |
| Class | PascalCase | `UserService`, `OrderRepository` |
| Interface | I + PascalCase | `IUserService`, `IOrderRepository` |
| Method | PascalCase | `GetUserById()`, `CalculateTotal()` |
| Property | PascalCase | `FirstName`, `IsActive` |
| 公開欄位 | PascalCase | `MaxRetryCount` |
| 私有欄位 | _camelCase | `_userRepository`, `_logger` |
| 參數 | camelCase | `userId`, `orderItems` |
| 區域變數 | camelCase | `currentUser`, `totalAmount` |
| 常數 | PascalCase | `DefaultTimeout`, `MaxPageSize` |
| Enum | PascalCase | `OrderStatus`, `UserRole` |
| Enum 成員 | PascalCase | `Pending`, `Completed`, `Cancelled` |

### 1.2 命名原則

```csharp
// ✅ Good
public bool IsActive { get; set; }           // Boolean 用 Is/Has/Can 前綴
public bool HasPermission { get; set; }
public bool CanEdit { get; set; }

public User GetUserById(int id) { }          // 方法用動詞開頭
public Order CreateOrder(OrderDto dto) { }

public List<User> Users { get; set; }        // 集合用複數
public IEnumerable<OrderItem> OrderItems { get; set; }

private readonly IUserRepository _userRepository;  // 私有欄位用 _ 前綴

// ❌ Bad
public object Data { get; set; }             // 太模糊
public void DoStuff() { }                    // 不夠具體
public class Users { }                       // 類別不用複數
private IUserRepository userRepository;      // 私有欄位缺少 _ 前綴
```

### 1.3 檔案與專案結構

```
MySolution/
├── src/
│   ├── MyApp.Api/                    # Web API 專案
│   │   ├── Controllers/
│   │   ├── Middleware/
│   │   ├── Filters/
│   │   └── Program.cs
│   ├── MyApp.Application/            # 應用層（Use Cases）
│   │   ├── Services/
│   │   ├── DTOs/
│   │   ├── Interfaces/
│   │   └── Validators/
│   ├── MyApp.Domain/                 # 領域層（Entities）
│   │   ├── Entities/
│   │   ├── ValueObjects/
│   │   ├── Enums/
│   │   └── Exceptions/
│   └── MyApp.Infrastructure/         # 基礎設施層
│       ├── Data/
│       │   ├── DbContext.cs
│       │   ├── Repositories/
│       │   └── Configurations/
│       └── Services/
├── tests/
│   ├── MyApp.UnitTests/
│   ├── MyApp.IntegrationTests/
│   └── MyApp.E2ETests/
└── MySolution.sln
```

### 1.4 Using 順序

```csharp
// 1. System namespaces
using System;
using System.Collections.Generic;
using System.Linq;
using System.Threading.Tasks;

// 2. Microsoft namespaces
using Microsoft.AspNetCore.Mvc;
using Microsoft.EntityFrameworkCore;
using Microsoft.Extensions.Logging;

// 3. Third-party packages
using AutoMapper;
using FluentValidation;
using MediatR;

// 4. Project namespaces
using MyApp.Application.Services;
using MyApp.Domain.Entities;
using MyApp.Infrastructure.Data;
```

### 1.5 註解規範

```csharp
// ✅ Good - XML 文件註解（公開 API）
/// <summary>
/// 根據 ID 取得使用者資訊
/// </summary>
/// <param name="id">使用者 ID</param>
/// <returns>使用者實體，若不存在則回傳 null</returns>
/// <exception cref="ArgumentException">當 ID 小於等於 0 時拋出</exception>
public async Task<User?> GetUserByIdAsync(int id)

// ✅ Good - 解釋「為什麼」
// 使用 AsNoTracking 因為此查詢只用於顯示，不需要追蹤變更
var users = await _context.Users.AsNoTracking().ToListAsync();

// ✅ Good - 複雜邏輯的說明
// Fisher-Yates shuffle algorithm for randomizing order
for (int i = array.Length - 1; i > 0; i--) { }

// ❌ Bad - 解釋「是什麼」（程式碼本身已說明）
// 設定 count 為 0
var count = 0;

// ❌ Bad - 過時的註解
// TODO: 記得要修復這個 bug（2019 年寫的）
```

### 1.6 程式碼風格

```csharp
// ✅ Good - 使用 var 當型別明顯時
var user = new User();
var users = await _userRepository.GetAllAsync();

// ✅ Good - 明確指定型別當不明顯時
IEnumerable<User> filteredUsers = users.Where(u => u.IsActive);

// ✅ Good - 使用 expression body 當方法簡單時
public string FullName => $"{FirstName} {LastName}";
public override string ToString() => $"User: {Email}";

// ✅ Good - 使用 pattern matching
if (result is User user)
{
    // use user
}

if (obj is not null)
{
    // use obj
}

// ✅ Good - 使用 null-conditional 和 null-coalescing
var name = user?.Name ?? "Unknown";
var count = list?.Count ?? 0;

// ✅ Good - 集合初始化
var users = new List<User>
{
    new User { Name = "Alice" },
    new User { Name = "Bob" }
};

// ✅ Good - 使用 record 表示不可變資料
public record UserDto(int Id, string Name, string Email);
```

---

## 2. Git 工作流程

### 2.1 Branch 命名規範

```
格式: <type>/<ticket-id>-<short-description>

範例:
- feature/PROJ-123-user-authentication
- bugfix/PROJ-456-fix-login-error
- hotfix/PROJ-789-security-patch
- refactor/PROJ-101-extract-service
- docs/PROJ-202-update-readme
```

| Type | 用途 |
|------|------|
| feature | 新功能 |
| bugfix | Bug 修復 |
| hotfix | 緊急修復（直接合併到 main） |
| refactor | 重構 |
| docs | 文件更新 |
| chore | 雜務（建置、CI 設定等） |

### 2.2 Commit Message 格式

```
格式: <type>(<scope>): <subject>

<body>（可選）

<footer>（可選）
```

**範例**:
```
feat(auth): add JWT token refresh mechanism

- Implement automatic token refresh before expiration
- Add refresh token rotation for security
- Update auth middleware to handle token refresh

Closes #123
```

**Type 說明**:
| Type | 說明 |
|------|------|
| feat | 新功能 |
| fix | Bug 修復 |
| docs | 文件 |
| style | 格式調整（不影響程式碼邏輯） |
| refactor | 重構 |
| test | 測試 |
| chore | 雜務 |
| perf | 效能優化 |

### 2.3 Merge 策略

| 情境 | 策略 |
|------|------|
| Feature → Develop | Squash and merge |
| Develop → Main | Merge commit |
| Hotfix → Main | Merge commit |

---

## 3. 錯誤處理規範

### 3.1 自訂例外類別

```csharp
// Base exception
public abstract class AppException : Exception
{
    public string Code { get; }
    public int StatusCode { get; }

    protected AppException(string code, string message, int statusCode = 500)
        : base(message)
    {
        Code = code;
        StatusCode = statusCode;
    }
}

// 常見例外類型
public class ValidationException : AppException
{
    public IDictionary<string, string[]> Errors { get; }

    public ValidationException(IDictionary<string, string[]> errors)
        : base("VALIDATION_ERROR", "驗證失敗", 400)
    {
        Errors = errors;
    }
}

public class NotFoundException : AppException
{
    public NotFoundException(string resource, object id)
        : base("NOT_FOUND", $"{resource} with id '{id}' was not found", 404)
    {
    }
}

public class UnauthorizedException : AppException
{
    public UnauthorizedException(string message = "未授權的存取")
        : base("UNAUTHORIZED", message, 401)
    {
    }
}

public class ForbiddenException : AppException
{
    public ForbiddenException(string message = "禁止存取")
        : base("FORBIDDEN", message, 403)
    {
    }
}

public class ConflictException : AppException
{
    public ConflictException(string message)
        : base("CONFLICT", message, 409)
    {
    }
}
```

### 3.2 全域例外處理 Middleware

```csharp
public class ExceptionHandlingMiddleware
{
    private readonly RequestDelegate _next;
    private readonly ILogger<ExceptionHandlingMiddleware> _logger;

    public ExceptionHandlingMiddleware(
        RequestDelegate next,
        ILogger<ExceptionHandlingMiddleware> logger)
    {
        _next = next;
        _logger = logger;
    }

    public async Task InvokeAsync(HttpContext context)
    {
        try
        {
            await _next(context);
        }
        catch (AppException ex)
        {
            _logger.LogWarning(ex, "Application exception: {Code}", ex.Code);
            await HandleExceptionAsync(context, ex);
        }
        catch (Exception ex)
        {
            _logger.LogError(ex, "Unexpected exception occurred");
            await HandleExceptionAsync(context, ex);
        }
    }

    private static async Task HandleExceptionAsync(HttpContext context, Exception exception)
    {
        var response = exception switch
        {
            ValidationException ex => new ErrorResponse(
                ex.Code, ex.Message, ex.StatusCode, ex.Errors),
            AppException ex => new ErrorResponse(
                ex.Code, ex.Message, ex.StatusCode),
            _ => new ErrorResponse(
                "INTERNAL_ERROR", "發生內部錯誤", 500)
        };

        context.Response.StatusCode = response.StatusCode;
        context.Response.ContentType = "application/json";

        await context.Response.WriteAsJsonAsync(response);
    }
}

// 錯誤回應格式
public record ErrorResponse(
    string Code,
    string Message,
    int StatusCode,
    object? Details = null
)
{
    public bool Success => false;
    public DateTime Timestamp => DateTime.UtcNow;
}
```

### 3.3 錯誤處理原則

```csharp
// ✅ Good - 具體的錯誤處理
public async Task<User> GetUserByIdAsync(int id)
{
    if (id <= 0)
        throw new ArgumentException("ID must be greater than 0", nameof(id));

    var user = await _userRepository.GetByIdAsync(id);

    if (user is null)
        throw new NotFoundException("User", id);

    return user;
}

// ✅ Good - 使用 Result pattern（可選）
public async Task<Result<User>> GetUserByIdAsync(int id)
{
    if (id <= 0)
        return Result<User>.Failure("ID must be greater than 0");

    var user = await _userRepository.GetByIdAsync(id);

    return user is null
        ? Result<User>.Failure($"User {id} not found")
        : Result<User>.Success(user);
}

// ❌ Bad - 吞掉例外
try
{
    await RiskyOperationAsync();
}
catch (Exception)
{
    // 什麼都不做
}

// ❌ Bad - 只用 Console.WriteLine
try
{
    await RiskyOperationAsync();
}
catch (Exception ex)
{
    Console.WriteLine(ex.Message);
}
```

---

## 4. 日誌規範

### 4.1 日誌等級

| 等級 | 用途 | 範例 |
|------|------|------|
| Critical | 系統崩潰 | 資料庫連線完全失敗、應用程式無法啟動 |
| Error | 錯誤，需要立即關注 | 未處理的例外、重要操作失敗 |
| Warning | 警告，可能的問題 | 快取未命中、重試操作、效能下降 |
| Information | 重要資訊 | 服務啟動、請求完成、重要業務事件 |
| Debug | 除錯資訊 | 變數值、執行流程 |
| Trace | 詳細追蹤 | 進入/離開方法 |

### 4.2 結構化日誌

```csharp
public class UserService
{
    private readonly ILogger<UserService> _logger;

    public UserService(ILogger<UserService> logger)
    {
        _logger = logger;
    }

    public async Task<User> CreateUserAsync(CreateUserDto dto)
    {
        _logger.LogInformation(
            "Creating user with email {Email}",
            MaskEmail(dto.Email));

        try
        {
            var user = new User { Email = dto.Email, Name = dto.Name };
            await _repository.AddAsync(user);

            _logger.LogInformation(
                "User created successfully. UserId: {UserId}, Email: {Email}",
                user.Id,
                MaskEmail(user.Email));

            return user;
        }
        catch (Exception ex)
        {
            _logger.LogError(ex,
                "Failed to create user. Email: {Email}",
                MaskEmail(dto.Email));
            throw;
        }
    }

    private static string MaskEmail(string email)
    {
        var parts = email.Split('@');
        if (parts.Length != 2) return "***";
        var name = parts[0];
        var masked = name.Length > 2
            ? $"{name[0]}***{name[^1]}"
            : "***";
        return $"{masked}@{parts[1]}";
    }
}
```

### 4.3 使用 LoggerMessage 提升效能

```csharp
public static partial class LogMessages
{
    [LoggerMessage(
        EventId = 1001,
        Level = LogLevel.Information,
        Message = "User {UserId} logged in from {IpAddress}")]
    public static partial void UserLoggedIn(
        ILogger logger, int userId, string ipAddress);

    [LoggerMessage(
        EventId = 1002,
        Level = LogLevel.Warning,
        Message = "Failed login attempt for {Email} from {IpAddress}")]
    public static partial void FailedLoginAttempt(
        ILogger logger, string email, string ipAddress);

    [LoggerMessage(
        EventId = 2001,
        Level = LogLevel.Error,
        Message = "Order {OrderId} processing failed")]
    public static partial void OrderProcessingFailed(
        ILogger logger, int orderId, Exception ex);
}

// 使用方式
LogMessages.UserLoggedIn(_logger, user.Id, ipAddress);
```

### 4.4 敏感資訊處理

```csharp
// ❌ Bad - 記錄敏感資訊
_logger.LogInformation("User login: {Email}, Password: {Password}", email, password);

// ✅ Good - 遮蔽敏感資訊
_logger.LogInformation("User login: {Email}", MaskEmail(email));

// 不應記錄的資訊：
// - 密碼、API Key、Token
// - 信用卡號、身分證字號
// - 完整的個資（可記錄部分遮蔽版本）

// 使用 [LogProperties] 自動排除敏感欄位
public class AuditLog
{
    public int UserId { get; set; }
    public string Action { get; set; }

    [LogPropertyIgnore]
    public string SensitiveData { get; set; }
}
```

---

## 5. 安全性規範

### 5.1 輸入驗證

```csharp
// ✅ Good - 使用 FluentValidation
public class CreateUserDtoValidator : AbstractValidator<CreateUserDto>
{
    public CreateUserDtoValidator()
    {
        RuleFor(x => x.Email)
            .NotEmpty().WithMessage("Email 為必填")
            .EmailAddress().WithMessage("Email 格式不正確")
            .MaximumLength(255);

        RuleFor(x => x.Password)
            .NotEmpty().WithMessage("密碼為必填")
            .MinimumLength(8).WithMessage("密碼長度至少 8 個字元")
            .MaximumLength(100)
            .Matches("[A-Z]").WithMessage("密碼必須包含大寫字母")
            .Matches("[a-z]").WithMessage("密碼必須包含小寫字母")
            .Matches("[0-9]").WithMessage("密碼必須包含數字");

        RuleFor(x => x.Name)
            .NotEmpty()
            .MaximumLength(50);
    }
}

// 在 Controller 使用
[HttpPost]
public async Task<ActionResult<UserDto>> CreateUser(
    [FromBody] CreateUserDto dto,
    [FromServices] IValidator<CreateUserDto> validator)
{
    var validationResult = await validator.ValidateAsync(dto);
    if (!validationResult.IsValid)
    {
        throw new ValidationException(
            validationResult.Errors
                .GroupBy(e => e.PropertyName)
                .ToDictionary(
                    g => g.Key,
                    g => g.Select(e => e.ErrorMessage).ToArray()));
    }

    // proceed with creation
}
```

### 5.2 SQL Injection 防護

```csharp
// ❌ Bad - SQL Injection 風險
var sql = $"SELECT * FROM Users WHERE Email = '{email}'";

// ✅ Good - 使用參數化查詢
var sql = "SELECT * FROM Users WHERE Email = @Email";
await connection.QueryAsync<User>(sql, new { Email = email });

// ✅ Good - 使用 Entity Framework Core
var user = await _context.Users
    .Where(u => u.Email == email)
    .FirstOrDefaultAsync();
```

### 5.3 認證與授權

```csharp
// 密碼處理 - 使用 ASP.NET Core Identity 或 BCrypt
public class PasswordHasher
{
    private const int WorkFactor = 12;

    public string HashPassword(string password)
    {
        return BCrypt.Net.BCrypt.HashPassword(password, WorkFactor);
    }

    public bool VerifyPassword(string password, string hash)
    {
        return BCrypt.Net.BCrypt.Verify(password, hash);
    }
}

// JWT 設定
public static class JwtConfiguration
{
    public static IServiceCollection AddJwtAuthentication(
        this IServiceCollection services,
        IConfiguration configuration)
    {
        var jwtSettings = configuration.GetSection("Jwt").Get<JwtSettings>();

        services.AddAuthentication(JwtBearerDefaults.AuthenticationScheme)
            .AddJwtBearer(options =>
            {
                options.TokenValidationParameters = new TokenValidationParameters
                {
                    ValidateIssuer = true,
                    ValidateAudience = true,
                    ValidateLifetime = true,
                    ValidateIssuerSigningKey = true,
                    ValidIssuer = jwtSettings.Issuer,
                    ValidAudience = jwtSettings.Audience,
                    IssuerSigningKey = new SymmetricSecurityKey(
                        Encoding.UTF8.GetBytes(jwtSettings.SecretKey)),
                    ClockSkew = TimeSpan.Zero
                };
            });

        return services;
    }
}

// 產生 JWT Token
public string GenerateToken(User user)
{
    var claims = new[]
    {
        new Claim(ClaimTypes.NameIdentifier, user.Id.ToString()),
        new Claim(ClaimTypes.Email, user.Email),
        new Claim(ClaimTypes.Role, user.Role.ToString())
    };

    var key = new SymmetricSecurityKey(Encoding.UTF8.GetBytes(_jwtSettings.SecretKey));
    var credentials = new SigningCredentials(key, SecurityAlgorithms.HmacSha256);

    var token = new JwtSecurityToken(
        issuer: _jwtSettings.Issuer,
        audience: _jwtSettings.Audience,
        claims: claims,
        expires: DateTime.UtcNow.AddMinutes(15),  // 短期有效
        signingCredentials: credentials);

    return new JwtSecurityTokenHandler().WriteToken(token);
}
```

### 5.4 敏感資料處理

```csharp
// ✅ Good - 從環境變數或 Secret Manager 讀取
var connectionString = configuration.GetConnectionString("DefaultConnection");
var apiKey = configuration["ExternalApi:ApiKey"];

// ❌ Bad - 硬編碼密鑰
var apiKey = "sk-1234567890abcdef";  // 不要這樣做！

// appsettings.json - 不要放敏感資訊
// 使用 User Secrets (開發) 或 Azure Key Vault (生產)

// .gitignore
appsettings.Development.json
appsettings.Local.json
*.pfx
*.key
```

### 5.5 CORS 設定

```csharp
// Program.cs
builder.Services.AddCors(options =>
{
    options.AddPolicy("AllowSpecificOrigins", policy =>
    {
        policy.WithOrigins(
                "https://myapp.com",
                "https://www.myapp.com")
            .AllowAnyHeader()
            .AllowAnyMethod()
            .AllowCredentials();
    });
});

// ❌ Bad - 允許所有來源
policy.AllowAnyOrigin();  // 不要在生產環境使用
```

---

## 6. 測試規範

### 6.1 測試專案結構

```
tests/
├── MyApp.UnitTests/
│   ├── Services/
│   │   └── UserServiceTests.cs
│   ├── Validators/
│   │   └── CreateUserDtoValidatorTests.cs
│   └── Helpers/
│       └── TestDataBuilder.cs
├── MyApp.IntegrationTests/
│   ├── Controllers/
│   │   └── UsersControllerTests.cs
│   ├── Fixtures/
│   │   └── WebApplicationFixture.cs
│   └── appsettings.Testing.json
└── MyApp.E2ETests/
```

### 6.2 測試命名規範

```csharp
// 格式: MethodName_StateUnderTest_ExpectedBehavior
public class UserServiceTests
{
    [Fact]
    public async Task GetUserByIdAsync_WhenUserExists_ReturnsUser()
    {
    }

    [Fact]
    public async Task GetUserByIdAsync_WhenUserNotFound_ThrowsNotFoundException()
    {
    }

    [Fact]
    public async Task CreateUserAsync_WhenEmailAlreadyExists_ThrowsConflictException()
    {
    }

    [Theory]
    [InlineData(0)]
    [InlineData(-1)]
    public async Task GetUserByIdAsync_WhenIdIsInvalid_ThrowsArgumentException(int invalidId)
    {
    }
}
```

### 6.3 測試結構 (AAA Pattern)

```csharp
public class UserServiceTests
{
    private readonly IUserRepository _userRepository;
    private readonly ILogger<UserService> _logger;
    private readonly UserService _sut; // System Under Test

    public UserServiceTests()
    {
        _userRepository = Substitute.For<IUserRepository>();
        _logger = Substitute.For<ILogger<UserService>>();
        _sut = new UserService(_userRepository, _logger);
    }

    [Fact]
    public async Task GetUserByIdAsync_WhenUserExists_ReturnsUser()
    {
        // Arrange
        var userId = 1;
        var expectedUser = new User { Id = userId, Name = "Test User", Email = "test@example.com" };

        _userRepository
            .GetByIdAsync(userId)
            .Returns(expectedUser);

        // Act
        var result = await _sut.GetUserByIdAsync(userId);

        // Assert
        result.Should().NotBeNull();
        result.Should().BeEquivalentTo(expectedUser);
        await _userRepository.Received(1).GetByIdAsync(userId);
    }

    [Fact]
    public async Task GetUserByIdAsync_WhenUserNotFound_ThrowsNotFoundException()
    {
        // Arrange
        var userId = 999;
        _userRepository
            .GetByIdAsync(userId)
            .Returns((User?)null);

        // Act
        Func<Task> act = async () => await _sut.GetUserByIdAsync(userId);

        // Assert
        await act.Should().ThrowAsync<NotFoundException>()
            .WithMessage($"*{userId}*");
    }
}
```

### 6.4 Integration Test with WebApplicationFactory

```csharp
public class UsersControllerTests : IClassFixture<WebApplicationFactory<Program>>
{
    private readonly HttpClient _client;
    private readonly WebApplicationFactory<Program> _factory;

    public UsersControllerTests(WebApplicationFactory<Program> factory)
    {
        _factory = factory.WithWebHostBuilder(builder =>
        {
            builder.ConfigureServices(services =>
            {
                // Replace real database with in-memory
                var descriptor = services.SingleOrDefault(
                    d => d.ServiceType == typeof(DbContextOptions<AppDbContext>));

                if (descriptor != null)
                    services.Remove(descriptor);

                services.AddDbContext<AppDbContext>(options =>
                    options.UseInMemoryDatabase("TestDb"));
            });
        });

        _client = _factory.CreateClient();
    }

    [Fact]
    public async Task GetUsers_ReturnsSuccessAndCorrectContentType()
    {
        // Act
        var response = await _client.GetAsync("/api/users");

        // Assert
        response.EnsureSuccessStatusCode();
        response.Content.Headers.ContentType?.ToString()
            .Should().Be("application/json; charset=utf-8");
    }

    [Fact]
    public async Task CreateUser_WithValidData_ReturnsCreatedUser()
    {
        // Arrange
        var newUser = new { Email = "test@example.com", Name = "Test", Password = "Password123!" };
        var content = new StringContent(
            JsonSerializer.Serialize(newUser),
            Encoding.UTF8,
            "application/json");

        // Act
        var response = await _client.PostAsync("/api/users", content);

        // Assert
        response.StatusCode.Should().Be(HttpStatusCode.Created);
    }
}
```

### 6.5 Mock 使用原則 (NSubstitute)

```csharp
// ✅ Good - Mock 外部依賴
private readonly IUserRepository _userRepository = Substitute.For<IUserRepository>();
private readonly ILogger<UserService> _logger = Substitute.For<ILogger<UserService>>();
private readonly IEmailService _emailService = Substitute.For<IEmailService>();

// ✅ Good - 設定回傳值
_userRepository.GetByIdAsync(1).Returns(expectedUser);
_userRepository.GetByIdAsync(Arg.Any<int>()).Returns(expectedUser);

// ✅ Good - 設定非同步回傳
_userRepository.GetAllAsync().Returns(Task.FromResult(userList));

// ✅ Good - 設定例外
_userRepository.GetByIdAsync(999).Throws(new NotFoundException("User", 999));

// ✅ Good - 驗證呼叫
await _userRepository.Received(1).GetByIdAsync(1);           // 驗證呼叫 1 次
await _userRepository.DidNotReceive().DeleteAsync(Arg.Any<int>()); // 驗證沒有呼叫

// ✅ Good - Mock HttpClient (使用 NSubstitute.Extensions)
var httpMessageHandler = Substitute.ForPartsOf<MockHttpMessageHandler>();
httpMessageHandler.MockSend(Arg.Any<HttpRequestMessage>(), Arg.Any<CancellationToken>())
    .Returns(new HttpResponseMessage
    {
        StatusCode = HttpStatusCode.OK,
        Content = new StringContent("{\"data\": \"test\"}")
    });
var httpClient = new HttpClient(httpMessageHandler);

// ❌ Bad - 過度 Mock
// 不要 mock 被測試的類別本身
// 不要 mock POCO / DTO / Record
```

### 6.6 測試覆蓋率要求

| 類型 | 最低覆蓋率 |
|------|------------|
| 核心業務邏輯 (Services) | 90% |
| 工具類別 (Helpers/Extensions) | 80% |
| API Controllers | 80% |
| 整體專案 | 70% |

---

## 7. PR 規範

### 7.1 PR 標題格式

```
格式: [<type>] <ticket-id>: <short description>

範例:
- [feat] PROJ-123: Add user authentication
- [fix] PROJ-456: Fix login page crash on mobile
- [refactor] PROJ-789: Extract payment logic to service
```

### 7.2 PR 描述模板

```markdown
## Summary
<!-- 簡述這個 PR 做了什麼 -->

## Changes
<!-- 列出主要變更 -->
-

## Screenshots (if applicable)
<!-- UI 變更請附截圖 -->

## Testing
<!-- 描述如何測試這些變更 -->
- [ ] Unit tests added/updated
- [ ] Integration tests added/updated
- [ ] Manual testing performed

## Checklist
- [ ] Code follows project style guidelines
- [ ] Self-reviewed the code
- [ ] XML documentation added for public APIs
- [ ] No warnings from build
- [ ] All tests passing
```

### 7.3 Code Review 檢查清單

**Reviewer 應檢查**:

- [ ] **功能正確性**: 程式碼是否達成 PR 描述的目標
- [ ] **程式碼品質**: 是否遵循 C# 命名規範和專案規範
- [ ] **安全性**: 是否有 SQL Injection、XSS 等安全漏洞
- [ ] **效能**: 是否有明顯的效能問題（N+1 查詢、不必要的記憶體配置）
- [ ] **測試**: 是否有適當的測試覆蓋
- [ ] **例外處理**: 是否正確處理錯誤和邊界情況
- [ ] **非同步**: async/await 使用是否正確

**Review 回饋分類**:
| 標籤 | 說明 |
|------|------|
| `[must]` | 必須修改才能合併 |
| `[should]` | 建議修改，但不阻擋合併 |
| `[nit]` | 小建議，可忽略 |
| `[question]` | 詢問，不是要求修改 |

---

## 變更記錄

| 日期 | 版本 | 變更內容 | 作者 |
|------|------|----------|------|
| [日期] | v1.0 | 初版建立 (C# / .NET Core) | [作者] |

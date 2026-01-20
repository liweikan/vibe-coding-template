# 測試案例文件 (Test Cases)

> Test Cases Document for TDD Development (C# / .NET Core)

## 文件資訊

| 項目 | 內容 |
|------|------|
| 專案名稱 | [填入] |
| 版本 | v0.1 |
| 建立日期 | [填入] |
| 最後更新 | [填入] |
| 關聯 PRD | [連結到 01-PRD.md] |

---

## 測試策略

### 測試類型

| 類型 | 覆蓋範圍 | 工具 |
|------|----------|------|
| Unit Test | Services、Handlers、Validators | xUnit + NSubstitute + FluentAssertions |
| Integration Test | API Controllers、DbContext | WebApplicationFactory |
| E2E Test | 完整用戶流程 | Playwright |

### 測試專案結構

```
tests/
├── MyApp.UnitTests/
│   ├── Application/
│   │   ├── Users/
│   │   │   ├── Commands/
│   │   │   │   └── CreateUserCommandHandlerTests.cs
│   │   │   └── Queries/
│   │   │       └── GetUserByIdQueryHandlerTests.cs
│   │   └── Validators/
│   │       └── CreateUserDtoValidatorTests.cs
│   ├── Domain/
│   │   └── Entities/
│   │       └── UserTests.cs
│   └── Helpers/
│       └── TestDataBuilder.cs
├── MyApp.IntegrationTests/
│   ├── Controllers/
│   │   └── UsersControllerTests.cs
│   ├── Fixtures/
│   │   ├── IntegrationTestFixture.cs
│   │   └── TestDatabaseFixture.cs
│   └── appsettings.Testing.json
└── MyApp.E2ETests/
    └── Scenarios/
        └── UserRegistrationTests.cs
```

### 測試覆蓋率目標

| 指標 | 目標 |
|------|------|
| 整體覆蓋率 | > 80% |
| 核心功能覆蓋率 (Services/Handlers) | > 95% |

---

## 測試案例總覽

| ID | User Story | 測試案例數 | 狀態 |
|----|------------|------------|------|
| TC-US001 | US-001 | [數量] | 待開發 |
| TC-US002 | US-002 | [數量] | 待開發 |
| TC-US003 | US-003 | [數量] | 待開發 |

---

## TC-US001: [對應 User Story 名稱]

> 對應 PRD User Story: US-001

### 前置條件 (Preconditions)
- [前置條件1]
- [前置條件2]

### 測試案例

#### TC-US001-01: [Happy Path 測試名稱]

| 項目 | 內容 |
|------|------|
| **測試類型** | Unit / Integration / E2E |
| **優先級** | P0 / P1 / P2 |
| **狀態** | 待開發 / 開發中 / 通過 / 失敗 |

**測試步驟**:
1. [步驟1]
2. [步驟2]
3. [步驟3]

**輸入資料**:
```json
{
  "field1": "value1",
  "field2": "value2"
}
```

**預期結果**:
```json
{
  "success": true,
  "data": {}
}
```

**程式碼範例**:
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
        var expectedUser = new User
        {
            Id = userId,
            Name = "Test User",
            Email = "test@example.com"
        };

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
}
```

---

#### TC-US001-02: [Edge Case 測試名稱]

| 項目 | 內容 |
|------|------|
| **測試類型** | Unit |
| **優先級** | P1 |
| **狀態** | 待開發 |

**測試步驟**:
1. [步驟1]
2. [步驟2]

**輸入資料**:
- null 或無效的 ID

**預期結果**:
- 應拋出 NotFoundException

**程式碼範例**:
```csharp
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

[Theory]
[InlineData(0)]
[InlineData(-1)]
public async Task GetUserByIdAsync_WhenIdIsInvalid_ThrowsArgumentException(int invalidId)
{
    // Act
    Func<Task> act = async () => await _sut.GetUserByIdAsync(invalidId);

    // Assert
    await act.Should().ThrowAsync<ArgumentException>()
        .WithParameterName("id");
}
```

---

#### TC-US001-03: [Error Case 測試名稱]

| 項目 | 內容 |
|------|------|
| **測試類型** | Unit |
| **優先級** | P1 |
| **狀態** | 待開發 |

**測試步驟**:
1. [模擬錯誤情境]
2. [執行功能]
3. [驗證錯誤處理]

**輸入資料**:
- 無效的輸入資料

**預期結果**:
- 正確的例外類型
- 適當的錯誤訊息

---

## TC-US002: [對應 User Story 名稱]

> 對應 PRD User Story: US-002

### 前置條件 (Preconditions)
- [前置條件]

### 測試案例

#### TC-US002-01: [測試名稱]

| 項目 | 內容 |
|------|------|
| **測試類型** | Integration |
| **優先級** | P0 |
| **狀態** | 待開發 |

**測試步驟**:
1. [步驟]

**預期結果**:
- [預期結果]

---

## API 測試案例 (Integration Tests)

### API-001: [API 端點名稱]

| 項目 | 內容 |
|------|------|
| **端點** | POST /api/users |
| **測試類型** | Integration |

#### 成功情境

**Request**:
```http
POST /api/users
Content-Type: application/json

{
  "email": "test@example.com",
  "name": "Test User",
  "password": "Password123!"
}
```

**Expected Response**:
```http
HTTP/1.1 201 Created
Content-Type: application/json

{
  "success": true,
  "data": {
    "id": 1,
    "email": "test@example.com",
    "name": "Test User"
  }
}
```

**程式碼範例**:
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
                // 移除真實的 DbContext
                var descriptor = services.SingleOrDefault(
                    d => d.ServiceType == typeof(DbContextOptions<AppDbContext>));
                if (descriptor != null)
                    services.Remove(descriptor);

                // 使用 In-Memory Database
                services.AddDbContext<AppDbContext>(options =>
                    options.UseInMemoryDatabase("TestDb"));
            });
        });
        _client = _factory.CreateClient();
    }

    [Fact]
    public async Task CreateUser_WithValidData_ReturnsCreatedUser()
    {
        // Arrange
        var request = new CreateUserDto
        {
            Email = "test@example.com",
            Name = "Test User",
            Password = "Password123!"
        };
        var content = new StringContent(
            JsonSerializer.Serialize(request),
            Encoding.UTF8,
            "application/json");

        // Act
        var response = await _client.PostAsync("/api/users", content);

        // Assert
        response.StatusCode.Should().Be(HttpStatusCode.Created);

        var responseBody = await response.Content.ReadFromJsonAsync<ApiResponse<UserDto>>();
        responseBody.Should().NotBeNull();
        responseBody!.Success.Should().BeTrue();
        responseBody.Data.Email.Should().Be(request.Email);
    }
}
```

#### 錯誤情境 - 缺少必要欄位

**Request**:
```http
POST /api/users
Content-Type: application/json

{
  "email": "invalid-email"
}
```

**Expected Response**:
```http
HTTP/1.1 400 Bad Request
Content-Type: application/json

{
  "success": false,
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "驗證失敗",
    "details": {
      "email": ["Email 格式不正確"],
      "name": ["Name 為必填"],
      "password": ["密碼為必填"]
    }
  }
}
```

**程式碼範例**:
```csharp
[Fact]
public async Task CreateUser_WithInvalidData_ReturnsBadRequest()
{
    // Arrange
    var request = new { email = "invalid-email" };
    var content = new StringContent(
        JsonSerializer.Serialize(request),
        Encoding.UTF8,
        "application/json");

    // Act
    var response = await _client.PostAsync("/api/users", content);

    // Assert
    response.StatusCode.Should().Be(HttpStatusCode.BadRequest);

    var responseBody = await response.Content.ReadFromJsonAsync<ErrorResponse>();
    responseBody.Should().NotBeNull();
    responseBody!.Error.Code.Should().Be("VALIDATION_ERROR");
}
```

---

## E2E 測試案例

### E2E-001: [用戶流程名稱]

| 項目 | 內容 |
|------|------|
| **優先級** | P0 |
| **狀態** | 待開發 |

**測試流程**:
1. 用戶打開首頁
2. 用戶點擊 [按鈕]
3. 用戶填寫表單
4. 用戶提交
5. 驗證成功訊息顯示

**程式碼範例 (Playwright for .NET)**:
```csharp
public class UserRegistrationTests : PageTest
{
    [Test]
    public async Task User_CanRegister_Successfully()
    {
        // 1. 打開首頁
        await Page.GotoAsync("https://localhost:5001");

        // 2. 點擊註冊按鈕
        await Page.ClickAsync("text=Register");

        // 3. 填寫表單
        await Page.FillAsync("input[name='email']", "newuser@example.com");
        await Page.FillAsync("input[name='name']", "New User");
        await Page.FillAsync("input[name='password']", "Password123!");

        // 4. 提交
        await Page.ClickAsync("button[type='submit']");

        // 5. 驗證
        await Expect(Page.Locator(".success-message")).ToBeVisibleAsync();
        await Expect(Page.Locator(".success-message"))
            .ToContainTextAsync("Registration successful");
    }
}
```

---

## 測試資料管理

### Test Data Builder Pattern

```csharp
// tests/MyApp.UnitTests/Helpers/TestDataBuilder.cs
public class UserBuilder
{
    private int _id = 1;
    private string _name = "Test User";
    private string _email = "test@example.com";
    private bool _isActive = true;

    public UserBuilder WithId(int id)
    {
        _id = id;
        return this;
    }

    public UserBuilder WithName(string name)
    {
        _name = name;
        return this;
    }

    public UserBuilder WithEmail(string email)
    {
        _email = email;
        return this;
    }

    public UserBuilder Inactive()
    {
        _isActive = false;
        return this;
    }

    public User Build()
    {
        return new User
        {
            Id = _id,
            Name = _name,
            Email = _email,
            IsActive = _isActive,
            CreatedAt = DateTime.UtcNow
        };
    }
}

// 使用方式
var user = new UserBuilder()
    .WithId(1)
    .WithName("John Doe")
    .WithEmail("john@example.com")
    .Build();
```

### Fixture for Shared Test Context

```csharp
// tests/MyApp.IntegrationTests/Fixtures/TestDatabaseFixture.cs
public class TestDatabaseFixture : IAsyncLifetime
{
    public AppDbContext DbContext { get; private set; } = null!;

    public async Task InitializeAsync()
    {
        var options = new DbContextOptionsBuilder<AppDbContext>()
            .UseInMemoryDatabase(databaseName: Guid.NewGuid().ToString())
            .Options;

        DbContext = new AppDbContext(options);
        await SeedTestDataAsync();
    }

    private async Task SeedTestDataAsync()
    {
        DbContext.Users.AddRange(
            new UserBuilder().WithId(1).WithName("User 1").Build(),
            new UserBuilder().WithId(2).WithName("User 2").Build()
        );
        await DbContext.SaveChangesAsync();
    }

    public Task DisposeAsync()
    {
        DbContext.Dispose();
        return Task.CompletedTask;
    }
}

// 使用 Fixture
public class UserRepositoryTests : IClassFixture<TestDatabaseFixture>
{
    private readonly TestDatabaseFixture _fixture;

    public UserRepositoryTests(TestDatabaseFixture fixture)
    {
        _fixture = fixture;
    }

    [Fact]
    public async Task GetAllAsync_ReturnsAllUsers()
    {
        // Arrange
        var repository = new UserRepository(_fixture.DbContext);

        // Act
        var users = await repository.GetAllAsync();

        // Assert
        users.Should().HaveCount(2);
    }
}
```

---

## 測試執行指令

```bash
# 執行所有測試
dotnet test

# 執行特定測試專案
dotnet test tests/MyApp.UnitTests/MyApp.UnitTests.csproj

# 執行特定測試類別
dotnet test --filter "FullyQualifiedName~UserServiceTests"

# 執行特定測試方法
dotnet test --filter "FullyQualifiedName~GetUserByIdAsync_WhenUserExists_ReturnsUser"

# 產生覆蓋率報告 (需要 coverlet)
dotnet test --collect:"XPlat Code Coverage"

# 產生詳細覆蓋率報告
dotnet test /p:CollectCoverage=true /p:CoverletOutputFormat=opencover

# 使用 ReportGenerator 產生 HTML 報告
reportgenerator -reports:coverage.opencover.xml -targetdir:coveragereport -reporttypes:Html

# 執行測試並顯示詳細輸出
dotnet test --logger "console;verbosity=detailed"
```

---

## 變更記錄

| 日期 | 版本 | 變更內容 | 作者 |
|------|------|----------|------|
| [日期] | v0.1 | 初版建立 (C# / xUnit) | [作者] |

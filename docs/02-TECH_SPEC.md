# 技術規格文件 (Tech Spec)

> Technical Specification Document

## 文件資訊

| 項目 | 內容 |
|------|------|
| 專案名稱 | [填入] |
| 版本 | v0.1 |
| 建立日期 | [填入] |
| 最後更新 | [填入] |
| 狀態 | Draft / In Review / Approved |
| 關聯 PRD | [連結到 01-PRD.md] |

---

## 1. 概述

### 1.1 技術目標
<!-- 從技術角度描述要達成什麼 -->
[待填寫]

### 1.2 設計原則
<!-- 這個專案遵循的技術原則 -->
- [例如：簡單優先於複雜]
- [例如：可測試性]
- [例如：向後相容]

---

## 2. 技術選型

### 2.1 技術棧總覽

| 類別 | 技術 | 版本 | 選擇原因 |
|------|------|------|----------|
| 程式語言 | C# | 12 | [原因] |
| 後端框架 | ASP.NET Core | 8.0 | [原因] |
| ORM | Entity Framework Core | 8.0 | [原因] |
| 資料庫 | [SQL Server / PostgreSQL] | [版本] | [原因] |
| 快取 | [Redis / MemoryCache] | [版本] | [原因] |
| 部署平台 | [Azure / AWS / Docker] | - | [原因] |

### 2.2 開發工具

| 工具 | 用途 |
|------|------|
| IDE | Visual Studio 2022 / Rider / VS Code |
| 版本控制 | Git |
| 套件管理 | NuGet |
| 測試框架 | xUnit + NSubstitute + FluentAssertions |
| 程式碼分析 | .NET Analyzers / SonarQube |
| CI/CD | GitHub Actions / Azure DevOps |

### 2.3 常用 NuGet 套件

| 套件 | 用途 |
|------|------|
| MediatR | CQRS / Mediator Pattern |
| FluentValidation | 輸入驗證 |
| AutoMapper | DTO 對應 |
| Serilog | 結構化日誌 |
| Polly | 重試與斷路器 |
| Swashbuckle | Swagger / OpenAPI |

---

## 3. 系統架構

### 3.1 架構圖 (Clean Architecture)

```
┌─────────────────────────────────────────────────────────────┐
│                         Client                               │
│  ┌─────────────┐    ┌─────────────┐                        │
│  │   Browser   │    │ Mobile App  │                        │
│  └──────┬──────┘    └──────┬──────┘                        │
└─────────┼──────────────────┼────────────────────────────────┘
          │ HTTPS            │
          └────────┬─────────┘
                   ▼
┌─────────────────────────────────────────────────────────────┐
│                    Presentation Layer                        │
│  ┌─────────────────────────────────────────────────────┐   │
│  │              ASP.NET Core Web API                    │   │
│  │         (Controllers / Middleware / Filters)         │   │
│  └──────────────────────────┬──────────────────────────┘   │
└─────────────────────────────┼───────────────────────────────┘
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                    Application Layer                         │
│  ┌─────────────┐    ┌─────────────┐    ┌─────────────┐     │
│  │  Services   │    │   DTOs      │    │ Validators  │     │
│  │  (MediatR)  │    │             │    │(FluentValid)│     │
│  └──────┬──────┘    └─────────────┘    └─────────────┘     │
└─────────┼───────────────────────────────────────────────────┘
          ▼
┌─────────────────────────────────────────────────────────────┐
│                      Domain Layer                            │
│  ┌─────────────┐    ┌─────────────┐    ┌─────────────┐     │
│  │  Entities   │    │Value Objects│    │  Exceptions │     │
│  └─────────────┘    └─────────────┘    └─────────────┘     │
└─────────────────────────────────────────────────────────────┘
          ▲
┌─────────┴───────────────────────────────────────────────────┐
│                   Infrastructure Layer                       │
│  ┌─────────────┐    ┌─────────────┐    ┌─────────────┐     │
│  │  EF Core    │    │   Redis     │    │  External   │     │
│  │ (DbContext) │    │   Cache     │    │   APIs      │     │
│  └──────┬──────┘    └─────────────┘    └─────────────┘     │
└─────────┼───────────────────────────────────────────────────┘
          ▼
┌─────────────────────────────────────────────────────────────┐
│                      Database                                │
│  ┌─────────────────────────────────────────────────────┐   │
│  │              SQL Server / PostgreSQL                 │   │
│  └─────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────┘
```

### 3.2 目錄結構

```
MySolution/
├── CLAUDE.md
├── docs/
│   ├── 01-PRD.md
│   ├── 02-TECH_SPEC.md
│   ├── 03-TEST_CASES.md
│   ├── 04-API_SPEC.md
│   ├── TECH_GUIDELINES.md
│   ├── ADR/
│   └── CHANGELOG.md
├── src/
│   ├── MyApp.Api/                        # Presentation Layer
│   │   ├── Controllers/
│   │   │   └── UsersController.cs
│   │   ├── Middleware/
│   │   │   └── ExceptionHandlingMiddleware.cs
│   │   ├── Filters/
│   │   ├── Program.cs
│   │   ├── appsettings.json
│   │   └── MyApp.Api.csproj
│   ├── MyApp.Application/                # Application Layer
│   │   ├── Common/
│   │   │   ├── Interfaces/
│   │   │   └── Behaviors/
│   │   ├── Users/
│   │   │   ├── Commands/
│   │   │   │   ├── CreateUser/
│   │   │   │   │   ├── CreateUserCommand.cs
│   │   │   │   │   ├── CreateUserCommandHandler.cs
│   │   │   │   │   └── CreateUserCommandValidator.cs
│   │   │   └── Queries/
│   │   │       └── GetUserById/
│   │   ├── DTOs/
│   │   └── MyApp.Application.csproj
│   ├── MyApp.Domain/                     # Domain Layer
│   │   ├── Entities/
│   │   │   └── User.cs
│   │   ├── ValueObjects/
│   │   ├── Enums/
│   │   ├── Exceptions/
│   │   │   └── DomainException.cs
│   │   └── MyApp.Domain.csproj
│   └── MyApp.Infrastructure/             # Infrastructure Layer
│       ├── Data/
│       │   ├── AppDbContext.cs
│       │   ├── Configurations/
│       │   │   └── UserConfiguration.cs
│       │   └── Repositories/
│       │       └── UserRepository.cs
│       ├── Services/
│       │   └── EmailService.cs
│       └── MyApp.Infrastructure.csproj
├── tests/
│   ├── MyApp.UnitTests/
│   │   ├── Application/
│   │   └── Domain/
│   ├── MyApp.IntegrationTests/
│   │   └── Controllers/
│   └── MyApp.E2ETests/
└── MySolution.sln
```

---

## 4. 資料模型

### 4.1 Entity Relationship Diagram

```
┌──────────────┐       ┌──────────────┐
│    User      │       │    Post      │
├──────────────┤       ├──────────────┤
│ id (PK)      │───┐   │ id (PK)      │
│ email        │   │   │ title        │
│ name         │   └──▶│ user_id (FK) │
│ created_at   │       │ content      │
└──────────────┘       │ created_at   │
                       └──────────────┘
```

### 4.2 資料表定義

#### User
| 欄位 | 型別 | 約束 | 說明 |
|------|------|------|------|
| id | UUID | PK | 主鍵 |
| email | VARCHAR(255) | UNIQUE, NOT NULL | 電子郵件 |
| name | VARCHAR(100) | NOT NULL | 使用者名稱 |
| created_at | TIMESTAMP | DEFAULT NOW() | 建立時間 |

#### [其他表格...]

---

## 5. API 設計

> 詳細 API 規格請參考 `04-API_SPEC.md`

### 5.1 API 風格
- [ ] RESTful
- [ ] GraphQL
- [ ] gRPC

### 5.2 API 端點總覽

| Method | Endpoint | 描述 | 對應 User Story |
|--------|----------|------|-----------------|
| GET | /api/users | 取得用戶列表 | US-001 |
| POST | /api/users | 建立用戶 | US-002 |
| GET | /api/users/:id | 取得特定用戶 | US-001 |

---

## 6. 安全性考量

### 6.1 認證機制
- [ ] Session-based
- [ ] JWT
- [ ] OAuth 2.0

### 6.2 安全措施
- [ ] HTTPS 強制
- [ ] CORS 設定
- [ ] Rate Limiting
- [ ] Input Validation
- [ ] SQL Injection 防護
- [ ] XSS 防護

---

## 7. 效能考量

### 7.1 效能目標

| 指標 | 目標值 |
|------|--------|
| 首頁載入時間 | < 3 秒 |
| API 回應時間 | < 200ms (P95) |
| 並發用戶數 | 1000 |

### 7.2 優化策略
- [快取策略]
- [資料庫索引]
- [CDN 配置]

---

## 8. 部署架構

### 8.1 環境

| 環境 | 用途 | URL |
|------|------|-----|
| Development | 本地開發 | https://localhost:5001 |
| Staging | 測試環境 | [URL] |
| Production | 正式環境 | [URL] |

### 8.2 CI/CD 流程

```
Code Push → dotnet build → dotnet test → Docker Build → Deploy to Staging → Manual Approval → Deploy to Production
```

### 8.3 Docker 配置

```dockerfile
# Dockerfile
FROM mcr.microsoft.com/dotnet/aspnet:8.0 AS base
WORKDIR /app
EXPOSE 8080

FROM mcr.microsoft.com/dotnet/sdk:8.0 AS build
WORKDIR /src
COPY ["src/MyApp.Api/MyApp.Api.csproj", "MyApp.Api/"]
COPY ["src/MyApp.Application/MyApp.Application.csproj", "MyApp.Application/"]
COPY ["src/MyApp.Domain/MyApp.Domain.csproj", "MyApp.Domain/"]
COPY ["src/MyApp.Infrastructure/MyApp.Infrastructure.csproj", "MyApp.Infrastructure/"]
RUN dotnet restore "MyApp.Api/MyApp.Api.csproj"
COPY src/ .
RUN dotnet build "MyApp.Api/MyApp.Api.csproj" -c Release -o /app/build

FROM build AS publish
RUN dotnet publish "MyApp.Api/MyApp.Api.csproj" -c Release -o /app/publish

FROM base AS final
WORKDIR /app
COPY --from=publish /app/publish .
ENTRYPOINT ["dotnet", "MyApp.Api.dll"]
```

---

## 9. 監控與日誌

### 9.1 監控項目
- [ ] 應用程式健康檢查
- [ ] API 回應時間
- [ ] 錯誤率
- [ ] 資源使用率

### 9.2 日誌策略
- 日誌框架：Serilog
- 日誌等級：Trace, Debug, Information, Warning, Error, Critical
- 日誌輸出：Console (開發)、File (Staging)、Application Insights / Seq (Production)
- 日誌保留期限：[天數]

```csharp
// Program.cs - Serilog 配置範例
Log.Logger = new LoggerConfiguration()
    .MinimumLevel.Override("Microsoft", LogEventLevel.Information)
    .Enrich.FromLogContext()
    .WriteTo.Console()
    .WriteTo.File("logs/log-.txt", rollingInterval: RollingInterval.Day)
    .CreateLogger();
```

---

## 10. 技術債與已知限制

| 項目 | 說明 | 優先處理時機 |
|------|------|--------------|
| [技術債1] | [說明] | [何時處理] |

---

## 變更記錄

| 日期 | 版本 | 變更內容 | 作者 |
|------|------|----------|------|
| [日期] | v0.1 | 初版建立 | [作者] |

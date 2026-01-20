# 技術指南 (Tech Guidelines)

> 跨專案通用的開發規範，適用於所有專案。

## 文件資訊

| 項目 | 內容 |
|------|------|
| 版本 | v1.0 |
| 建立日期 | [填入] |
| 最後更新 | [填入] |

---

## 1. 程式碼風格規範

### 1.1 命名規範

| 類型 | 規範 | 範例 |
|------|------|------|
| 變數 | camelCase | `userName`, `isActive` |
| 常數 | UPPER_SNAKE_CASE | `MAX_RETRY_COUNT`, `API_BASE_URL` |
| 函數 | camelCase，動詞開頭 | `getUserById()`, `calculateTotal()` |
| 類別 | PascalCase | `UserService`, `OrderRepository` |
| 介面 | PascalCase，I 前綴（可選） | `IUserRepository`, `UserRepository` |
| 檔案（元件） | PascalCase | `UserProfile.tsx`, `OrderList.vue` |
| 檔案（工具） | camelCase 或 kebab-case | `dateUtils.ts`, `date-utils.ts` |
| CSS 類別 | kebab-case | `user-profile`, `nav-item--active` |

### 1.2 命名原則

```
✅ Good
- isLoading, hasPermission, canEdit     // Boolean 用 is/has/can 前綴
- getUserById, createOrder              // 函數用動詞開頭
- userList, orderItems                  // 複數表示陣列
- handleClick, onSubmit                 // 事件處理用 handle/on 前綴

❌ Bad
- data, info, temp                      // 太模糊
- doStuff, processData                  // 不夠具體
- UsersList                             // 類別不用複數
```

### 1.3 縮排與格式化

| 項目 | 規範 |
|------|------|
| 縮排 | 2 spaces（或依專案設定） |
| 行寬 | 最大 100-120 字元 |
| 分號 | 依專案統一（建議：TypeScript 用，Python 不用） |
| 引號 | 依專案統一（建議：單引號） |

### 1.4 Import 順序

```typescript
// 1. Node.js 內建模組
import path from 'path';
import fs from 'fs';

// 2. 第三方套件
import express from 'express';
import { Injectable } from '@nestjs/common';

// 3. 專案內部模組 - 絕對路徑
import { UserService } from '@/services/UserService';
import { User } from '@/types';

// 4. 相對路徑
import { helper } from './utils';
import styles from './styles.module.css';
```

### 1.5 註解規範

```typescript
// ✅ Good - 解釋「為什麼」
// 使用 setTimeout 避免 React 18 的 batching 問題
setTimeout(() => setCount(count + 1), 0);

// ✅ Good - 複雜邏輯的說明
// Fisher-Yates shuffle algorithm
for (let i = array.length - 1; i > 0; i--) { ... }

// ❌ Bad - 解釋「是什麼」（程式碼本身已說明）
// 設定 count 為 0
const count = 0;

// ❌ Bad - 過時的註解
// TODO: 記得要修復這個 bug（2019 年寫的）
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

### 3.1 錯誤類型定義

```typescript
// 定義自訂錯誤類別
class AppError extends Error {
  constructor(
    public code: string,
    public message: string,
    public statusCode: number = 500,
    public details?: unknown
  ) {
    super(message);
    this.name = 'AppError';
  }
}

// 常見錯誤類型
class ValidationError extends AppError {
  constructor(message: string, details?: unknown) {
    super('VALIDATION_ERROR', message, 400, details);
  }
}

class NotFoundError extends AppError {
  constructor(resource: string) {
    super('NOT_FOUND', `${resource} not found`, 404);
  }
}

class UnauthorizedError extends AppError {
  constructor(message = 'Unauthorized') {
    super('UNAUTHORIZED', message, 401);
  }
}
```

### 3.2 錯誤處理原則

```typescript
// ✅ Good - 具體的錯誤處理
try {
  const user = await userService.findById(id);
  if (!user) {
    throw new NotFoundError('User');
  }
} catch (error) {
  if (error instanceof NotFoundError) {
    return res.status(404).json({ error: error.message });
  }
  // 未預期的錯誤，記錄並回傳通用訊息
  logger.error('Unexpected error', { error, userId: id });
  return res.status(500).json({ error: 'Internal server error' });
}

// ❌ Bad - 吞掉錯誤
try {
  await riskyOperation();
} catch (error) {
  // 什麼都不做
}

// ❌ Bad - 只用 console.log
try {
  await riskyOperation();
} catch (error) {
  console.log(error);
}
```

### 3.3 錯誤訊息格式

```typescript
// API 錯誤回應格式
interface ErrorResponse {
  success: false;
  error: {
    code: string;        // 機器可讀的錯誤碼
    message: string;     // 人類可讀的訊息
    details?: unknown;   // 額外細節（如驗證錯誤的欄位）
  };
  timestamp: string;
}

// 範例
{
  "success": false,
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "驗證失敗",
    "details": {
      "email": "電子郵件格式不正確",
      "password": "密碼長度至少 8 個字元"
    }
  },
  "timestamp": "2024-01-01T00:00:00.000Z"
}
```

---

## 4. 日誌規範

### 4.1 日誌等級

| 等級 | 用途 | 範例 |
|------|------|------|
| ERROR | 錯誤，需要立即關注 | 資料庫連線失敗、未處理的例外 |
| WARN | 警告，可能的問題 | 快取未命中、重試操作 |
| INFO | 重要資訊 | 服務啟動、請求完成 |
| DEBUG | 除錯資訊 | 變數值、執行流程 |
| TRACE | 詳細追蹤 | 進入/離開函數 |

### 4.2 日誌格式

```typescript
// 結構化日誌
logger.info('User login successful', {
  userId: user.id,
  email: user.email,
  ip: req.ip,
  userAgent: req.headers['user-agent']
});

// 輸出格式
{
  "level": "info",
  "message": "User login successful",
  "userId": "123",
  "email": "user@example.com",
  "ip": "192.168.1.1",
  "timestamp": "2024-01-01T00:00:00.000Z"
}
```

### 4.3 敏感資訊處理

```typescript
// ❌ Bad - 記錄敏感資訊
logger.info('User login', { email, password });

// ✅ Good - 遮蔽敏感資訊
logger.info('User login', {
  email: maskEmail(email),  // u***@example.com
  password: '[REDACTED]'
});

// 不應記錄的資訊
// - 密碼、API Key、Token
// - 信用卡號、身分證字號
// - 完整的個資（可記錄部分遮蔽版本）
```

---

## 5. 安全性規範

### 5.1 輸入驗證

```typescript
// ✅ Good - 使用驗證庫
import { z } from 'zod';

const CreateUserSchema = z.object({
  email: z.string().email(),
  password: z.string().min(8).max(100),
  name: z.string().min(1).max(50)
});

// 在 Controller 層驗證
const result = CreateUserSchema.safeParse(req.body);
if (!result.success) {
  throw new ValidationError('Invalid input', result.error);
}

// ❌ Bad - 直接使用未驗證的輸入
const { email, password } = req.body;
await db.query(`SELECT * FROM users WHERE email = '${email}'`); // SQL Injection!
```

### 5.2 常見漏洞防護

| 漏洞 | 防護措施 |
|------|----------|
| SQL Injection | 使用 ORM 或 Prepared Statements |
| XSS | 輸出編碼、Content Security Policy |
| CSRF | CSRF Token、SameSite Cookie |
| 敏感資料外洩 | 加密儲存、HTTPS、適當的存取控制 |

### 5.3 認證與授權

```typescript
// 密碼處理
import bcrypt from 'bcrypt';

// 儲存密碼
const hashedPassword = await bcrypt.hash(password, 12);

// 驗證密碼
const isValid = await bcrypt.compare(password, hashedPassword);

// JWT 最佳實踐
const token = jwt.sign(
  { userId: user.id, role: user.role },
  process.env.JWT_SECRET,
  {
    expiresIn: '15m',      // 短期有效
    algorithm: 'HS256'
  }
);
```

### 5.4 敏感資料處理

```typescript
// 環境變數
// ✅ Good
const apiKey = process.env.API_KEY;

// ❌ Bad
const apiKey = 'sk-1234567890abcdef';  // 不要硬編碼

// .env 檔案不應提交到 Git
// .gitignore
.env
.env.local
*.pem
*.key
```

---

## 6. 測試規範

### 6.1 測試命名規範

```typescript
// 格式: should <expected behavior> when <condition>
describe('UserService', () => {
  describe('createUser', () => {
    it('should create a new user when valid data is provided', () => {});
    it('should throw ValidationError when email is invalid', () => {});
    it('should throw ConflictError when email already exists', () => {});
  });
});
```

### 6.2 測試結構 (AAA Pattern)

```typescript
it('should return user when valid id is provided', async () => {
  // Arrange - 準備測試資料
  const userId = '123';
  const mockUser = { id: userId, name: 'Test User' };
  userRepository.findById.mockResolvedValue(mockUser);

  // Act - 執行被測試的功能
  const result = await userService.getUserById(userId);

  // Assert - 驗證結果
  expect(result).toEqual(mockUser);
  expect(userRepository.findById).toHaveBeenCalledWith(userId);
});
```

### 6.3 Mock 使用原則

```typescript
// ✅ Good - Mock 外部依賴
jest.mock('./services/emailService');
jest.mock('./repositories/userRepository');

// ✅ Good - Mock 網路請求
import nock from 'nock';
nock('https://api.example.com')
  .get('/users/123')
  .reply(200, { id: '123', name: 'Test' });

// ❌ Bad - 過度 Mock，失去測試意義
// 不要 mock 被測試的模組本身
```

### 6.4 測試覆蓋率要求

| 類型 | 最低覆蓋率 |
|------|------------|
| 核心業務邏輯 | 90% |
| 工具函數 | 80% |
| API 端點 | 80% |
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
- [ ] Manual testing performed

## Checklist
- [ ] Code follows project style guidelines
- [ ] Self-reviewed the code
- [ ] Commented complex logic
- [ ] Updated documentation if needed
- [ ] No console.log or debug code left
```

### 7.3 Code Review 檢查清單

**Reviewer 應檢查**:

- [ ] **功能正確性**: 程式碼是否達成 PR 描述的目標
- [ ] **程式碼品質**: 是否遵循專案規範、是否易讀
- [ ] **安全性**: 是否有安全漏洞
- [ ] **效能**: 是否有明顯的效能問題
- [ ] **測試**: 是否有適當的測試覆蓋
- [ ] **邊界情況**: 是否處理了錯誤和邊界情況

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
| [日期] | v1.0 | 初版建立 | [作者] |

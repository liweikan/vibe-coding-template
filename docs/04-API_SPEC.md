# API 規格文件 (API Specification)

> API Specification Document

## 文件資訊

| 項目 | 內容 |
|------|------|
| 專案名稱 | [填入] |
| API 版本 | v1 |
| Base URL | `https://api.example.com/v1` |
| 建立日期 | [填入] |
| 最後更新 | [填入] |

---

## 1. 概述

### 1.1 API 風格
- [x] RESTful
- [ ] GraphQL
- [ ] gRPC

### 1.2 通用規範

#### Base URL
```
Production: https://api.example.com/v1
Staging:    https://staging-api.example.com/v1
Development: http://localhost:3000/api/v1
```

#### 請求格式
- Content-Type: `application/json`
- Accept: `application/json`

#### 回應格式
```json
{
  "success": true,
  "data": {},
  "message": "操作成功",
  "timestamp": "2024-01-01T00:00:00.000Z"
}
```

#### 錯誤回應格式
```json
{
  "success": false,
  "error": {
    "code": "ERROR_CODE",
    "message": "錯誤描述",
    "details": {}
  },
  "timestamp": "2024-01-01T00:00:00.000Z"
}
```

---

## 2. 認證

### 2.1 認證方式
- [ ] API Key
- [ ] Bearer Token (JWT)
- [ ] OAuth 2.0

### 2.2 認證標頭
```http
Authorization: Bearer <token>
```

### 2.3 認證端點

#### POST /auth/login
登入並取得 Token

**Request Body**:
```json
{
  "email": "user@example.com",
  "password": "password123"
}
```

**Success Response** (200):
```json
{
  "success": true,
  "data": {
    "token": "eyJhbGciOiJIUzI1NiIs...",
    "expiresIn": 3600,
    "user": {
      "id": "uuid",
      "email": "user@example.com",
      "name": "User Name"
    }
  }
}
```

**Error Response** (401):
```json
{
  "success": false,
  "error": {
    "code": "INVALID_CREDENTIALS",
    "message": "帳號或密碼錯誤"
  }
}
```

---

## 3. API 端點

### 3.1 Users

#### GET /users
取得用戶列表

| 項目 | 內容 |
|------|------|
| 認證 | 需要 |
| 權限 | Admin |

**Query Parameters**:
| 參數 | 型別 | 必填 | 說明 |
|------|------|------|------|
| page | number | 否 | 頁碼，預設 1 |
| limit | number | 否 | 每頁筆數，預設 20 |
| search | string | 否 | 搜尋關鍵字 |

**Request Example**:
```http
GET /users?page=1&limit=20
Authorization: Bearer <token>
```

**Success Response** (200):
```json
{
  "success": true,
  "data": {
    "users": [
      {
        "id": "uuid-1",
        "email": "user1@example.com",
        "name": "User 1",
        "createdAt": "2024-01-01T00:00:00.000Z"
      }
    ],
    "pagination": {
      "page": 1,
      "limit": 20,
      "total": 100,
      "totalPages": 5
    }
  }
}
```

---

#### GET /users/:id
取得特定用戶

| 項目 | 內容 |
|------|------|
| 認證 | 需要 |
| 權限 | User (自己) / Admin |

**Path Parameters**:
| 參數 | 型別 | 說明 |
|------|------|------|
| id | string | 用戶 UUID |

**Success Response** (200):
```json
{
  "success": true,
  "data": {
    "id": "uuid",
    "email": "user@example.com",
    "name": "User Name",
    "createdAt": "2024-01-01T00:00:00.000Z",
    "updatedAt": "2024-01-01T00:00:00.000Z"
  }
}
```

**Error Response** (404):
```json
{
  "success": false,
  "error": {
    "code": "USER_NOT_FOUND",
    "message": "找不到該用戶"
  }
}
```

---

#### POST /users
建立用戶

| 項目 | 內容 |
|------|------|
| 認證 | 不需要 (註冊) / 需要 (Admin 建立) |

**Request Body**:
| 欄位 | 型別 | 必填 | 說明 |
|------|------|------|------|
| email | string | 是 | 電子郵件 |
| password | string | 是 | 密碼 (min 8 chars) |
| name | string | 是 | 姓名 |

```json
{
  "email": "newuser@example.com",
  "password": "password123",
  "name": "New User"
}
```

**Success Response** (201):
```json
{
  "success": true,
  "data": {
    "id": "uuid",
    "email": "newuser@example.com",
    "name": "New User",
    "createdAt": "2024-01-01T00:00:00.000Z"
  },
  "message": "用戶建立成功"
}
```

**Error Response** (400):
```json
{
  "success": false,
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "驗證失敗",
    "details": {
      "email": "電子郵件格式不正確",
      "password": "密碼長度至少 8 個字元"
    }
  }
}
```

---

#### PUT /users/:id
更新用戶

| 項目 | 內容 |
|------|------|
| 認證 | 需要 |
| 權限 | User (自己) / Admin |

**Request Body**:
```json
{
  "name": "Updated Name"
}
```

**Success Response** (200):
```json
{
  "success": true,
  "data": {
    "id": "uuid",
    "email": "user@example.com",
    "name": "Updated Name",
    "updatedAt": "2024-01-02T00:00:00.000Z"
  },
  "message": "用戶更新成功"
}
```

---

#### DELETE /users/:id
刪除用戶

| 項目 | 內容 |
|------|------|
| 認證 | 需要 |
| 權限 | Admin |

**Success Response** (200):
```json
{
  "success": true,
  "message": "用戶已刪除"
}
```

---

## 4. 錯誤代碼

| HTTP Status | Error Code | 說明 |
|-------------|------------|------|
| 400 | VALIDATION_ERROR | 請求資料驗證失敗 |
| 400 | BAD_REQUEST | 請求格式錯誤 |
| 401 | UNAUTHORIZED | 未認證 |
| 401 | INVALID_CREDENTIALS | 帳號或密碼錯誤 |
| 401 | TOKEN_EXPIRED | Token 已過期 |
| 403 | FORBIDDEN | 無權限存取 |
| 404 | NOT_FOUND | 資源不存在 |
| 404 | USER_NOT_FOUND | 用戶不存在 |
| 409 | CONFLICT | 資源衝突（如 email 已存在） |
| 429 | RATE_LIMIT_EXCEEDED | 請求次數超過限制 |
| 500 | INTERNAL_ERROR | 伺服器內部錯誤 |

---

## 5. Rate Limiting

| 端點類型 | 限制 |
|----------|------|
| 一般 API | 100 requests / minute |
| 認證 API | 10 requests / minute |

超過限制時回應：
```json
{
  "success": false,
  "error": {
    "code": "RATE_LIMIT_EXCEEDED",
    "message": "請求次數超過限制，請稍後再試",
    "retryAfter": 60
  }
}
```

---

## 6. Webhooks (如適用)

### 6.1 Webhook 事件

| 事件 | 說明 |
|------|------|
| user.created | 用戶建立時觸發 |
| user.updated | 用戶更新時觸發 |
| user.deleted | 用戶刪除時觸發 |

### 6.2 Webhook Payload
```json
{
  "event": "user.created",
  "timestamp": "2024-01-01T00:00:00.000Z",
  "data": {
    "id": "uuid",
    "email": "user@example.com"
  }
}
```

---

## 變更記錄

| 日期 | 版本 | 變更內容 | 作者 |
|------|------|----------|------|
| [日期] | v1.0 | 初版建立 | [作者] |

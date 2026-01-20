# 測試案例文件 (Test Cases)

> Test Cases Document for TDD Development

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
| Unit Test | 函數、元件 | [Jest / Vitest] |
| Integration Test | API、服務整合 | [Supertest] |
| E2E Test | 完整用戶流程 | [Playwright / Cypress] |

### 測試覆蓋率目標

| 指標 | 目標 |
|------|------|
| 整體覆蓋率 | > 80% |
| 核心功能覆蓋率 | > 95% |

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
  "status": "success",
  "data": {}
}
```

**程式碼範例**:
```typescript
describe('功能名稱', () => {
  it('應該要 [預期行為]', () => {
    // Arrange
    const input = { field1: 'value1' };

    // Act
    const result = functionUnderTest(input);

    // Assert
    expect(result).toEqual(expectedOutput);
  });
});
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
```json
{
  "field1": null
}
```

**預期結果**:
- 應拋出錯誤 / 返回預設值

**程式碼範例**:
```typescript
it('當輸入為 null 時應該要 [預期行為]', () => {
  // Arrange
  const input = null;

  // Act & Assert
  expect(() => functionUnderTest(input)).toThrow('Error message');
});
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
- 正確的錯誤訊息
- 適當的錯誤代碼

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

## API 測試案例

### API-001: [API 端點名稱]

| 項目 | 內容 |
|------|------|
| **端點** | POST /api/endpoint |
| **測試類型** | Integration |

#### 成功情境

**Request**:
```http
POST /api/endpoint
Content-Type: application/json

{
  "field": "value"
}
```

**Expected Response**:
```http
HTTP/1.1 200 OK
Content-Type: application/json

{
  "success": true,
  "data": {}
}
```

#### 錯誤情境 - 缺少必要欄位

**Request**:
```http
POST /api/endpoint
Content-Type: application/json

{}
```

**Expected Response**:
```http
HTTP/1.1 400 Bad Request
Content-Type: application/json

{
  "success": false,
  "error": "Missing required field"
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

**程式碼範例**:
```typescript
test('用戶完整流程', async ({ page }) => {
  // 1. 打開首頁
  await page.goto('/');

  // 2. 點擊按鈕
  await page.click('button#action');

  // 3. 填寫表單
  await page.fill('input[name="field"]', 'value');

  // 4. 提交
  await page.click('button[type="submit"]');

  // 5. 驗證
  await expect(page.locator('.success-message')).toBeVisible();
});
```

---

## 測試資料管理

### 測試資料集

| 資料集名稱 | 用途 | 位置 |
|------------|------|------|
| users.json | 測試用戶資料 | `__tests__/fixtures/` |
| products.json | 測試產品資料 | `__tests__/fixtures/` |

### Mock 資料

```typescript
// __tests__/mocks/userMock.ts
export const mockUser = {
  id: '123',
  email: 'test@example.com',
  name: 'Test User'
};
```

---

## 測試執行指令

```bash
# 執行所有測試
npm test

# 執行特定測試檔案
npm test -- path/to/test.spec.ts

# 執行並產生覆蓋率報告
npm test -- --coverage

# Watch 模式
npm test -- --watch
```

---

## 變更記錄

| 日期 | 版本 | 變更內容 | 作者 |
|------|------|----------|------|
| [日期] | v0.1 | 初版建立 | [作者] |

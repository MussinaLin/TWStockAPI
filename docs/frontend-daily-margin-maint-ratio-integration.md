# 前端串接：個股每日資料（`/api/daily`）新增融資維持率

本文件給**前端**參考，說明 `/api/daily/:date` 與 `/api/daily/stock/:symbol` 新增的欄位 `margin_maint_ratio`（融資維持率，commit `789dbf5`）。

舊欄位的格式、排序、參數都沒有變，既有程式不用改。

- 登入與帶 token 的方式：見 [frontend-api-auth-integration.md](frontend-api-auth-integration.md)
- 完整 API 規格：見 TWStockAPI `README.md` 的 Daily 段落

---

## 1. 新增欄位

| 欄位 | 型別 | 說明 | 可能為 `null` |
|------|------|------|:---:|
| `margin_maint_ratio` | `number` | 融資維持率，**比率**（`1.6805` = 168.05%） | 是 |

---

## 2. API 一覽

| Method | Path | 新欄位 |
|--------|------|:---:|
| `GET` | `/api/daily/:date` | 有（每一檔股票都有） |
| `GET` | `/api/daily/stock/:symbol?limit=N` | 有（每一天都有） |
| `GET` | `/api/daily/dates` | 不變（只回日期陣列） |

- Base URL 與環境同 [frontend-api-auth-integration.md §2](frontend-api-auth-integration.md#2-環境)。
- 登入規則跟其他 `/api` 一樣：後端開啟 JWT 驗證（`JWT_TOKEN_ENABLE`）時要帶 `Authorization: Bearer <token>`，關閉時不用。和 favorites / custom-signals 不同，這組**不是**一律需要登入。
- `GET /api/daily/:date`：`date` 用 `YYYY-MM-DD`；回傳該日所有股票，依 `symbol` 排序。
- `GET /api/daily/stock/:symbol`：依 `trade_date` **由新到舊**排序；`limit` 預設 `60`，最大 `365`。畫圖時如果需要由舊到新，請在前端反轉陣列。

---

## 3. Response 範例

以下是 staging 的實際資料。**只列出和融資相關的欄位**，其他欄位（OHLCV、法人、技術指標等）不變，照舊回傳。

### 3.1 `GET /api/daily/2026-12-02`（節錄 2 檔）

```json
[
  {
    "symbol": "2330",
    "name": "台積電",
    "close": 2310,
    "margin_balance": 26407,
    "short_balance": 46,
    "short_margin_ratio": 0.001742,
    "margin_maint_ratio": 1.6805
  },
  {
    "symbol": "2444",
    "name": "兆勁",
    "close": 11.3,
    "margin_balance": 0,
    "short_balance": 0,
    "short_margin_ratio": null,
    "margin_maint_ratio": null
  }
]
```

`2444` 當天沒有融資餘額，所以 `margin_maint_ratio` 是 `null`。

### 3.2 `GET /api/daily/stock/2317?limit=3`

```json
[
  {
    "trade_date": "2026-12-02",
    "close": 224,
    "margin_balance": 46372,
    "short_balance": 572,
    "short_margin_ratio": 0.012335,
    "margin_maint_ratio": 1.532
  },
  {
    "trade_date": "2026-12-01",
    "close": 226.5,
    "margin_balance": 46726,
    "short_balance": 578,
    "short_margin_ratio": 0.01237,
    "margin_maint_ratio": 1.5475
  },
  {
    "trade_date": "2026-11-30",
    "close": 227.5,
    "margin_balance": null,
    "short_balance": null,
    "short_margin_ratio": null,
    "margin_maint_ratio": null
  }
]
```

2026-11-30 這天 staging 的融資資料缺漏，所以融資相關欄位都是 `null`（見 §4）。

### 3.3 TypeScript 型別

在既有的個股每日資料型別（`/api/daily/:date` 與 `/api/daily/stock/:symbol` 共用的那個）加上一個欄位：

```ts
interface StockDaily {
  // ...既有欄位不變
  margin_maint_ratio: number | null; // 789dbf5 新增；比率，1.6805 = 168.05%
}
```

---

## 4. 欄位說明

- **照 DB 原值回傳**：值由 TWStockAnalysis 每日批次計算（`stock_daily_statistics.margin_maint_ratio`），API 只負責轉出來，後端不換算。
- **是比率，不是百分比**：顯示成百分比時要自己 × 100：`(1.6805 * 100).toFixed(2) + "%"` → `168.05%`。
- **JSON 會省略尾端的 0**：DB 存到小數 4 位，但 `1.5320` 在 JSON 裡會是 `1.532`。顯示時請用 `toFixed(2)`（百分比）之類的方式自己補位數，不要直接顯示原始數字。
- **這是個股的整體數值**：代表這檔股票全部融資部位的融資維持率，**不是**使用者自己帳戶的維持率。
- **什麼時候是 `null`**：
  - 該股沒有融資餘額（`margin_balance` 為 `0` 或 `null`），或無法計算。
  - 某天融資資料缺漏。例如 staging 的 2026-11-30，270 檔中有 267 檔是 `null`。
  - `null` **不是** `0`，也不會少掉 key。請顯示成「—」之類；畫折線圖時請斷開或跳過該點，不要當成 0 畫進去。
- **值域沒有固定範圍**：staging 2026-12-02 的值介於 `0.92` ~ `3.58`，大部分落在 `1.0` ~ `2.0`，**可能低於 `1`**。圖表的 Y 軸請依資料自動調整，不要寫死範圍。

---

## 5. 錯誤回應

| 狀況 | Status | Body |
|------|--------|------|
| `/api/daily/:date` 該日沒有資料（例如假日） | `200` | `[]` |
| `/api/daily/:date` 日期格式錯誤（例如 `abc`） | `500` | `{"detail":"Internal server error"}` |
| `/api/daily/stock/:symbol` 股票代號不存在 | `200` | `[]` |
| JWT 驗證開啟、token 過期 | `401` | `{"error":"token expired"}` |
| JWT 驗證開啟、沒帶 token 或 token 無效 | `401` | `{"error":"unauthorized"}` |

- 查無資料時回空陣列，**不是** `404`。
- 日期格式錯誤目前回 `500` 而不是 `400`（整個專案都是這樣）。請在前端先檢查 `YYYY-MM-DD` 格式再打 API。

---

## 6. 前端需配合的事項

1. 個股每日資料型別加上 `margin_maint_ratio: number | null`（見 §3.3）。
2. 處理 `null`，不要當成 0（顯示「—」，折線圖斷開）。
3. 顯示百分比時要 × 100，並自己補小數位數（例如 `toFixed(2)`）。
4. **上線過渡期**：後端某個環境還沒部署新版時，回應裡不會有這個欄位（值是 `undefined`）。建議讀取時加上預設值，例如 `d.margin_maint_ratio ?? null`，避免前端比後端先上線時出錯。各環境的部署狀態請向後端確認。

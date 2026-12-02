---
title: TWStock API (Gin)
description: 台股分析資料 REST API Server (Go/Gin)
tags:
  - gin
  - golang
  - twstock
---

# TWStock API (Gin)

台股分析資料 REST API Server，使用 Go + [Gin](https://gin-gonic.com/) 框架。

資料來源為 PostgreSQL，由 [TWStockAnalysis](../TWStockAnalysis) 批次作業負責寫入。例外是「我的最愛」（`/api/favorites`，寫入 `user_favorite_stocks`、`user_favorite_groups`）與「自訂訊號」（`/api/custom-signals`，寫入 `user_stock_signals`）。

[![Deploy on Railway](https://railway.app/button.svg)](https://railway.app/new/template/dTvvSf)

## 需求

- Go 1.23+
- PostgreSQL（由 TWStockAnalysis 的 `docker compose up -d` 啟動）

## 設定

```bash
cp .env.example .env
```

確保 `DATABASE_URL` 指向與 TWStockAnalysis 相同的 PostgreSQL。

| 環境變數 | 必填 | 說明 |
|----------|------|------|
| `DATABASE_URL` | 是 | PostgreSQL 連線字串 |
| `JWT_SECRET` | 是（`/api/favorites`、`/api/custom-signals` 一律需要；其他 `/api` 在啟用 JWT 驗證時需要） | 驗證 JWT 的密鑰，必須與 AccountService 的 `JWT_SECRET` 相同 |
| `PORT` | 否 | 服務 port，預設 `8080` |

## 啟動

```bash
# 本地開發
go run .

# 透過 Railway
railway run go run .
```

---

## 認證

`/api/*` 前面有 JWT 驗證 middleware，是否啟用由 DB `config` 表的 `JWT_TOKEN_ENABLE` 決定。`/health`、`/health/db` 永遠不驗證。

| `JWT_TOKEN_ENABLE` | 行為 |
|--------------------|------|
| `false`（預設；沒有這一列也視為 `false`） | 不驗證，不帶 token 也能存取 |
| `true`（不分大小寫） | 必須帶 AccountService 簽發的 JWT |

啟用時，每個 request 需帶：

```
Authorization: Bearer <AccountService 回傳的 token>
```

Token 的 `sub`（使用者 id）必須存在於 `users` 表。

**驗證失敗回應：**

| HTTP | Body | 意義 |
|------|------|------|
| `401` | `{"error":"token expired"}` | Token 已過期，請重新登入 |
| `401` | `{"error":"unauthorized"}` | 沒帶 token、格式錯誤、簽章無效，或使用者不存在 |
| `500` | `{"detail":"Internal server error"}` | 讀取設定或使用者時 DB 出錯，或伺服器沒有設定 `JWT_SECRET` |

**切換開關**（60 秒內生效，不需重新部署）：

```sql
UPDATE config SET value = 'true', updated_time = now() WHERE key = 'JWT_TOKEN_ENABLE';
```

第一次設定時執行 `db/config.sql` 建立這一列（預設 `false`）。

**例外：`/api/favorites/*` 與 `/api/custom-signals/*` 一律需要登入**，不受 `JWT_TOKEN_ENABLE` 影響，驗證失敗的回應同上表。

前端串接方式（如何在 request 帶 token、401 處理、CORS）見 [docs/frontend-api-auth-integration.md](docs/frontend-api-auth-integration.md)。

---

## API Endpoints

### Health

| Method | Path | Description |
|--------|------|-------------|
| GET | `/health` | 健康檢查 |
| GET | `/health/db` | 資料庫連線檢查 |

#### `GET /health`

**Response:**

```json
{ "status": "ok" }
```

#### `GET /health/db`

**Response (200):**

```json
{ "status": "ok" }
```

**Response (503):**

```json
{ "status": "error", "detail": "error message" }
```

---

### Stocks

| Method | Path | Description |
|--------|------|-------------|
| GET | `/api/stocks` | 列出所有股票 |
| GET | `/api/stocks/:symbol` | 取得單一股票資訊 |

#### `GET /api/stocks`

**Query Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `enabled` | bool | （無） | 篩選啟用狀態，例如 `?enabled=true` |

**Response (200):**

```json
[
  {
    "symbol": "2330",
    "name": "台積電",
    "enabled": true,
    "issued_shares": 25930380458
  }
]
```

#### `GET /api/stocks/:symbol`

**Path Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `symbol` | string | 股票代號，例如 `2330` |

**Response (200):**

```json
{
  "symbol": "2330",
  "name": "台積電",
  "enabled": true,
  "issued_shares": 25930380458
}
```

**Response (404):**

```json
{ "error": "not found" }
```

---

### Daily Data

| Method | Path | Description |
|--------|------|-------------|
| GET | `/api/daily/dates` | 列出可用交易日 |
| GET | `/api/daily/:date` | 取得某日所有股票資料（含技術指標） |
| GET | `/api/daily/stock/:symbol` | 取得個股歷史資料（含技術指標） |

#### `GET /api/daily/dates`

**Query Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `limit` | int | `30` | 回傳筆數上限（最大 365） |

**Response (200):**

```json
["2026-03-20", "2026-03-19", "2026-03-18"]
```

#### `GET /api/daily/:date`

**Path Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `date` | string | 交易日期（ISO 格式 `YYYY-MM-DD`） |

**Response (200):**

```json
[
  {
    "symbol": "2330",
    "name": "台積電",
    "open": 590.0,
    "close": 595.0,
    "high": 598.0,
    "low": 588.0,
    "volume": 25000000,
    "price_limit_up": false,
    "price_limit_down": false,
    "turnover_rate": 0.0012,
    "foreign_net": 5000.0,
    "trust_net": 1200.0,
    "dealer_net": -300.0,
    "institutional_investors_net": 5900.0,
    "margin_balance": 12000.0,
    "short_balance": 3000.0,
    "short_margin_ratio": 0.25,
    "margin_maint_ratio": 1.6805,
    "foreign_holding_pct": 72.5,
    "insti_holding_pct": 80.1,
    "vol_ma5": 23000000.0,
    "vol_ma10": 22000000.0,
    "vol_ma20": 21000000.0,
    "turnover_ma20": 0.0011,
    "foreign_net_5d_avg": 4500.0,
    "foreign_net_10d_avg": 3800.0,
    "foreign_net_15d_avg": 3200.0,
    "foreign_net_20d_avg": 3000.0,
    "foreign_net_30d_avg": 2800.0,
    "trust_net_5d_avg": 1100.0,
    "trust_net_10d_avg": 950.0,
    "trust_net_15d_avg": 800.0,
    "trust_net_20d_avg": 720.0,
    "trust_net_30d_avg": 650.0,
    "rsi_9": 62.5,
    "rsi_14": 58.3,
    "macd": 1.25,
    "macd_signal": 0.98,
    "macd_hist": 0.27,
    "bb_upper": 610.0,
    "bb_middle": 592.0,
    "bb_lower": 574.0,
    "bb_percent_b": 0.75,
    "bb_bandwidth": 6.08,
    "kd_k": 68.5,
    "kd_d": 61.2,
    "ma5": 588.4,
    "ma10": 580.1,
    "ma20": 571.6
  }
]
```

**欄位說明：**

| Field | Type | Description |
|-------|------|-------------|
| `price_limit_up` | bool | 是否漲停（`close` = `limit_up`）。無漲跌停資料時回 `false` |
| `price_limit_down` | bool | 是否跌停（`close` = `limit_down`）。無漲跌停資料時回 `false` |
| `margin_maint_ratio` | number | 融資維持率（`stock_daily_statistics`），比率，照 DB 原值回傳（`1.6805` = 168.05%），無資料時為 `null` |
| `foreign_net_{5,10,15,20,30}d_avg` | number | 外資買賣超的 5／10／15／20／30 日平均（張），負數為賣超 |
| `trust_net_{5,10,15,20,30}d_avg` | number | 投信買賣超的 5／10／15／20／30 日平均（張），負數為賣超 |
| `kd_k` / `kd_d` | number | KD 指標的 K 值／D 值（`stock_daily_indicators`），無資料時為 `null` |
| `ma5` / `ma10` / `ma20` | number | 收盤價的 5／10／20 日均線（`stock_daily_statistics`），無資料時為 `null` |

**部署前置：** `/api/daily/:date` 與 `/api/daily/stock/:symbol` 會查詢 `stock_daily_indicators.kd_k`、`kd_d` 與 `stock_daily_statistics.ma5`、`ma10`、`ma20`、`margin_maint_ratio`（由 TWStockAnalysis 新增）。部署前請先用 `information_schema.columns` 確認 PROD 已有這些欄位，缺任何一個，兩支 daily API 都會回 `500`。

#### `GET /api/daily/stock/:symbol`

**Path Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `symbol` | string | 股票代號 |

**Query Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `limit` | int | `60` | 回傳筆數上限（最大 365） |

**Response (200):**

與 `/api/daily/:date` 相同欄位，但無 `symbol` 和 `name`，多了 `trade_date`：

```json
[
  {
    "trade_date": "2026-03-20",
    "open": 590.0,
    "close": 595.0,
    "high": 598.0,
    "low": 588.0,
    "volume": 25000000,
    "price_limit_up": false,
    "price_limit_down": false,
    "turnover_rate": 0.0012,
    "foreign_net": 5000.0,
    "trust_net": 1200.0,
    "dealer_net": -300.0,
    "institutional_investors_net": 5900.0,
    "margin_balance": 12000.0,
    "short_balance": 3000.0,
    "short_margin_ratio": 0.25,
    "margin_maint_ratio": 1.6805,
    "vol_ma5": 23000000.0,
    "vol_ma10": 22000000.0,
    "vol_ma20": 21000000.0,
    "turnover_ma20": 0.0011,
    "foreign_net_5d_avg": 4500.0,
    "foreign_net_10d_avg": 3800.0,
    "foreign_net_15d_avg": 3200.0,
    "foreign_net_20d_avg": 3000.0,
    "foreign_net_30d_avg": 2800.0,
    "trust_net_5d_avg": 1100.0,
    "trust_net_10d_avg": 950.0,
    "trust_net_15d_avg": 800.0,
    "trust_net_20d_avg": 720.0,
    "trust_net_30d_avg": 650.0,
    "rsi_9": 62.5,
    "rsi_14": 58.3,
    "macd": 1.25,
    "macd_signal": 0.98,
    "macd_hist": 0.27,
    "bb_upper": 610.0,
    "bb_middle": 592.0,
    "bb_lower": 574.0,
    "bb_percent_b": 0.75,
    "bb_bandwidth": 6.08,
    "kd_k": 68.5,
    "kd_d": 61.2,
    "ma5": 588.4,
    "ma10": 580.1,
    "ma20": 571.6
  }
]
```

---

### Alpha Pick

| Method | Path | Description |
|--------|------|-------------|
| GET | `/api/alpha/pick/latest` | 最新選股結果 |
| GET | `/api/alpha/pick/dates` | 列出有選股結果的日期 |
| GET | `/api/alpha/pick/summary` | 選股摘要（出現頻率） |
| GET | `/api/alpha/pick/stock/:symbol` | 個股被選中的歷史紀錄 |
| GET | `/api/alpha/pick/:date` | 指定日期選股結果 |

#### `GET /api/alpha/pick/latest`

**Query Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `mode` | string | `"alpha"` | 模式（`alpha` / `replay`） |

**Response (200):**

```json
{
  "trade_date": "2026-03-20",
  "count": 5,
  "picks": [
    {
      "symbol": "2330",
      "trade_date": "2026-03-20",
      "name": "台積電",
      "close": 595.0,
      "volume": 25000000,
      "rsi_14": 58.3,
      "macd_hist": 0.27,
      "bb_percent_b": 0.75,
      "pick_type": "breakout"
    }
  ]
}
```

**Response (200, 無資料):**

```json
{ "trade_date": null, "picks": [] }
```

#### `GET /api/alpha/pick/dates`

**Query Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `mode` | string | `"alpha"` | 模式（`alpha` / `replay`） |
| `limit` | int | `30` | 回傳筆數上限（最大 365） |

**Response (200):**

```json
["2026-03-20", "2026-03-19", "2026-03-18"]
```

#### `GET /api/alpha/pick/summary`

**Query Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `mode` | string | `"alpha"` | 模式（`alpha` / `replay`） |

**Response (200):**

```json
[
  {
    "symbol": "2330",
    "name": "台積電",
    "pick_count": 12,
    "first_date": "2026-01-15",
    "last_date": "2026-03-20"
  }
]
```

#### `GET /api/alpha/pick/stock/:symbol`

**Path Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `symbol` | string | 股票代號，例如 `2330` |

**Query Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `mode` | string | `"alpha"` | 模式（`alpha` / `replay`） |

**Response (200):**

```json
{
  "symbol": "2330",
  "count": 3,
  "records": [
    {
      "trade_date": "2026-03-20",
      "symbol": "2330",
      "name": "台積電",
      "pick_type": "breakout"
    }
  ]
}
```

#### `GET /api/alpha/pick/:date`

**Path Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `date` | string | 交易日期（ISO 格式 `YYYY-MM-DD`） |

**Query Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `mode` | string | `"alpha"` | 模式（`alpha` / `replay`） |

**Response (200):**

```json
{
  "trade_date": "2026-03-20",
  "count": 5,
  "picks": [
    {
      "symbol": "2330",
      "trade_date": "2026-03-20",
      "name": "台積電",
      "close": 595.0,
      "volume": 25000000,
      "rsi_14": 58.3,
      "macd_hist": 0.27,
      "bb_percent_b": 0.75,
      "pick_type": "breakout"
    }
  ]
}
```

---

### Sell Alerts

| Method | Path | Description |
|--------|------|-------------|
| GET | `/api/alpha/sell/latest` | 最新賣出警示 |
| GET | `/api/alpha/sell/summary` | 賣出摘要（出現頻率） |
| GET | `/api/alpha/sell/stock/:symbol` | 個股被賣出警示的歷史紀錄 |
| GET | `/api/alpha/sell/:date` | 指定日期賣出警示 |

#### `GET /api/alpha/sell/latest`

**Query Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `mode` | string | `"sell"` | 模式 |

**Response (200):**

```json
{
  "trade_date": "2026-03-20",
  "count": 3,
  "sells": [
    {
      "symbol": "2330",
      "trade_date": "2026-03-20",
      "name": "台積電",
      "close": 595.0,
      "volume": 25000000,
      "rsi_14": 78.5,
      "macd_hist": -0.15,
      "bb_percent_b": 0.92
    }
  ]
}
```

**Response (200, 無資料):**

```json
{ "trade_date": null, "sells": [] }
```

#### `GET /api/alpha/sell/summary`

**Query Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `mode` | string | `"sell"` | 模式 |

**Response (200):**

```json
[
  {
    "symbol": "2330",
    "name": "台積電",
    "sell_count": 8,
    "first_date": "2026-01-20",
    "last_date": "2026-03-20"
  }
]
```

#### `GET /api/alpha/sell/stock/:symbol`

**Path Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `symbol` | string | 股票代號，例如 `2330` |

**Query Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `mode` | string | `"sell"` | 模式 |

**Response (200):**

```json
{
  "symbol": "2330",
  "count": 2,
  "records": [
    {
      "trade_date": "2026-03-20",
      "symbol": "2330",
      "name": "台積電"
    }
  ]
}
```

#### `GET /api/alpha/sell/:date`

**Path Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `date` | string | 交易日期（ISO 格式 `YYYY-MM-DD`） |

**Query Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `mode` | string | `"sell"` | 模式 |

**Response (200):**

```json
{
  "trade_date": "2026-03-20",
  "count": 3,
  "sells": [
    {
      "symbol": "2330",
      "trade_date": "2026-03-20",
      "name": "台積電",
      "close": 595.0,
      "volume": 25000000,
      "rsi_14": 78.5,
      "macd_hist": -0.15,
      "bb_percent_b": 0.92
    }
  ]
}
```

---

### Market Daily

| Method | Path | Description |
|--------|------|-------------|
| GET | `/api/market` | 列出大盤歷史資料（DESC by trade_date） |
| GET | `/api/market/dates` | 列出可用大盤交易日 |
| GET | `/api/market/:date` | 取得指定日期大盤資料 |

#### `GET /api/market`

**Query Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `limit` | int | `500` | 回傳筆數上限（最大 1500） |

**Response (200):**

```json
[
  {
    "trade_date": "2026-03-20",
    "taiex_open": 19850.25,
    "taiex_high": 19920.50,
    "taiex_low": 19780.10,
    "taiex_close": 19890.75,
    "total_volume": 285000000000,
    "margin_balance": 285000000000,
    "margin_balance_change": -1500000000,
    "foreign_net": 5800000000,
    "txf_foreign_oi_net": -103182,
    "txf_total_oi_net": -5401,
    "tw_vix_close": 26.18,
    "day_trade_sell_amount_pct": 0.2804,
    "sig_bottom": false,
    "sig_top": true,
    "kd_k": 68.52,
    "kd_d": 61.37,
    "ma5": 19820.4,
    "ma10": 19755.1,
    "ma20": 19640.3,
    "ma60": 19320.8,
    "ma120": 18950.2,
    "ma240": 18420.6
  }
]
```

**Response 欄位（期貨 / VIX / 當沖）：**

| Field | Type | Description |
|-------|------|-------------|
| `txf_foreign_oi_net` | int \| null | 台指期外資未平倉淨口數（口） |
| `txf_total_oi_net` | int \| null | 台指期三大法人合計未平倉淨口數（口） |
| `tw_vix_close` | number \| null | 台指 VIX 收盤 |
| `day_trade_sell_amount_pct` | number \| null | 當沖賣出金額佔比，比率（`0.2804` = 28.04%） |

上述欄位照 DB 原值回傳，資料缺漏時為 `null`。

**Response 欄位（大盤訊號，來自 `market_daily_signal`）：**

| Field | Type | Description |
|-------|------|-------------|
| `sig_bottom` | bool | 底部訊號：`market_daily_signal.sig_bottom` 或 `sig_retail_exit` 任一為 true 即為 `true` |
| `sig_top` | bool | 頭部訊號：`market_daily_signal.sig_top` |

該日沒有訊號資料時兩欄皆為 `false`，不會是 `null`。

**Response 欄位（均線 / KD，來自 `market_daily_indicators`）：**

| Field | Type | Description |
|-------|------|-------------|
| `kd_k` / `kd_d` | number \| null | 加權指數 KD 指標的 K 值／D 值 |
| `ma5` / `ma10` / `ma20` / `ma60` / `ma120` / `ma240` | number \| null | 加權指數收盤價的 5／10／20／60／120／240 日均線（點） |

上述欄位照 DB 原值回傳。以 `market_daily` 為主 LEFT JOIN `market_daily_indicators`，該日沒有指標資料、或資料天數不足以計算（例如資料起始日附近的長天期均線）時為 `null`。

`GET /api/market/:date` 回應格式相同。

**部署前置：** `/api/market` 與 `/api/market/:date` 會查詢 `market_daily` 的 `txf_foreign_oi_net`、`txf_total_oi_net`、`tw_vix_close`、`day_trade_sell_amount_pct`，`market_daily_signal` 表的 `sig_bottom`、`sig_retail_exit`、`sig_top`，以及 `market_daily_indicators` 表的 `kd_k`、`kd_d`、`ma5`、`ma10`、`ma20`、`ma60`、`ma120`、`ma240`（由 TWStockAnalysis 新增）。部署前請先用 `information_schema.columns` 確認 PROD 已有這些表與欄位，缺任何一個，這兩支 API 都會回 `500`。

#### `GET /api/market/dates`

**Query Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `limit` | int | `500` | 回傳筆數上限（最大 1500） |

**Response (200):**

```json
["2026-03-20", "2026-03-19", "2026-03-18"]
```

#### `GET /api/market/:date`

**Path Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `date` | string | 交易日期（ISO 格式 `YYYY-MM-DD`） |

**Response (200):**

```json
{
  "trade_date": "2026-03-20",
  "taiex_open": 19850.25,
  "taiex_high": 19920.50,
  "taiex_low": 19780.10,
  "taiex_close": 19890.75,
  "total_volume": 285000000000,
  "margin_balance": 285000000000,
  "margin_balance_change": -1500000000,
  "foreign_net": 5800000000,
  "txf_foreign_oi_net": -103182,
  "txf_total_oi_net": -5401,
  "tw_vix_close": 26.18,
  "day_trade_sell_amount_pct": 0.2804,
  "sig_bottom": false,
  "sig_top": true,
  "kd_k": 68.52,
  "kd_d": 61.37,
  "ma5": 19820.4,
  "ma10": 19755.1,
  "ma20": 19640.3,
  "ma60": 19320.8,
  "ma120": 18950.2,
  "ma240": 18420.6
}
```

**Response (404):**

```json
{ "error": "not found" }
```

---

### Period — 大戶持股

| Method | Path | Description |
|--------|------|-------------|
| GET | `/api/period/holding/:symbol` | 取得個股集保持股比例歷史（weekly, ASC by trade_date） |

#### `GET /api/period/holding/:symbol`

查詢 `stock_holder_percent` 中指定股票的集保持股比例紀錄（每週一筆），依 `trade_date` 由舊到新排序。

**Path Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `symbol` | string | 股票代號，例如 `2330` |

**Query Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `limit` | int | 全部 | 取最新 N 筆（再以 trade_date 由舊到新呈現）；未提供或非正整數時回傳全部資料 |

**Response (200):**

```json
[
  {
    "symbol": "2330",
    "trade_date": "2026-04-30",
    "name": "台積電",
    "major_ratio": 0.8832,
    "retail_ratio": 0.1168
  }
]
```

找不到資料時回傳空陣列 `[]`。

---

### Favorites — 我的最愛

**一律需要登入**：不論 `JWT_TOKEN_ENABLE` 為何，都必須帶 `Authorization: Bearer <token>`；驗證失敗的回應見[認證](#認證)。

我的最愛分成固定數量的群組（群組一、群組二……），群組數與每組上限依 `users.member_level` 而定；同一檔股票可以放在多個群組。群組可以自訂名稱（存在 `user_favorite_groups`，只存改過名的群組）。

| Method | Path | Description |
|--------|------|-------------|
| GET | `/api/favorites` | 查詢自己所有的群組與群組底下的個股 |
| POST | `/api/favorites/groups/:group_no` | 把一檔股票加入指定群組 |
| PUT | `/api/favorites/groups/:group_no` | 自訂群組名稱 |
| DELETE | `/api/favorites/groups/:group_no/:symbol` | 從指定群組移除一檔股票 |

規則設定在 `user_config` 表的 `FAVORITE_GROUPS`（JSONB，key 為 member_level 字串；`is_og_member` 不影響）。修改規則：

```sql
UPDATE user_config
SET value = '{"0": {"groups": 5, "stocks_per_group": 5}, "1": {"groups": 10, "stocks_per_group": 10}}',
    updated_time = now()
WHERE key = 'FAVORITE_GROUPS';
```

`groups` 必須在 1–99、`stocks_per_group` ≥ 0。找不到設定、找不到該 level 或格式錯誤時，四支 API 都回 `500`。會員等級調降時，超過新群組數的資料與自訂名稱會保留但不顯示；群組內超過上限時照樣列出，但不能再加入。

**資料表（部署新版程式之前先執行）：** 全新環境（例如 production）執行 `db/user_favorites.sql`，可重複執行；已套用群組版 schema 的環境（例如 staging）重跑一次即可加上 `user_favorite_groups`，不會刪資料。套用過舊版（單一清單）的環境改執行**一次** `db/user_favorites_v2_migration.sql`（**會刪除所有我的最愛資料，不可重複執行**；staging 已執行過）。程式已部署但 SQL 還沒執行時，API 會回 `500`。

前端串接方式見 [docs/frontend-favorites-integration.md](docs/frontend-favorites-integration.md)。

#### `GET /api/favorites`

**Response (200):**

```json
{
  "max_groups": 5,
  "max_stocks_per_group": 5,
  "groups": [
    {
      "group_no": 1,
      "name": "群組一",
      "count": 2,
      "items": [
        { "symbol": "2330", "name": "台積電", "created_time": "2026-10-12T09:12:00Z" },
        { "symbol": "2317", "name": "鴻海", "created_time": "2026-10-11T15:00:00Z" }
      ]
    },
    { "group_no": 2, "name": "群組二", "count": 0, "items": [] }
  ]
}
```

- `groups` 固定有 `max_groups` 個，依 `group_no` 由小到大；空的群組 `items` 為 `[]`。
- `name` 為使用者自訂的名稱；沒改過名的群組為預設名稱（群組一、群組二……）。
- 群組內依 `created_time` 由新到舊排序；加入後被停用（`stocks.enabled = false`）的股票仍會列出。

#### `POST /api/favorites/groups/:group_no`

**Path Parameters:** `group_no` — 群組編號（從 1 開始）

**Request Body:**

```json
{ "symbol": "2330" }
```

`symbol` 會先去掉前後空白。只能加入 `stocks.enabled = true` 的股票。

| HTTP | Body | 意義 |
|------|------|------|
| `201` | `{"group_no":1,"symbol":"2330","name":"台積電","created_time":"..."}` | 新增成功 |
| `200` | 同上（既有的那筆） | 這個群組裡本來就有（即使群組已滿） |
| `400` | `{"error":"invalid request"}` | `group_no` 不是 ≥ 1 的整數、body 不是合法的 JSON，或 `symbol` 是空的 |
| `404` | `{"error":"group not found"}` | `group_no` 超過目前等級的群組數 |
| `404` | `{"error":"stock not found"}` | 股票不存在或未啟用 |
| `409` | `{"error":"favorite group full","limit":5}` | 群組已滿 |

#### `PUT /api/favorites/groups/:group_no`

自訂群組名稱；再改一次會取代原本的名稱。

**Path Parameters:** `group_no` — 群組編號（從 1 開始）

**Request Body:**

```json
{ "name": "科技股" }
```

`name` 會先去掉前後空白（包括全形空白），去掉後必須有 1–10 個字元（以 Unicode 字元計，中英文都算 1 個），不能含換行等控制字元。不同群組可以取一樣的名字。沒有還原預設名稱的 API；想改回原名就把名稱設成「群組一」等。

| HTTP | Body | 意義 |
|------|------|------|
| `200` | `{"group_no":1,"name":"科技股"}` | 改名成功（`name` 為去掉空白後的值；名稱跟原本一樣也回 `200`） |
| `400` | `{"error":"invalid request"}` | `group_no` 不是 ≥ 1 的整數、body 不是合法的 JSON、`name` 不是字串，或名稱不符合上述規則 |
| `404` | `{"error":"group not found"}` | `group_no` 超過目前等級的群組數 |

#### `DELETE /api/favorites/groups/:group_no/:symbol`

從指定群組移除一檔股票（其他群組裡的同一檔不受影響）。不論原本是否存在，一律回 `204`（沒有 body）；`group_no` 不是 ≥ 1 的整數回 `400`，超過目前等級的群組數回 `404 {"error":"group not found"}`。

---

### Custom Signals — 自訂訊號

**一律需要登入**：不論 `JWT_TOKEN_ENABLE` 為何，都必須帶 `Authorization: Bearer <token>`；驗證失敗的回應見[認證](#認證)。

使用者針對個股設定多空條件，通知由另一個服務（SignalNotifier）發送，圖上標記由前端用同一套規則畫。每檔股票一筆設定；個股數與每方條件數依 `users.member_level` 而定。

| Method | Path | Description |
|--------|------|-------------|
| GET | `/api/custom-signals` | 查詢自己所有的設定 |
| GET | `/api/custom-signals/:symbol` | 查詢單一股票的設定 |
| PUT | `/api/custom-signals/:symbol` | 建立或覆寫單一股票的設定 |
| DELETE | `/api/custom-signals/:symbol` | 刪除單一股票的設定 |

規則設定在 `user_config` 表的 `CUSTOM_SIGNAL_LIMITS`（JSONB，key 為 member_level 字串，`stocks` ≥ 0、`conditions_per_side` ≥ 1）。修改規則：

```sql
UPDATE user_config
SET value = '{"0": {"stocks": 5, "conditions_per_side": 5}, "1": {"stocks": 20, "conditions_per_side": 10}}'
WHERE key = 'CUSTOM_SIGNAL_LIMITS';
```

**資料表（部署新版程式之前先執行）：** `db/user_custom_signals.sql`（需先套用 `db/user_favorites.sql`，可重複執行），建立 `user_stock_signals`（`PRIMARY KEY (user_id, symbol)`）並寫入 `CUSTOM_SIGNAL_LIMITS` 初始值。SQL 還沒執行時，API 會回 `500`。

前端串接方式與條件格式見 [docs/frontend-custom-signal-integration.md](docs/frontend-custom-signal-integration.md)。

**`active`：** 同一個使用者的全部設定（包括 `enabled = false`）依 `(created_time, symbol)` 由小到大排序，第 i 筆（從 0 開始）`active = i < stocks`。`active = false` 的設定保留但不生效（例如會員降級後）。

#### `GET /api/custom-signals`

**Response (200)：**

```json
{
  "max_stocks": 5,
  "max_conditions_per_side": 5,
  "items": [
    {
      "symbol": "2330",
      "name": "台積電",
      "enabled": true,
      "active": true,
      "conditions": [
        { "id": "a1", "side": "long", "kind": "rsi", "period": 9, "op": "gt", "value": 50 }
      ],
      "created_time": "2026-11-09T09:12:00Z",
      "updated_time": "2026-11-09T09:12:00Z"
    }
  ]
}
```

`items` 依 `created_time ASC, symbol ASC`；`name` 來自 `stocks`（不看 `stocks.enabled`）；沒有設定時 `items` 為 `[]`。

#### `GET /api/custom-signals/:symbol`

**Response (200)：** `{"symbol","enabled","active","conditions","updated_time"}`。沒有設定時回 `{"symbol":"2330","enabled":false,"active":true,"conditions":[],"updated_time":null}`。

| HTTP | Body | 意義 |
|------|------|------|
| `404` | `{"error":"stock not found"}` | 股票不存在或後端未啟用 |

#### `PUT /api/custom-signals/:symbol`

**Request body：** `{"enabled": true, "conditions": [ ... ]}`。`enabled` 必填（boolean）。條件欄位只保留白名單欄位，其餘忽略；格式見前端串接文件 §2。

| HTTP | Body | 意義 |
|------|------|------|
| `200` | 同單檔 GET 的格式 | 建立或覆寫成功（`conditions` 為正規化後的結果） |
| `400` | `{"error":"invalid request"}` | body 不是合法的 JSON、沒有 `enabled`、欄位型別錯誤（例如 `"period":"9"`、`"value":"50"`、`enabled` 不是 boolean）、數字超出範圍（例如 `1e400`），或 body 超過 64 KB |
| `400` | `{"error":"invalid conditions[i].field"}` | 第 i 個條件（從 0 開始）的 `field` 不合法（`id` / `side` / `kind` / `entity` / `period` / `op` / `value` / `cross`） |
| `400` | `{"error":"enabled requires conditions"}` | `enabled = true` 但沒有任何條件 |
| `400` | `{"error":"too many conditions"}` | 多方或空方條件數超過 `conditions_per_side` |
| `404` | `{"error":"stock not found"}` | 股票不存在或後端未啟用 |
| `409` | `{"error":"custom signal limit reached","limit":5}` | 新增一檔會超過 `stocks`（覆寫既有的不受限） |

#### `DELETE /api/custom-signals/:symbol`

刪除單一股票的設定。不論原本是否存在（包括 symbol 不存在或不合法），一律回 `204`（沒有 body）。

所有 endpoint 另有：`401 {"error":"unauthorized"}`（未登入、token 無效，或使用者已不存在）、`401 {"error":"token expired"}`、`500 {"detail":"Internal server error"}`（後端錯誤，例如規則設定有誤）。

---

### Trade Records

| Method | Path | Description |
|--------|------|-------------|
| GET | `/api/trade/trade-records` | 查詢交易紀錄 |

#### `GET /api/trade/trade-records`

**Query Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `from` | string | 90 天前 | 起始日期（`YYYY-MM-DD`） |
| `to` | string | 今天 | 結束日期（`YYYY-MM-DD`） |

**Response (200):**

```json
{
  "count": 2,
  "profit_count": 1,
  "loss_count": 0,
  "avg_performance": 5.0000,
  "win_rate": 1.0000,
  "records": [
    {
      "symbol": "2330",
      "name": "台積電",
      "type": "buy",
      "trade_date": "2026-03-20",
      "price": 595.0,
      "performance": 5.0
    }
  ]
}
```

**Summary fields:**

| Field | Type | Description |
|-------|------|-------------|
| `profit_count` | int | 獲利次數（`performance > 0`） |
| `loss_count` | int | 虧損次數（`performance < 0`） |
| `avg_performance` | float \| null | 平均獲利百分比（四捨五入至小數第四位），無有效資料時為 `null` |
| `win_rate` | float \| null | 勝率（`profit_count / (profit_count + loss_count)`，四捨五入至小數第四位），無交易時為 `null` |

---

## 錯誤回應

所有 API 在伺服器錯誤時回傳：

```json
{ "detail": "Internal server error" }
```

HTTP Status Code: `500`

啟用 JWT 驗證時，驗證失敗回傳 `401`，詳見[認證](#認證)。`/api/favorites/*`、`/api/custom-signals/*` 不論開關一律驗證，驗證失敗同樣回 `401`。

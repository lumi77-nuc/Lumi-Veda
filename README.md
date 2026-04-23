# Shioaji API 研究筆記

> 永豐金證券跨平台交易 API（Sinopac Securities）

## 概述

Shioaji 是永豐金證券提供的 Python 交易 API，是台灣第一個支援 Linux / Mac 跨平台的券商 API，也是第一個整合 AI Coding Agent（Claude Code、Cursor、Copilot）的台灣交易 API。

- **PyPI**: `shioaji`
- **文件**: https://sinotrade.github.io/
- **GitHub**: https://github.com/Sinotrade/Shioaji
- **底層**: C++ 核心 + FPGA 事件驅動架構，效能高

---

## 安裝

```bash
pip install shioaji
# 或
uv add shioaji
# 或 Docker
docker run -it sinotrade/shioaji:latest
```

支援 Python 3.9+（含 3.13、3.14），平台：Windows / macOS / Linux。

---

## 認證與登入

### API Key 方式（v1.0+，推薦）

```python
import shioaji as sj

api = sj.Shioaji()
accounts = api.login("YOUR_API_TOKEN", "YOUR_SECRET_KEY")
```

### 憑證啟用（下單前必做）

```python
api.activate_ca(
    ca_path="path/to/your.pfx",
    ca_passwd="your_password",
    person_id="your_id"
)
```

> Windows 路徑需將 `\` 改為 `/`

---

## 支援商品

| 商品類型 | 存取方式 |
|---------|---------|
| 股票 | `api.Contracts.Stocks["2330"]` |
| 期貨 | `api.Contracts.Futures["TXFB4"]` |
| 選擇權 | `api.Contracts.Options[...]` |
| 盤中零股 | Intraday odd lot orders |
| 組合單 | Combo orders |

---

## 即時行情訂閱

```python
# 訂閱逐筆成交
api.quote.subscribe(
    api.Contracts.Stocks["2330"],
    quote_type="tick"
)

# 訂閱五檔報價
api.quote.subscribe(
    api.Contracts.Stocks["2330"],
    quote_type="bidask"
)
```

回調函式接收串流資料，可整合 pandas / numpy / pytorch 做即時分析。

---

## 下單

```python
contract = api.Contracts.Stocks["2890"]

order = api.Order(
    price=9.6,
    quantity=1,
    action="Buy",        # "Buy" / "Sell"
    price_type="LMT",    # 限價單
    order_type="ROD"     # 當日有效
)

trade = api.place_order(contract, order)
print(trade)
```

### 支援委託類型

- `ROD`：當日有效
- `IOC`：立即成交否則取消
- `FOK`：全部成交否則取消
- 預約單、組合單、盤中零股單

---

## 帳務與部位

```python
# 餘額與可用資金
api.account_balance()

# 持倉查詢
api.list_positions(api.stock_account)

# 損益查詢
api.list_profit_loss(api.stock_account)

# 保證金（期貨）
api.margin(api.futopt_account)
```

---

## 歷史資料

```python
# K 線資料
api.kbars(
    contract=api.Contracts.Stocks["2330"],
    start="2025-01-01",
    end="2025-12-31"
)

# 市場快照
api.snapshots([api.Contracts.Stocks["2330"]])
```

---

## 進階功能

| 功能 | 說明 |
|-----|------|
| 模擬模式 | `sj.Shioaji(simulation=True)` 不實際下單 |
| Non-blocking | 非阻塞下單模式 |
| Quote-binding | 報價綁定觸發模式 |
| Touch price orders | 觸價單 |
| Market scanner | 市場掃描器 |
| Disposition stocks | 處置股追蹤 |

---

## 資源連結

- [快速上手指南](https://sinotrade.github.io/quickstart/)
- [完整 API 文件](https://sinotrade.github.io/)
- [Release Notes](https://sinotrade.github.io/release/)
- [Q&A](https://sinotrade.github.io/qa/)
- [GitHub](https://github.com/Sinotrade/Shioaji)
- [PyPI](https://pypi.org/project/shioaji/)

---

*研究日期：2026-04-23*

# Trades

Complete history of all executed trades.

---

## Trades View

Navigate to **Portfolio** > **Trades**.

### Trade Table

| # | Date | Symbol | Side | Entry | Exit | Qty | P&L | P&L % |
|---|------|--------|------|-------|------|-----|-----|-------|
| 1 | 15-Jan | RELIANCE | Long | 2850 | 2920 | 10 | +₹700 | +2.5% |
| 2 | 16-Jan | TCS | Long | 3520 | 3480 | 5 | -₹200 | -1.1% |
| 3 | 17-Jan | INFY | Long | 1450 | 1495 | 8 | +₹360 | +3.1% |

---

## Trade Details

Click any trade for complete details:

```
Trade Details - #1
═══════════════════════════════════════

Symbol:         RELIANCE
Strategy:       SMA RSI Crossover
Side:           Long

Entry
──────────────────────
Date:           15-Jan-2025 10:45:32
Price:          ₹2,850.00
Quantity:       10
Value:          ₹28,500.00

Exit
──────────────────────
Date:           15-Jan-2025 14:32:18
Price:          ₹2,920.00
Quantity:       10
Value:          ₹29,200.00

Result
──────────────────────
Gross P&L:      +₹700.00
Commission:     -₹25.00
Net P&L:        +₹675.00
Return:         +2.37%
Duration:       3h 47m
```

---

## Trade Statistics

### Summary Stats

```
Trade Statistics (Last 30 Days)
═══════════════════════════════════════

Total Trades:    45
Winning:         28 (62%)
Losing:          17 (38%)

Gross Profit:    +₹12,500
Gross Loss:      -₹5,800
Net P&L:         +₹6,700

Avg Win:         +₹446
Avg Loss:        -₹341
Profit Factor:   2.16

Best Trade:      +₹1,250 (RELIANCE)
Worst Trade:     -₹680 (TCS)
```

---

## Trade Analysis

### By Symbol

| Symbol | Trades | Win Rate | Net P&L |
|--------|--------|----------|---------|
| RELIANCE | 15 | 73% | +₹3,200 |
| TCS | 12 | 50% | +₹800 |
| INFY | 10 | 60% | +₹1,500 |
| HDFCBANK | 8 | 62% | +₹1,200 |

### By Strategy

| Strategy | Trades | Win Rate | Net P&L |
|----------|--------|----------|---------|
| SMA RSI | 30 | 63% | +₹4,500 |
| MA Cross | 15 | 53% | +₹2,200 |

### By Day of Week

| Day | Trades | Win Rate | Net P&L |
|-----|--------|----------|---------|
| Monday | 8 | 75% | +₹1,800 |
| Tuesday | 10 | 60% | +₹1,200 |
| Wednesday | 9 | 55% | +₹800 |
| Thursday | 11 | 64% | +₹1,500 |
| Friday | 7 | 57% | +₹1,400 |

---

## Filtering Trades

### Status
- All Trades
- Open Trades
- Closed Trades

### Outcome
- Winners Only
- Losers Only

### Date Range
- Today
- This Week
- This Month
- Custom Range

### Strategy
- All Strategies
- Specific subscription

---

## Export Trades

Export trade data for tax or analysis:

1. Apply desired filters
2. Click **Export**
3. Choose format:
   - CSV (spreadsheet)
   - PDF (report)
4. Download file

### Export Fields

CSV includes:
- Trade ID
- Symbol, Exchange
- Entry/Exit dates and prices
- Quantity
- P&L (gross and net)
- Commission
- Strategy name

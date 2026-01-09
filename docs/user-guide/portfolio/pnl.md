# P&L Tracking

Detailed profit and loss analysis for your portfolio.

---

## P&L Overview

### Current P&L

```
P&L Summary
═══════════════════════════════════════

Today's P&L
──────────────────────
Realized:       +₹1,500
Unrealized:     +₹750
Total:          +₹2,250 (+1.5%)

This Month
──────────────────────
Realized:       +₹12,500
Unrealized:     +₹750
Total:          +₹13,250 (+8.8%)

All Time
──────────────────────
Realized:       +₹45,000
Unrealized:     +₹750
Total:          +₹45,750 (+30.5%)
```

---

## Understanding P&L Types

### Realized P&L

Profit/loss from closed trades.

```
Realized = Exit Value - Entry Value - Commissions
```

### Unrealized P&L

Paper profit/loss from open positions.

```
Unrealized = Current Value - Entry Value
```

### Total P&L

```
Total P&L = Realized + Unrealized
```

---

## P&L Charts

### Equity Curve

Your portfolio value over time:

```
Value (₹)
│
│                                    ╭──●
│                              ╭────╯
│                        ╭────╯
│                  ╭────╯
│            ╭────╯
│      ╭────╯
│ ────╯
└────────────────────────────────────────▶ Time
```

### Daily P&L

```
P&L (₹)
│
│     █         █
│     █    █    █         █
│  █  █    █    █    █    █
│──█──█────█────█────█────█────
│          █              █
│                    █
└────────────────────────────────▶ Day
```

---

## P&L Breakdown

### By Strategy

| Strategy | Realized | Unrealized | Total | ROI |
|----------|----------|------------|-------|-----|
| SMA RSI | +₹8,500 | +₹500 | +₹9,000 | +12% |
| MA Cross | +₹4,000 | +₹250 | +₹4,250 | +8.5% |
| **Total** | **+₹12,500** | **+₹750** | **+₹13,250** | **+10.6%** |

### By Symbol

| Symbol | Trades | Realized | Win Rate |
|--------|--------|----------|----------|
| RELIANCE | 15 | +₹5,200 | 73% |
| TCS | 12 | +₹2,100 | 58% |
| INFY | 10 | +₹3,000 | 70% |
| HDFCBANK | 8 | +₹2,200 | 62% |

### By Time Period

| Period | P&L | Return |
|--------|-----|--------|
| Today | +₹2,250 | +1.5% |
| This Week | +₹5,500 | +3.7% |
| This Month | +₹13,250 | +8.8% |
| Last 3 Months | +₹28,000 | +18.7% |
| YTD | +₹45,750 | +30.5% |

---

## Commission Tracking

### Commission Summary

```
Commission Summary (This Month)
═══════════════════════════════════════

Brokerage:      ₹850
STT:            ₹320
Exchange:       ₹125
GST:            ₹180
──────────────────────
Total:          ₹1,475
```

### Impact on Returns

```
Gross P&L:      +₹14,725
Commissions:    -₹1,475
Net P&L:        +₹13,250

Commission as % of Gross: 10%
```

---

## Tax Considerations

!!! info "Tax Information"
    This section is for informational purposes. Consult a tax professional for advice.

### Taxable Events

- Short-term capital gains (STCG): 15%
- Securities Transaction Tax (STT): Already paid

### Tax Report

Generate tax report:

1. Go to **Reports** > **Tax Report**
2. Select financial year
3. Download report

---

## Setting P&L Targets

### Daily Target

Set daily profit targets:

```
Daily Target: ₹2,000

Today's Progress
━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 112%
Current: ₹2,250
```

### Monthly Target

```
Monthly Target: ₹15,000

This Month's Progress
━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 88%
Current: ₹13,250
```

---

## Alerts

Configure P&L alerts:

| Alert Type | Trigger | Action |
|------------|---------|--------|
| Daily Loss | -₹3,000 | Email + SMS |
| Daily Profit | +₹5,000 | Email |
| Drawdown | -10% | Email + SMS |

---

## Related Topics

- [Positions](positions.md)
- [Trades](trades.md)
- [Reports](../reports/index.md)

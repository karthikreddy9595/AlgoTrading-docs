# Positions

View and manage your open positions.

---

## Positions View

Navigate to **Portfolio** > **Positions**.

### Position Table

| Symbol | Strategy | Side | Qty | Entry | Current | P&L | P&L % |
|--------|----------|------|-----|-------|---------|-----|-------|
| RELIANCE | SMA RSI | Long | 10 | 2850.00 | 2875.50 | +₹255 | +0.9% |
| TCS | SMA RSI | Long | 5 | 3520.00 | 3505.00 | -₹75 | -0.4% |
| INFY | MA Cross | Long | 8 | 1450.00 | 1468.00 | +₹144 | +1.2% |

### Position Details

Click any position to see:

```
Position Details - RELIANCE
═══════════════════════════════════════

Strategy:        SMA RSI Crossover
Opened:          10:45:32, 15-Jan-2025
Duration:        3h 15m

Entry Price:     ₹2,850.00
Current Price:   ₹2,875.50
Quantity:        10

Unrealized P&L:  +₹255.00 (+0.9%)
Stop Loss:       ₹2,793.00 (-2%)
Target:          ₹2,964.00 (+4%)
```

---

## Managing Positions

### Close Position Manually

1. Click **Close** on the position
2. Select order type:
   - Market (immediate)
   - Limit (specify price)
3. Confirm the action

!!! warning "Strategy Impact"
    Manually closing a position may affect strategy logic. The strategy may re-enter based on signals.

### Modify Stop Loss

1. Click **Edit** on position
2. Adjust stop loss price
3. Save changes

---

## Position Filters

Filter positions by:

- **Strategy** - Show specific strategy
- **Symbol** - Search by symbol
- **Side** - Long/Short
- **P&L Status** - Profit/Loss

---

## Aggregated View

View positions grouped by:

### By Symbol
```
RELIANCE
├── SMA RSI: 10 qty, +₹255
└── MA Cross: 5 qty, +₹180
    Total: 15 qty, +₹435
```

### By Strategy
```
SMA RSI Crossover
├── RELIANCE: +₹255
├── TCS: -₹75
└── INFY: +₹144
    Total: +₹324
```

---

## Risk Indicators

| Indicator | Meaning |
|-----------|---------|
| 🟢 | Position within normal parameters |
| 🟡 | Approaching stop loss |
| 🔴 | At or beyond stop loss |

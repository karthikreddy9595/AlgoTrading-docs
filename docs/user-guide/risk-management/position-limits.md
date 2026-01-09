# Position Limits

Control the size and number of your positions.

---

## Types of Position Limits

### Maximum Positions

Maximum number of concurrent open positions.

```
Max Positions: 5

Current Positions: 3
└── RELIANCE (Long)
└── TCS (Long)
└── INFY (Long)

Available Slots: 2
```

### Position Sizing

Maximum capital per single position.

```
Total Capital:      ₹1,00,000
Max Position Size:  20% (₹20,000)
```

---

## Why Limit Positions?

### Diversification

Multiple smaller positions reduce single-stock risk.

### Capital Management

Prevents over-concentration in one trade.

### Risk Control

Limits exposure to any single position going wrong.

---

## Configuration

### Max Positions

| Setting | Effect |
|---------|--------|
| 1 | One position at a time |
| 3-5 | Moderate diversification |
| 10+ | High diversification |

### Position Size Limit

| Setting | Effect |
|---------|--------|
| 10% | Very diversified |
| 20% | Standard |
| 50% | Concentrated |

---

## How Limits Affect Trading

### When Limit Reached

```
Strategy Signal: BUY TCS
Current Positions: 5/5
Result: Signal BLOCKED
Reason: Max positions reached
```

The strategy will wait for an exit before entering new positions.

---

## Best Practices

### For Beginners

```
Max Positions: 3
Position Size: 20%
```

Lower positions = easier to monitor.

### For Experienced Traders

```
Max Positions: 5-10
Position Size: 10-15%
```

More positions = more diversification.

---

## Related Topics

- [Stop Loss](stop-loss.md)
- [Drawdown Limits](drawdown-limits.md)

# Stop Loss

Per-trade stop loss protection.

---

## What is Stop Loss?

A stop loss automatically exits a position when price moves against you by a specified amount.

```
Entry Price:     ₹2,850
Stop Loss (2%):  ₹2,793
Max Loss:        ₹57 per share
```

---

## Setting Stop Loss

### Per-Trade Stop Loss %

Set maximum loss allowed per trade:

| Setting | Stop Price (Entry ₹2,850) |
|---------|---------------------------|
| 1% | ₹2,821.50 |
| 2% | ₹2,793.00 |
| 3% | ₹2,764.50 |
| 5% | ₹2,707.50 |

### Configuration

1. Set during subscription
2. Applies to all trades by strategy
3. Strategy may use tighter SL

---

## How It Works

### Order Placement

When position opens:

```
1. Entry Order: BUY 10 RELIANCE @ ₹2,850
2. SL Order: SELL 10 RELIANCE @ ₹2,793 (Stop)
```

### Execution

```
Price hits ₹2,793
→ Stop order triggers
→ Market sell order placed
→ Position closed
→ Loss limited to ~2%
```

---

## Stop Loss Types

### Fixed Percentage

Stop at fixed % below entry.

```
Entry: ₹2,850
SL: ₹2,793 (2% below)
```

### Strategy-Defined

Strategy calculates optimal SL based on:

- Volatility
- Support levels
- Technical indicators

---

## Best Practices

### Choosing SL %

| Factor | Tighter SL | Wider SL |
|--------|------------|----------|
| Volatility | More whipsaws | More room |
| Win Rate | Lower | Higher |
| Risk per trade | Lower | Higher |
| Trade frequency | More trades | Fewer trades |

### Recommended Settings

| Strategy Type | Stop Loss |
|---------------|-----------|
| Scalping | 0.5-1% |
| Intraday | 1-2% |
| Swing | 2-5% |
| Positional | 5-10% |

---

## Slippage

In volatile markets, actual exit may differ from stop price:

```
Stop Price:      ₹2,793
Actual Fill:     ₹2,790
Slippage:        ₹3 (0.1%)
```

!!! tip "Account for Slippage"
    Set stops slightly tighter to account for potential slippage.

---

## Related Topics

- [Drawdown Limits](drawdown-limits.md)
- [Position Limits](position-limits.md)

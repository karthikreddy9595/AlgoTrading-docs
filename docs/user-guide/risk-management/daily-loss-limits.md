# Daily Loss Limits

Cap your losses on any single trading day.

---

## Purpose

Daily loss limits prevent catastrophic single-day losses by:

- Stopping trading after a bad day
- Allowing time to reset mentally
- Preserving capital for tomorrow

---

## Setting Daily Loss Limits

Set as absolute amount or percentage:

| Setting Type | Example |
|--------------|---------|
| **Absolute** | ₹5,000 per day |
| **Percentage** | 3% of capital |

### Configuration

```
Capital Allocated:    ₹1,00,000
Daily Loss Limit:     ₹3,000 (3%)
```

---

## How It Works

### Daily Tracking

```
Today's P&L Tracking
═══════════════════════════════════════

Daily Limit:     ₹3,000
Current P&L:     -₹1,800
Remaining:       ₹1,200

Status:          ████████████░░░░░░░░ 60%
```

### Reset Time

Daily loss counter resets at:

- **3:30 PM IST** - End of equity market
- Or configurable time

---

## Trigger Behavior

### At 100% Limit

When daily loss limit is reached:

1. Strategy pauses
2. No new positions opened
3. Existing positions monitored
4. Notification sent

### What's NOT Stopped

- Existing stop loss orders
- Position exit signals
- Manual interventions

---

## Best Practices

### Setting the Right Limit

Consider:

- Your risk tolerance
- Strategy's typical daily volatility
- Number of trades per day

### Recommended Limits

| Strategy Type | Daily Limit |
|---------------|-------------|
| Low frequency | 2-3% |
| Medium frequency | 3-5% |
| High frequency | 5-8% |

---

## After Hitting Limit

1. **Don't panic** - The limit protected you
2. **Review trades** - What went wrong?
3. **Wait for tomorrow** - Fresh start
4. **Adjust if needed** - Too tight? Too loose?

---

## Related Topics

- [Drawdown Limits](drawdown-limits.md)
- [Stop Loss](stop-loss.md)

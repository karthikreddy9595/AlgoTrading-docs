# Drawdown Limits

Protect your capital from excessive losses.

---

## What is Drawdown?

Drawdown measures the decline from your peak equity to the current value.

```
Drawdown % = (Peak - Current) / Peak × 100
```

### Example

```
Peak Capital:    ₹1,00,000
Current Capital: ₹92,000
Drawdown:        ₹8,000 (8%)
```

---

## Setting Drawdown Limits

### During Subscription

1. Subscribe to strategy
2. Set **Max Drawdown %**
3. Confirm subscription

### Modifying Limits

1. Stop the strategy
2. Go to subscription settings
3. Adjust max drawdown
4. Restart strategy

---

## How It Works

### Monitoring

The system continuously tracks:

```
Peak Equity:     ₹1,05,000
Current Equity:  ₹98,500
Current DD:      -₹6,500 (-6.2%)
Max DD Setting:  10%
Status:          ████████░░ 62% of limit
```

### Trigger Actions

| Threshold | Action |
|-----------|--------|
| 50% of limit | Warning notification |
| 80% of limit | Alert notification |
| 100% of limit | Strategy paused + SMS |

---

## Kill Switch

When drawdown limit is reached:

1. **Strategy Pauses** - No new orders
2. **Positions Remain** - Not auto-closed
3. **Notification Sent** - Email + SMS
4. **Manual Review** - You decide next steps

### Reactivating After Kill Switch

1. Review the situation
2. Decide: close positions or hold
3. Adjust risk limits if needed
4. Click **Resume** to restart

!!! warning "Don't Rush"
    Take time to understand why the limit was hit before resuming.

---

## Recommended Settings

| Profile | Max Drawdown | Suitable For |
|---------|--------------|--------------|
| Conservative | 5-8% | Risk-averse |
| Moderate | 10-15% | Most traders |
| Aggressive | 15-25% | High risk tolerance |

---

## Drawdown Recovery

The math of recovery:

| Drawdown | Gain Needed to Recover |
|----------|------------------------|
| 10% | 11.1% |
| 20% | 25.0% |
| 30% | 42.9% |
| 50% | 100.0% |

!!! tip "Lesson"
    Smaller drawdowns are much easier to recover from. Conservative limits save you in the long run.

---

## Related Topics

- [Daily Loss Limits](daily-loss-limits.md)
- [Stop Loss](stop-loss.md)

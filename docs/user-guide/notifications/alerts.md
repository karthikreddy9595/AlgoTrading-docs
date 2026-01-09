# Alerts

Configure custom alerts for important events.

---

## Alert Types

### P&L Alerts

| Alert | Trigger |
|-------|---------|
| Daily Profit | P&L exceeds ₹X |
| Daily Loss | P&L below -₹X |
| Drawdown | Drawdown exceeds X% |

### Price Alerts

Set alerts for specific prices:

- Symbol reaches price
- Symbol crosses above/below

### Strategy Alerts

- Strategy error
- No signals for X hours
- Unusual activity

---

## Creating Alerts

1. Go to **Settings** > **Alerts**
2. Click **New Alert**
3. Configure trigger
4. Set notification method
5. Save alert

### Example

```
Alert: Daily Loss Warning
Trigger: Daily P&L < -₹2,000
Channel: Email + SMS
```

---

## Active Alerts

View and manage your alerts:

| Alert | Status | Triggered |
|-------|--------|-----------|
| Daily Loss > ₹3K | Active | Never |
| RELIANCE < ₹2,800 | Active | 2 times |
| Strategy Error | Active | Never |

---

## Best Practices

- Set meaningful thresholds
- Don't over-alert (notification fatigue)
- Test alerts work correctly
- Review and update regularly

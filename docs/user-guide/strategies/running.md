# Running Strategies

Learn how to start, stop, pause, and manage your trading strategies.

---

## Strategy States

| State | Description | Actions Available |
|-------|-------------|-------------------|
| **Stopped** | Not running | Start, Edit, Delete |
| **Starting** | Initializing | Wait |
| **Running** | Active trading | Pause, Stop |
| **Paused** | Temporarily halted | Resume, Stop |
| **Error** | Issue occurred | View Error, Restart |

---

## Starting a Strategy

### Prerequisites

- [x] Subscription created
- [x] Broker connected (for live trading)
- [x] Market hours (for live trading)
- [x] Risk limits configured

### Steps

1. Go to **My Subscriptions**
2. Find your subscription
3. Click **Start**
4. Confirm the action

### What Happens

1. Strategy loads and initializes
2. Connects to market data stream
3. Begins monitoring for signals
4. Status changes to "Running"

```mermaid
sequenceDiagram
    participant U as User
    participant A as AlgoTrading
    participant M as Market Data
    participant B as Broker

    U->>A: Click Start
    A->>A: Initialize Strategy
    A->>M: Subscribe to Data
    M-->>A: Real-time Quotes
    A->>A: Analyze Signals
    A->>B: Place Order (if signal)
    B-->>A: Order Confirmation
    A-->>U: Status Update
```

---

## Stopping a Strategy

### When to Stop

- End of trading day
- Strategy underperforming
- Need to modify settings
- Taking a break from trading

### Steps

1. Go to **My Subscriptions**
2. Click **Stop** on the subscription
3. Confirm the action

### What Happens

1. Strategy stops generating new signals
2. **Open positions remain open**
3. Status changes to "Stopped"

!!! warning "Open Positions"
    Stopping a strategy does NOT close open positions. Manage them manually or wait for exit signals.

---

## Pausing a Strategy

### When to Pause

- Temporary market volatility
- News events
- Brief break during the day
- Investigating an issue

### Steps

1. Click **Pause** on running strategy
2. Strategy immediately stops new signals
3. Existing positions maintained

### Resuming

1. Click **Resume** on paused strategy
2. Strategy continues from where it left off
3. All state preserved

---

## Monitoring Running Strategies

### Real-Time Status

The dashboard shows:

```
┌────────────────────────────────────────────────┐
│ SMA RSI Crossover                              │
│ ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ │
│ Status: 🟢 Running                             │
│ Uptime: 3h 45m                                 │
│ Signals Today: 5                               │
│ Orders Executed: 3                             │
│ Open Positions: 2                              │
│ Today's P&L: +₹1,250                           │
└────────────────────────────────────────────────┘
```

### Activity Log

View recent strategy actions:

```
10:45:32  Signal: BUY RELIANCE @ 2850.00
10:45:33  Order Placed: BUY 10 RELIANCE MARKET
10:45:35  Order Filled: 10 @ 2850.50
10:45:35  Position Opened: RELIANCE (Long)
11:23:15  Signal: EXIT_LONG RELIANCE @ 2875.00
11:23:16  Order Placed: SELL 10 RELIANCE MARKET
11:23:18  Order Filled: 10 @ 2874.80
11:23:18  Trade Closed: +₹243.00 (+0.85%)
```

---

## Handling Errors

### Common Errors

| Error | Cause | Solution |
|-------|-------|----------|
| Connection Lost | Broker disconnected | Reconnect broker |
| Order Rejected | Insufficient margin | Add funds |
| Data Error | Market data issue | Wait or restart |
| Risk Limit Hit | Exceeded limits | Review positions |

### Error Recovery

1. **View Error Details**
   - Click on the error notification
   - Read the error message

2. **Fix the Issue**
   - Reconnect broker if needed
   - Add margin if required
   - Adjust risk limits if appropriate

3. **Restart Strategy**
   - Click **Restart** after fixing
   - Strategy resumes from current state

---

## Scheduled Trading

### Trading Hours

Configure when your strategy trades:

| Setting | Default |
|---------|---------|
| Start Time | 09:15 AM |
| End Time | 03:15 PM |
| Active Days | Mon-Fri |

### Auto Start/Stop

Enable automatic:

- **Auto Start**: Strategy starts at configured time
- **Auto Stop**: Strategy stops at configured time
- **Weekend Stop**: Automatically stops on weekends

---

## Multiple Strategies

### Running Simultaneously

You can run multiple strategies at once:

- Each has independent capital
- Each has separate risk limits
- No interference between strategies

### Capital Allocation

Ensure total allocated capital doesn't exceed your available funds:

```
Available Capital: ₹2,00,000

Strategy A: ₹75,000
Strategy B: ₹75,000
Strategy C: ₹50,000
───────────────────
Total Allocated: ₹2,00,000 ✓
```

---

## Best Practices

!!! tip "Daily Routine"
    1. **Morning**: Connect broker, verify connection
    2. **9:15 AM**: Start strategies
    3. **During Day**: Monitor occasionally
    4. **3:15 PM**: Review daily performance
    5. **Evening**: Analyze trades, adjust if needed

!!! warning "Avoid"
    - Starting strategies late in the day
    - Running without proper risk limits
    - Ignoring error notifications
    - Over-monitoring (trust the system)

---

## Related Topics

- [Monitoring Strategies](monitoring.md)
- [Risk Management](../risk-management/index.md)
- [Portfolio Management](../portfolio/index.md)

# Subscribing to a Strategy

Learn how to subscribe to a trading strategy with your preferred settings.

---

## Prerequisites

Before subscribing:

- [x] AlgoTrading account created
- [x] Broker connected (for live trading)
- [x] Strategy reviewed and backtested
- [x] Sufficient capital available

---

## Subscription Process

### Step 1: Select Strategy

1. Navigate to **Strategies**
2. Click on the strategy you want
3. Click **Subscribe**

### Step 2: Configure Subscription

Fill in the subscription form:

#### Capital Settings

| Field | Description | Example |
|-------|-------------|---------|
| **Capital Allocated** | Amount to trade with | ₹50,000 |
| **Paper Trading** | Use simulated trading | Yes/No |

!!! tip "Start with Paper"
    Always start with paper trading to understand the strategy before committing real capital.

#### Risk Settings

| Field | Description | Recommended |
|-------|-------------|-------------|
| **Max Drawdown %** | Maximum allowed loss from peak | 10% |
| **Daily Loss Limit** | Max loss per day (₹) | 5% of capital |
| **Per-Trade SL %** | Stop loss per trade | 2% |
| **Max Positions** | Concurrent positions | 3-5 |

#### Symbol Selection

Select which symbols to trade:

- [x] NSE:RELIANCE
- [x] NSE:TCS
- [x] NSE:INFY
- [ ] NSE:HDFCBANK
- [ ] NSE:SBIN

!!! info "Symbol Limits"
    Most strategies have a maximum number of symbols you can select. More symbols mean more diversification but require more capital.

#### Trading Schedule

Configure when the strategy trades:

| Setting | Options |
|---------|---------|
| **Start Time** | 09:15 AM (market open) |
| **End Time** | 03:15 PM (before close) |
| **Active Days** | Mon-Fri |

### Step 3: Review & Confirm

Review your subscription settings:

```
Strategy:        SMA RSI Crossover
Capital:         ₹50,000
Mode:            Paper Trading
Max Drawdown:    10% (₹5,000)
Daily Loss:      ₹2,500
Per-Trade SL:    2%
Max Positions:   5
Symbols:         3 selected
Schedule:        Mon-Fri, 09:15-15:15
```

Click **Confirm Subscription** to proceed.

---

## Subscription Costs

### Free Tier

- 1 strategy subscription
- Paper trading only
- Basic analytics

### Premium Tier

- Unlimited strategies
- Live + paper trading
- Advanced analytics
- Priority support

---

## After Subscribing

Your subscription is created but **not started** automatically.

To begin trading:

1. Go to **My Subscriptions**
2. Find your subscription
3. Click **Start**

[:octicons-arrow-right-24: Running Strategies](running.md)

---

## Modifying Subscription

### Editable Settings

You can modify these while the strategy is stopped:

- Risk limits (drawdown, daily loss, stop loss)
- Symbol selection
- Trading schedule
- Capital allocated

### Non-Editable Settings

These require unsubscribing and resubscribing:

- Strategy itself
- Paper/Live mode (create new subscription)

### To Modify:

1. **Stop** the strategy if running
2. Go to subscription **Settings**
3. Make changes
4. Click **Save**
5. **Restart** the strategy

---

## Unsubscribing

To unsubscribe from a strategy:

1. **Stop** the strategy
2. Close any open positions
3. Go to subscription **Settings**
4. Click **Unsubscribe**
5. Confirm the action

!!! warning "Open Positions"
    Unsubscribing does not automatically close positions. Close them manually before unsubscribing.

---

## Common Questions

??? question "Can I change capital after subscribing?"
    Yes, stop the strategy first, then modify capital in settings.

??? question "What happens if I exceed risk limits?"
    The strategy automatically pauses and you receive a notification.

??? question "Can I run the same strategy with different settings?"
    Yes, create multiple subscriptions with different configurations.

??? question "What's the difference between paper and live trading?"
    Paper trading uses simulated money; live trading uses real money through your broker.

---

## Next Steps

[:octicons-arrow-right-24: Configure Parameters](configuring.md)

[:octicons-arrow-right-24: Start Trading](running.md)

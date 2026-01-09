# From Backtest to Live Trading

Subscribe to a strategy directly from your backtest results.

---

## When to Go Live

### Checklist

Before transitioning to live trading:

- [x] **Backtest Results**: Satisfactory performance
- [x] **Multiple Tests**: Tested on different periods
- [x] **Optimization**: Parameters validated
- [x] **Risk Understanding**: Know the max drawdown
- [x] **Capital Ready**: Sufficient funds allocated
- [x] **Broker Connected**: Active broker connection

---

## Subscribe from Backtest

### Step 1: Review Backtest

From your backtest results page:

```
Backtest Summary
═══════════════════════════════════════
Strategy:     SMA RSI Crossover
Symbol:       RELIANCE
Period:       Jan 2024 - Dec 2024

Total Return: +15.5%
Max Drawdown: -8.2%
Sharpe Ratio: 1.85
Win Rate:     62%
═══════════════════════════════════════
```

### Step 2: Click Subscribe

Click the **Subscribe** button on the backtest results page.

### Step 3: Review Pre-filled Settings

Your settings are pre-filled from the backtest:

```
Capital Allocation
──────────────────────────────────
Capital:          ₹1,00,000  (from backtest)
Trading Mode:     Paper Trading ○  Live Trading ○

Parameters (from optimization)
──────────────────────────────────
fast_ma_period:   10
slow_ma_period:   35
rsi_period:       14
stop_loss_percent: 1.5

Risk Limits
──────────────────────────────────
Max Drawdown:     10%
Daily Loss Limit: ₹5,000
Per-Trade SL:     1.5%
Max Positions:    5
```

### Step 4: Choose Trading Mode

!!! tip "Recommendation"
    Always start with paper trading, even with good backtest results.

| Mode | Description | When to Use |
|------|-------------|-------------|
| **Paper** | Simulated | First 2-4 weeks |
| **Live** | Real money | After paper validation |

### Step 5: Confirm Subscription

Review and click **Confirm Subscription**.

---

## Paper Trading Phase

### Why Paper Trade First?

1. **Validate Execution** - Ensure orders execute as expected
2. **Test Real-Time** - Verify strategy works with live data
3. **Learn the Flow** - Understand notifications and monitoring
4. **Build Confidence** - Gain trust before risking capital

### Recommended Duration

| Strategy Type | Paper Period |
|---------------|--------------|
| Intraday | 1-2 weeks |
| Swing | 2-4 weeks |
| Positional | 4-8 weeks |

### What to Monitor

- Order execution accuracy
- Signal timing
- Slippage differences
- Risk limit behavior

---

## Transition to Live

### When Ready

You're ready for live trading when:

- ✅ Paper results match backtest expectations
- ✅ No execution issues
- ✅ Comfortable with the strategy behavior
- ✅ Risk limits working correctly
- ✅ Notifications set up properly

### How to Switch

1. Go to **My Subscriptions**
2. Stop the paper trading subscription
3. Create a new subscription with **Live Trading** mode
4. Use the same parameters

Or:

1. Click **Upgrade to Live** on subscription settings
2. Confirm the switch
3. Broker connection required

---

## Live Trading Setup

### Pre-Live Checklist

- [ ] Broker connected and authenticated
- [ ] Sufficient margin available
- [ ] Risk limits configured appropriately
- [ ] Notifications enabled
- [ ] Emergency contacts set

### Starting Live

```
⚠️ Live Trading Warning
═══════════════════════════════════════

You are about to start LIVE trading.
Real money will be used for trades.

Strategy:     SMA RSI Crossover
Capital:      ₹1,00,000
Max Drawdown: ₹10,000

○ I understand the risks involved
○ I have verified my broker connection
○ I have set appropriate risk limits

[Cancel]  [Start Live Trading]
```

---

## Managing Expectations

### Backtest vs Live Differences

| Factor | Backtest | Live |
|--------|----------|------|
| Slippage | Estimated | Actual (may be higher) |
| Execution | Perfect | May have delays |
| Fills | Guaranteed | May be partial |
| Data | Historical | Real-time |
| Emotions | None | Present |

### Realistic Expectations

- Live returns typically 70-80% of backtest
- Higher slippage in volatile markets
- Some signals may not fill
- Drawdowns feel worse in real-time

---

## Monitoring Live Strategy

### Daily Routine

**Morning (Before Market)**
1. Check broker connection
2. Verify strategy is running
3. Review pre-market news

**During Market**
1. Occasional monitoring
2. Check for notifications
3. Don't interfere unless necessary

**Evening (After Market)**
1. Review day's trades
2. Check P&L
3. Analyze any issues

---

## If Things Go Wrong

### Stop the Strategy

If unexpected behavior occurs:

1. Click **Stop** immediately
2. Review open positions
3. Decide on manual exit or hold
4. Investigate the issue

### Risk Limits Save You

Your configured risk limits automatically:

- Pause strategy at max drawdown
- Stop at daily loss limit
- Enforce per-trade stop loss

---

## Related Topics

- [Running Strategies](../strategies/running.md)
- [Monitoring](../strategies/monitoring.md)
- [Risk Management](../risk-management/index.md)

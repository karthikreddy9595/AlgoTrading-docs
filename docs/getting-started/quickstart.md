# Quick Start

Get up and running with AlgoTrading in under 10 minutes. This tutorial will walk you through your first strategy subscription.

---

## Step 1: Create Your Account

1. Navigate to the AlgoTrading application
2. Click **Register** on the login page
3. Fill in your details:
   - Full Name
   - Email Address
   - Phone Number
   - Password (minimum 8 characters)
4. Click **Create Account**
5. Verify your email address

!!! tip "Google Sign-In"
    You can also register using your Google account for faster setup.

---

## Step 2: Connect Your Broker

To trade (even paper trading), you need to connect a broker account.

1. Go to **Dashboard** > **Broker Connection**
2. Click **Connect Fyers**
3. You'll be redirected to Fyers login page
4. Enter your Fyers credentials
5. Authorize AlgoTrading to access your account
6. You'll be redirected back with a success message

!!! info "No Fyers Account?"
    You can still explore the platform using paper trading mode without a broker connection initially. However, you'll need to connect a broker to access live market data.

---

## Step 3: Explore Strategies

1. Navigate to **Strategies** in the sidebar
2. Browse available strategies
3. Click on any strategy to view details:
   - Description and trading logic
   - Historical performance metrics
   - Minimum capital required
   - Supported symbols
   - Risk characteristics

### Strategy Card Information

| Metric | Description |
|--------|-------------|
| **Expected Return** | Projected annual return based on backtests |
| **Max Drawdown** | Largest peak-to-trough decline |
| **Win Rate** | Percentage of profitable trades |
| **Sharpe Ratio** | Risk-adjusted return measure |
| **Min Capital** | Minimum required capital |

---

## Step 4: Run a Backtest

Before subscribing, test the strategy on historical data:

1. Click **Run Backtest** on the strategy page
2. Configure backtest parameters:
   - **Symbol**: Select a stock (e.g., RELIANCE)
   - **Date Range**: Choose historical period
   - **Initial Capital**: Your test capital amount
3. Click **Run Backtest**
4. Wait for results (typically 10-30 seconds)
5. Review the metrics and equity curve

### Understanding Backtest Results

```
Total Return:     +15.5%
Sharpe Ratio:     1.85
Max Drawdown:     -8.2%
Win Rate:         62%
Total Trades:     48
Profit Factor:    2.1
```

!!! success "Good Results?"
    If you're satisfied with the backtest results, proceed to subscribe!

---

## Step 5: Subscribe to a Strategy

1. Click **Subscribe** on the strategy page
2. Configure your subscription:

```yaml
Capital Allocated: ₹50,000
Paper Trading: Yes (recommended for first time)
Max Drawdown: 10%
Daily Loss Limit: ₹2,500
Per-Trade Stop Loss: 2%
Max Positions: 5
```

3. Select symbols to trade
4. Review and confirm subscription

---

## Step 6: Start Trading

1. Go to **Dashboard** > **My Subscriptions**
2. Find your subscription
3. Click **Start** to begin trading

The strategy will now:

- Connect to live market data
- Monitor for entry/exit signals
- Execute trades automatically (paper mode)
- Update your portfolio in real-time

---

## Step 7: Monitor Performance

### Real-Time Dashboard

Your dashboard shows:

- **Portfolio Summary**: Total capital, P&L, open positions
- **Active Strategies**: Running strategies with status
- **Recent Orders**: Latest order activity
- **Market Indices**: NIFTY, Bank NIFTY, SENSEX values

### Portfolio Page

Navigate to **Portfolio** for detailed views:

- **Positions**: All open positions with live P&L
- **Orders**: Complete order history
- **Trades**: Executed trade details

---

## Next Steps

Congratulations! You've completed the quick start. Here's what to do next:

<div class="grid cards" markdown>

-   :material-test-tube:{ .lg .middle } **Keep Paper Trading**

    ---

    Run in paper mode for a few days to understand the strategy behavior.

-   :material-cog:{ .lg .middle } **Fine-tune Settings**

    ---

    Adjust risk limits based on your comfort level.

-   :material-book-open:{ .lg .middle } **Learn More**

    ---

    Read the [User Guide](../user-guide/index.md) for detailed features.

-   :material-rocket:{ .lg .middle } **Go Live**

    ---

    When confident, switch to live trading mode.

</div>

---

## Common Questions

??? question "Can I run multiple strategies?"
    Yes! You can subscribe to multiple strategies. Each operates independently with its own capital allocation and risk limits.

??? question "What happens if my internet disconnects?"
    The execution engine runs on our servers, so your strategies continue running even if you're offline. You'll receive notifications for important events.

??? question "How do I stop a strategy?"
    Go to your subscriptions and click **Stop**. All open positions will remain until you manually close them or the strategy generates exit signals.

??? question "Is paper trading realistic?"
    Paper trading uses live market data with simulated order execution. It includes realistic slippage but doesn't account for liquidity constraints in large orders.

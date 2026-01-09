# Browsing Strategies

Explore the strategy marketplace to find strategies that match your trading style.

---

## Accessing the Marketplace

Navigate to **Strategies** in the sidebar to view all available strategies.

---

## Strategy Cards

Each strategy is displayed as a card with key information:

```
┌──────────────────────────────────────────────────┐
│  ⭐ Featured                                      │
│                                                  │
│  SMA RSI Crossover                              │
│  ────────────────────────────────────────────── │
│  Momentum strategy combining SMA crossover      │
│  with RSI confirmation for better entries.      │
│                                                  │
│  Expected Return   Max Drawdown   Win Rate      │
│      +15%              -8%          62%         │
│                                                  │
│  Min Capital: ₹10,000    Timeframe: 15min       │
│                                                  │
│  [View Details]  [Run Backtest]                 │
└──────────────────────────────────────────────────┘
```

---

## Filtering Strategies

### By Category

- **All** - Show all strategies
- **Featured** - Editor's picks
- **Momentum** - Trend-following strategies
- **Mean Reversion** - Counter-trend strategies
- **Breakout** - Price breakout strategies

### By Timeframe

- **Intraday** - 1min to 1hour
- **Swing** - 1day to 1week
- **Positional** - 1week+

### By Minimum Capital

- Under ₹10,000
- ₹10,000 - ₹50,000
- ₹50,000 - ₹1,00,000
- Above ₹1,00,000

### Search

Use the search bar to find strategies by name or keyword.

---

## Strategy Details

Click on any strategy to view detailed information.

### Overview Tab

- **Description** - What the strategy does
- **Trading Logic** - How signals are generated
- **Best Market Conditions** - When it works best
- **Risk Characteristics** - What to expect

### Performance Tab

Historical performance metrics:

| Metric | Value |
|--------|-------|
| Total Return | +45.2% |
| CAGR | 18.5% |
| Sharpe Ratio | 1.85 |
| Sortino Ratio | 2.1 |
| Max Drawdown | -8.2% |
| Win Rate | 62% |
| Profit Factor | 2.1 |
| Avg Trade Duration | 4.5 hours |

### Parameters Tab

Configurable parameters:

| Parameter | Default | Range | Description |
|-----------|---------|-------|-------------|
| fast_ma_period | 9 | 2-50 | Fast moving average period |
| slow_ma_period | 21 | 5-200 | Slow moving average period |
| rsi_period | 14 | 5-50 | RSI calculation period |
| stop_loss_percent | 2% | 0.5-10% | Per-trade stop loss |

### Symbols Tab

Supported trading symbols:

- **Indices**: NIFTY 50, BANK NIFTY
- **Stocks**: RELIANCE, TCS, INFY, HDFCBANK, etc.

---

## Featured Strategies

### SMA RSI Crossover

**Type**: Momentum | **Timeframe**: 15 minutes

Combines two popular indicators for robust signals:

1. **Entry**: Fast MA crosses above Slow MA AND RSI < 70
2. **Exit**: Fast MA crosses below Slow MA OR RSI > 70

**Why it works**: The MA crossover identifies trend direction while RSI filters out overbought conditions, reducing false signals.

---

### Moving Average Crossover

**Type**: Trend Following | **Timeframe**: Daily

Classic dual moving average strategy:

1. **Entry**: Fast MA (9) crosses above Slow MA (21)
2. **Exit**: Fast MA crosses below Slow MA

**Why it works**: Simple and effective for capturing medium-term trends. Works best in trending markets.

---

## Comparing Strategies

Use the compare feature to evaluate multiple strategies:

1. Select strategies using checkboxes
2. Click **Compare Selected**
3. View side-by-side metrics

| Metric | SMA RSI | MA Crossover |
|--------|---------|--------------|
| Return | +15% | +12% |
| Drawdown | -8% | -12% |
| Sharpe | 1.85 | 1.4 |
| Win Rate | 62% | 55% |

---

## Before Subscribing

Always:

1. **Read the description** - Understand how it works
2. **Check minimum capital** - Ensure you have sufficient funds
3. **Review risk metrics** - Acceptable drawdown?
4. **Run a backtest** - Test on historical data
5. **Start with paper** - Test before going live

---

## Next Steps

Found a strategy you like?

[:octicons-arrow-right-24: Run a Backtest](../backtesting/running-backtest.md)

[:octicons-arrow-right-24: Subscribe to Strategy](subscribing.md)

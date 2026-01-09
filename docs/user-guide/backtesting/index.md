# Backtesting

Test trading strategies on historical data before committing real capital.

---

## What is Backtesting?

Backtesting simulates how a strategy would have performed on historical market data. It helps you:

- **Validate Strategy Logic** - Does the strategy work?
- **Understand Risk** - What's the worst-case scenario?
- **Optimize Parameters** - Find the best settings
- **Build Confidence** - Make informed decisions

---

## Backtesting Features

<div class="grid cards" markdown>

-   :material-play:{ .lg .middle } **[Run a Backtest](running-backtest.md)**

    ---

    Execute a backtest on historical data with your settings.

-   :material-chart-box:{ .lg .middle } **[Understanding Results](understanding-results.md)**

    ---

    Interpret backtest metrics and equity curves.

-   :material-tune:{ .lg .middle } **[Parameter Optimization](optimization.md)**

    ---

    Find optimal strategy parameters automatically.

-   :material-rocket:{ .lg .middle } **[From Backtest to Live](from-backtest-to-live.md)**

    ---

    Subscribe to a strategy directly from backtest results.

</div>

---

## How Backtesting Works

```mermaid
graph LR
    A[Historical Data] --> B[Strategy Logic]
    B --> C[Simulated Orders]
    C --> D[Order Execution]
    D --> E[Trade Results]
    E --> F[Performance Metrics]
```

1. **Load Historical Data** - OHLCV data for the selected period
2. **Apply Strategy** - Run strategy logic on each data point
3. **Simulate Orders** - Generate buy/sell signals
4. **Execute Trades** - Simulate fills with slippage
5. **Calculate Metrics** - Compute performance statistics

---

## Realistic Simulation

Our backtest engine includes realistic assumptions:

| Factor | Implementation |
|--------|----------------|
| **Slippage** | 0.05% adverse price movement |
| **Commissions** | Configurable per-trade cost |
| **Market Orders** | Fill at candle open price |
| **Limit Orders** | Fill only if price reached |
| **Stop Loss** | Trigger at specified level |
| **Capital Constraints** | Reduce size if insufficient |

---

## Available Data

### Timeframes

- 1 minute
- 5 minutes
- 15 minutes
- 30 minutes
- 1 hour
- 1 day

### Historical Range

- **Equity**: Up to 10 years
- **Intraday**: Up to 2 years
- **F&O**: Up to 3 years

### Symbols

All symbols supported by your broker:

- Nifty 50 stocks
- Bank Nifty stocks
- Index values
- F&O instruments

---

## Quick Start

1. **Select Strategy** - Choose from marketplace
2. **Configure** - Set symbol, dates, capital
3. **Run** - Execute backtest
4. **Analyze** - Review results

[:octicons-arrow-right-24: Run Your First Backtest](running-backtest.md)

---

## Limitations

!!! warning "Important Considerations"
    - Past performance doesn't guarantee future results
    - Backtest can't simulate all market conditions
    - Slippage in live trading may differ
    - Liquidity constraints not fully modeled
    - Market impact not considered

---

## Best Practices

1. **Use Sufficient Data** - At least 1 year for daily strategies
2. **Include Different Conditions** - Bull, bear, and sideways markets
3. **Be Realistic** - Don't assume best-case fills
4. **Avoid Over-fitting** - Don't optimize on limited data
5. **Out-of-Sample Testing** - Test on unseen data

---

## Related Topics

- [Strategy Configuration](../strategies/configuring.md)
- [Performance Metrics](../../concepts/performance-metrics.md)
- [Risk Management](../risk-management/index.md)

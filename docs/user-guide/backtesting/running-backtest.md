# Running a Backtest

Step-by-step guide to running a backtest on historical data.

---

## Accessing Backtests

### From Strategy Page

1. Navigate to **Strategies**
2. Click on a strategy
3. Click **Run Backtest**

### From Backtest Page

1. Navigate to **Backtest**
2. Click **New Backtest**
3. Select a strategy

---

## Configuration

### Step 1: Select Strategy

Choose the strategy to backtest:

```
Available Strategies:
○ SMA RSI Crossover
○ MA Crossover
○ RSI Momentum
```

### Step 2: Configure Symbol

| Field | Description | Example |
|-------|-------------|---------|
| **Symbol** | Stock/Index to trade | RELIANCE |
| **Exchange** | NSE, BSE | NSE |

### Step 3: Set Date Range

| Field | Description | Example |
|-------|-------------|---------|
| **Start Date** | Beginning of backtest | 01-Jan-2024 |
| **End Date** | End of backtest | 31-Dec-2024 |

!!! tip "Date Range Tips"
    - Use at least 6 months for meaningful results
    - Include different market conditions
    - Leave recent data for out-of-sample testing

### Step 4: Set Capital

| Field | Description | Example |
|-------|-------------|---------|
| **Initial Capital** | Starting amount | ₹1,00,000 |

### Step 5: Configure Parameters (Optional)

Customize strategy parameters or use defaults:

```yaml
fast_ma_period: 9      # Default
slow_ma_period: 21     # Default
rsi_period: 14         # Default
stop_loss_percent: 2   # Custom
target_percent: 4      # Custom
```

---

## Running the Backtest

1. Review your configuration
2. Click **Run Backtest**
3. Wait for completion (10-60 seconds)

### Progress Indicator

```
Running Backtest...
━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 67%
Processing: 01-Aug-2024
```

---

## Viewing Results

After completion, you'll see:

### Summary Tab

```
Backtest Results - SMA RSI Crossover
═══════════════════════════════════════

Symbol:          RELIANCE
Period:          Jan 2024 - Dec 2024
Initial Capital: ₹1,00,000
Final Capital:   ₹1,15,500

Total Return:    +₹15,500 (+15.5%)
Max Drawdown:    -₹8,200 (-8.2%)
Win Rate:        62%
Total Trades:    48
```

### Metrics Tab

Detailed performance metrics:

[:octicons-arrow-right-24: Understanding Results](understanding-results.md)

### Chart Tab

Interactive chart showing:

- Price candles
- Entry/exit markers
- Equity curve
- Strategy indicators

### Trades Tab

Complete list of all trades:

| # | Entry Date | Exit Date | Side | Entry | Exit | P&L | P&L % |
|---|------------|-----------|------|-------|------|-----|-------|
| 1 | 15-Jan | 18-Jan | Long | 2850 | 2920 | +700 | +2.5% |
| 2 | 25-Jan | 28-Jan | Long | 2880 | 2840 | -400 | -1.4% |
| ... | ... | ... | ... | ... | ... | ... | ... |

---

## Saving Results

### Save Backtest

Your backtest is automatically saved. Access it from:

- **Backtest** > **History**
- Strategy page > **Backtest History**

### Export Results

Export data as CSV:

- Trade list
- Equity curve
- Performance metrics

---

## Comparing Backtests

Run multiple backtests and compare:

1. Go to **Backtest History**
2. Select backtests to compare
3. Click **Compare**

| Metric | Backtest 1 | Backtest 2 | Backtest 3 |
|--------|------------|------------|------------|
| Return | +15% | +12% | +18% |
| Drawdown | -8% | -6% | -12% |
| Sharpe | 1.8 | 1.5 | 1.6 |
| Trades | 48 | 35 | 62 |

---

## Common Issues

### "No data available"

- Check symbol is correct
- Verify date range has data
- Ensure symbol was listed during period

### "Insufficient data"

- Use a longer date range
- Check if symbol has enough history

### "Backtest timeout"

- Try a shorter date range
- Use a higher timeframe

---

## Next Steps

[:octicons-arrow-right-24: Understanding Results](understanding-results.md)

[:octicons-arrow-right-24: Parameter Optimization](optimization.md)

# Configuring Strategies

Learn how to customize strategy parameters for optimal performance.

---

## Understanding Parameters

Each strategy exposes configurable parameters that affect its trading behavior. Adjusting these allows you to:

- Fine-tune entry/exit timing
- Adjust risk levels
- Optimize for different market conditions
- Customize for specific symbols

---

## Accessing Configuration

1. Go to **My Subscriptions**
2. Select your subscription
3. Click **Settings** > **Parameters**

Or during subscription:

1. Click **Customize Parameters** on the subscribe form

---

## Common Parameters

### Moving Average Periods

| Parameter | Description | Effect |
|-----------|-------------|--------|
| **fast_ma_period** | Short-term MA | Lower = more signals, more noise |
| **slow_ma_period** | Long-term MA | Higher = smoother, fewer signals |

**Relationship**: Fast MA should always be less than Slow MA.

```
Example:
- Fast: 9, Slow: 21 (responsive)
- Fast: 14, Slow: 50 (conservative)
```

### RSI Settings

| Parameter | Description | Effect |
|-----------|-------------|--------|
| **rsi_period** | Calculation period | Lower = more sensitive |
| **rsi_overbought** | Upper threshold | Lower = earlier exits |
| **rsi_oversold** | Lower threshold | Higher = earlier entries |

```
Default: period=14, overbought=70, oversold=30
Aggressive: period=7, overbought=65, oversold=35
```

### Stop Loss & Target

| Parameter | Description | Typical Range |
|-----------|-------------|---------------|
| **stop_loss_percent** | Max loss per trade | 1-5% |
| **target_percent** | Profit target | 2-10% |

!!! tip "Risk-Reward Ratio"
    Target should typically be 1.5-3x the stop loss for positive expectancy.

---

## Parameter Validation

Parameters are validated against defined ranges:

```
fast_ma_period: min=2, max=50, step=1
slow_ma_period: min=5, max=200, step=1
rsi_period: min=5, max=50, step=1
stop_loss_percent: min=0.5, max=10, step=0.1
```

Invalid values will show an error:

```
Error: fast_ma_period must be between 2 and 50
```

---

## Optimization Workflow

### 1. Start with Defaults

Run the strategy with default parameters first to establish a baseline.

### 2. Run Backtests

Test parameter variations on historical data:

[:octicons-arrow-right-24: Parameter Optimization](../backtesting/optimization.md)

### 3. Analyze Results

Compare metrics across different configurations:

| Config | Return | Drawdown | Sharpe |
|--------|--------|----------|--------|
| Default | +12% | -8% | 1.4 |
| Config A | +15% | -10% | 1.5 |
| Config B | +10% | -5% | 1.8 |

### 4. Choose Based on Goals

- **Maximize returns**: Config A
- **Minimize risk**: Config B
- **Best risk-adjusted**: Config B (highest Sharpe)

---

## Strategy-Specific Configuration

### SMA RSI Crossover

```yaml
# Conservative (fewer trades, higher win rate)
fast_ma_period: 14
slow_ma_period: 50
rsi_period: 14
rsi_overbought: 75
rsi_oversold: 25
stop_loss_percent: 1.5
target_percent: 3.0

# Aggressive (more trades, capture more moves)
fast_ma_period: 5
slow_ma_period: 15
rsi_period: 7
rsi_overbought: 65
rsi_oversold: 35
stop_loss_percent: 2.5
target_percent: 5.0
```

---

## Saving Configurations

### Save as Preset

Save your configuration for reuse:

1. Configure parameters
2. Click **Save as Preset**
3. Name your preset (e.g., "Conservative Setup")

### Load Preset

Apply a saved preset:

1. Click **Load Preset**
2. Select from your presets
3. Parameters are auto-filled

### Default Presets

Some strategies include built-in presets:

- **Default** - Strategy author's recommended
- **Conservative** - Lower risk, fewer trades
- **Aggressive** - Higher risk, more trades

---

## Best Practices

!!! success "Do"
    - Test changes on historical data first
    - Make one change at a time
    - Document what works
    - Use paper trading for new configs

!!! failure "Don't"
    - Over-optimize (curve fitting)
    - Change parameters while strategy is running
    - Ignore drawdown metrics
    - Use live trading for untested configs

---

## Configuration Examples

### For Volatile Markets

```yaml
# Wider stops, faster indicators
fast_ma_period: 5
slow_ma_period: 15
stop_loss_percent: 3.0
target_percent: 4.5
```

### For Trending Markets

```yaml
# Longer periods to ride trends
fast_ma_period: 14
slow_ma_period: 50
stop_loss_percent: 2.0
target_percent: 6.0
```

### For Choppy Markets

```yaml
# Tighter parameters, smaller targets
fast_ma_period: 7
slow_ma_period: 21
stop_loss_percent: 1.0
target_percent: 2.0
```

---

## Related Topics

- [Running Strategies](running.md)
- [Parameter Optimization](../backtesting/optimization.md)

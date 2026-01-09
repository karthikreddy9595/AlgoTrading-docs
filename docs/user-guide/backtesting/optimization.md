# Parameter Optimization

Find optimal strategy parameters using automated optimization.

---

## What is Optimization?

Optimization tests multiple parameter combinations to find the best settings for a strategy. Instead of manually testing each combination, the system:

1. Defines parameter ranges
2. Tests many combinations
3. Ranks by performance metric
4. Identifies optimal settings

---

## Starting Optimization

### From Backtest Results

1. Run a backtest
2. Click **Optimize Parameters**
3. Configure optimization settings

### From Strategy Page

1. Go to strategy details
2. Click **Parameter Optimization**

---

## Configuration

### Step 1: Parameter Ranges

Define ranges for each parameter:

| Parameter | Min | Max | Step |
|-----------|-----|-----|------|
| fast_ma_period | 5 | 15 | 1 |
| slow_ma_period | 20 | 50 | 5 |
| rsi_period | 7 | 21 | 2 |
| stop_loss_percent | 1 | 3 | 0.5 |

### Step 2: Objective Metric

Choose which metric to optimize:

| Metric | Best For |
|--------|----------|
| **Sharpe Ratio** | Risk-adjusted returns (recommended) |
| **Total Return** | Maximum profit |
| **Sortino Ratio** | Downside risk minimization |
| **Calmar Ratio** | Return vs drawdown |

### Step 3: Number of Samples

Set how many combinations to test:

| Samples | Time | Coverage |
|---------|------|----------|
| 100 | ~2 min | Basic |
| 500 | ~10 min | Good |
| 1000 | ~20 min | Comprehensive |

---

## Running Optimization

1. Click **Run Optimization**
2. Wait for completion

### Progress

```
Optimization Progress
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 45%
Completed: 225 / 500 samples
Best Sharpe: 2.15
ETA: 5 minutes
```

---

## Understanding Results

### Best Parameters

```
Optimal Parameters Found
═══════════════════════════════════════

Objective: Sharpe Ratio (2.15)

fast_ma_period:     10
slow_ma_period:     35
rsi_period:         14
stop_loss_percent:  1.5

Performance:
- Total Return:     +18.5%
- Max Drawdown:     -7.2%
- Win Rate:         65%
- Total Trades:     42
```

### All Results

View all tested combinations:

| Rank | fast_ma | slow_ma | Sharpe | Return | Drawdown |
|------|---------|---------|--------|--------|----------|
| 1 | 10 | 35 | 2.15 | +18.5% | -7.2% |
| 2 | 9 | 30 | 2.08 | +17.2% | -7.5% |
| 3 | 11 | 40 | 2.01 | +16.8% | -7.0% |
| ... | ... | ... | ... | ... | ... |

### Heatmap Visualization

2D heatmap showing parameter sensitivity:

```
Slow MA
    50 │ 1.2  1.4  1.6  1.8  1.9
    45 │ 1.3  1.5  1.8  2.0  2.1
    40 │ 1.4  1.7  2.0  2.1  2.0
    35 │ 1.5  1.9  2.1  2.1  1.9
    30 │ 1.4  1.7  1.9  1.8  1.6
       └─────────────────────────
         5    7    9   11   13
                Fast MA

█ Sharpe Ratio (higher = better)
```

---

## Avoiding Over-fitting

!!! warning "Over-fitting Risk"
    Optimization can find parameters that work perfectly on historical data but fail in live trading.

### Signs of Over-fitting

- Parameters at extreme values
- Very specific values (e.g., 11.37 periods)
- Results much better than similar parameters
- Performance drops on new data

### Prevention Strategies

1. **Use Simple Parameters**
   - Round numbers (10 vs 10.37)
   - Common values used by traders

2. **Test Robustness**
   - Similar parameters should have similar results
   - Small changes shouldn't dramatically affect performance

3. **Out-of-Sample Testing**
   - Reserve 20-30% of data
   - Test optimized parameters on unseen data

4. **Walk-Forward Analysis**
   - Optimize on rolling windows
   - Test on subsequent periods

---

## Applying Optimized Parameters

### Option 1: New Backtest

1. Click **Run Backtest with These Parameters**
2. Review results
3. Proceed if satisfied

### Option 2: Subscribe Directly

1. Click **Subscribe with Optimal Parameters**
2. Configure subscription settings
3. Start with paper trading

---

## Optimization Strategies

### Grid Search

Tests all combinations within ranges.

**Pros**: Complete coverage
**Cons**: Time-consuming

### Random Search

Tests random samples within ranges.

**Pros**: Faster, often finds good results
**Cons**: May miss optimal

### Recommendation

For most users:

1. Start with **500 samples** (random search)
2. Identify promising regions
3. Run focused optimization if needed

---

## Best Practices

!!! tip "Optimization Tips"
    - **Start wide**: Use broad ranges initially
    - **Refine gradually**: Narrow down based on results
    - **Check robustness**: Nearby parameters should perform similarly
    - **Always validate**: Test on out-of-sample data
    - **Keep it simple**: Prefer simple, interpretable parameters

---

## Example Workflow

1. **Initial Optimization**
   ```
   fast_ma: 5-20 (step 1)
   slow_ma: 20-100 (step 5)
   Samples: 500
   ```

2. **Analyze Results**
   - Best region: fast_ma 8-12, slow_ma 30-40

3. **Refined Optimization**
   ```
   fast_ma: 8-12 (step 1)
   slow_ma: 28-42 (step 2)
   Samples: 200
   ```

4. **Final Parameters**
   - fast_ma: 10, slow_ma: 35

5. **Validation**
   - Run backtest on unseen data
   - Confirm performance holds

---

## Next Steps

[:octicons-arrow-right-24: Subscribe from Backtest](from-backtest-to-live.md)

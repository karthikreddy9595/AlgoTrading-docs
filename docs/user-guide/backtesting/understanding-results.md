# Understanding Backtest Results

Learn how to interpret backtest metrics and make informed decisions.

---

## Key Metrics

### Return Metrics

#### Total Return

The absolute profit/loss from the strategy.

```
Total Return = Final Capital - Initial Capital
             = ₹1,15,500 - ₹1,00,000
             = +₹15,500
```

#### Total Return Percentage

Return as a percentage of initial capital.

```
Return % = (Total Return / Initial Capital) × 100
         = (15,500 / 1,00,000) × 100
         = +15.5%
```

#### CAGR (Compound Annual Growth Rate)

Annualized return, useful for comparing different periods.

```
CAGR = ((Final / Initial)^(1/years)) - 1
```

| Return | Period | CAGR |
|--------|--------|------|
| +15% | 1 year | 15% |
| +15% | 6 months | ~32% |
| +30% | 2 years | ~14% |

---

### Risk Metrics

#### Maximum Drawdown

Largest peak-to-trough decline during the backtest.

```
Max Drawdown = (Trough - Peak) / Peak × 100
```

!!! info "Interpretation"
    - < 10%: Low risk
    - 10-20%: Moderate risk
    - > 20%: High risk

#### Average Drawdown

Mean of all drawdown periods.

---

### Risk-Adjusted Returns

#### Sharpe Ratio

Returns per unit of risk (volatility).

```
Sharpe = (Return - Risk-Free Rate) / Standard Deviation
```

| Sharpe | Interpretation |
|--------|----------------|
| < 1.0 | Poor |
| 1.0-2.0 | Good |
| 2.0-3.0 | Very Good |
| > 3.0 | Excellent |

#### Sortino Ratio

Similar to Sharpe but only considers downside volatility.

```
Sortino = (Return - Target) / Downside Deviation
```

Higher Sortino = Better downside protection.

#### Calmar Ratio

CAGR divided by Maximum Drawdown.

```
Calmar = CAGR / |Max Drawdown|
```

Higher Calmar = Better return for the risk taken.

---

### Trade Statistics

#### Win Rate

Percentage of profitable trades.

```
Win Rate = Winning Trades / Total Trades × 100
```

!!! note
    High win rate isn't always better. A 40% win rate strategy can be profitable with good risk-reward.

#### Profit Factor

Gross profit divided by gross loss.

```
Profit Factor = Sum of Wins / |Sum of Losses|
```

| Profit Factor | Interpretation |
|---------------|----------------|
| < 1.0 | Losing strategy |
| 1.0-1.5 | Marginal |
| 1.5-2.0 | Good |
| > 2.0 | Excellent |

#### Average Trade Duration

How long positions are held on average.

---

## Equity Curve

The equity curve shows your capital over time.

### What to Look For

**Good Equity Curve:**
```
     ↗ Smooth upward trend
    ↗  Minimal volatility
   ↗   Small drawdowns
  ↗    Quick recovery
 ↗
↗
```

**Warning Signs:**
```
     ↘ Large sudden drops
    ↗  ↘ Erratic movements
   ↗    ↘ Prolonged drawdowns
  ↗       ↘ No recovery
 ↗          ↘
↗
```

### Analyzing the Curve

| Pattern | Meaning |
|---------|---------|
| Steady upward | Consistent profits |
| Flat periods | No trading or break-even |
| Sharp drops | Large losing trades |
| Quick recovery | Good risk management |
| Prolonged decline | Strategy may be failing |

---

## Trade Distribution

Analyze how trades are distributed:

### Win/Loss Distribution

```
           Wins        Losses
          ████████     ████
          62%          38%
```

### P&L Distribution

```
Count
│
│      ▓▓▓
│    ▓▓▓▓▓▓
│  ▓▓▓▓▓▓▓▓▓▓
│▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓
└────────────────────▶ Return %
 -4%    0%    +4%
```

Ideal: Slightly right-skewed (more positive returns).

---

## Monthly Returns

View returns by month:

| Month | Return | Trades |
|-------|--------|--------|
| Jan | +3.2% | 5 |
| Feb | -1.5% | 4 |
| Mar | +4.8% | 6 |
| Apr | +2.1% | 5 |
| ... | ... | ... |

Look for:
- Consistency across months
- No extreme outliers
- Performance in different market conditions

---

## Comparing Results

### Benchmark Comparison

Compare against buy-and-hold:

| Metric | Strategy | Buy-Hold |
|--------|----------|----------|
| Return | +15.5% | +12.0% |
| Drawdown | -8.2% | -18.5% |
| Sharpe | 1.85 | 0.82 |

### Strategy Comparison

Compare different configurations:

| Config | Return | Sharpe | Drawdown |
|--------|--------|--------|----------|
| Default | +15% | 1.8 | -8% |
| Conservative | +10% | 2.1 | -5% |
| Aggressive | +22% | 1.5 | -15% |

---

## Red Flags

!!! danger "Warning Signs"
    - **Too good to be true**: >100% annual return with <5% drawdown
    - **Few trades**: Results from <20 trades aren't statistically significant
    - **All wins**: 100% win rate usually indicates curve-fitting
    - **Single large win**: Results skewed by one lucky trade
    - **Poor recent performance**: Strategy may be degrading

---

## Making Decisions

### Ready for Live Trading?

✅ **Proceed if:**
- Consistent positive returns
- Acceptable drawdown (<15-20%)
- Sharpe ratio > 1.5
- Sufficient trades (>30)
- Works in different market conditions

❌ **Wait if:**
- High drawdown
- Low Sharpe ratio
- Few trades
- Results concentrated in short period
- Only works in one market condition

---

## Next Steps

[:octicons-arrow-right-24: Optimize Parameters](optimization.md)

[:octicons-arrow-right-24: Subscribe to Strategy](from-backtest-to-live.md)

# Risk Management

Configure risk controls to protect your capital.

---

## Overview

Risk management is critical for successful trading. AlgoTrading provides multiple layers of protection:

1. **Per-Trade Controls** - Stop loss, position sizing
2. **Daily Limits** - Maximum daily loss
3. **Portfolio Limits** - Maximum drawdown
4. **Emergency Controls** - Kill switch

---

## Risk Controls

<div class="grid cards" markdown>

-   :material-trending-down:{ .lg .middle } **[Drawdown Limits](drawdown-limits.md)**

    ---

    Maximum allowed decline from peak equity.

-   :material-calendar:{ .lg .middle } **[Daily Loss Limits](daily-loss-limits.md)**

    ---

    Maximum loss allowed per trading day.

-   :material-scale-balance:{ .lg .middle } **[Position Limits](position-limits.md)**

    ---

    Control position sizing and count.

-   :material-shield:{ .lg .middle } **[Stop Loss](stop-loss.md)**

    ---

    Per-trade stop loss protection.

</div>

---

## Default Risk Settings

| Setting | Default | Range |
|---------|---------|-------|
| Max Drawdown | 10% | 5-50% |
| Daily Loss Limit | 5% of capital | 1-20% |
| Per-Trade Stop Loss | 2% | 0.5-10% |
| Max Positions | 5 | 1-20 |

---

## How Risk Limits Work

```mermaid
graph TD
    A[Strategy Signal] --> B{Check Risk Limits}
    B -->|All OK| C[Place Order]
    B -->|Limit Exceeded| D[Block Order]
    D --> E[Notification]
    C --> F[Monitor Position]
    F --> G{Stop Loss Hit?}
    G -->|Yes| H[Exit Position]
    G -->|No| F
```

---

## Kill Switch

Emergency stop mechanism:

- **Global** - Stops all trading
- **Strategy** - Stops specific strategy
- **Automatic** - Triggers on limit breach

[:octicons-arrow-right-24: Learn More](drawdown-limits.md#kill-switch)

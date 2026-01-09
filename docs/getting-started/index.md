# Getting Started

Welcome to AlgoTrading! This section will help you get up and running with the platform.

---

## Overview

AlgoTrading is designed to make algorithmic trading accessible to retail traders. Whether you want to use pre-built strategies or develop your own, this guide will walk you through everything you need to know.

---

## Prerequisites

Before you begin, ensure you have:

- A computer running Windows, macOS, or Linux
- A Fyers trading account (for live trading)
- Basic understanding of stock market trading
- Minimum capital of Rs. 10,000 (varies by strategy)

---

## Quick Navigation

<div class="grid cards" markdown>

-   :material-download:{ .lg .middle } **Installation**

    ---

    Set up AlgoTrading on your local machine or server.

    [:octicons-arrow-right-24: Installation Guide](installation.md)

-   :material-rocket-launch:{ .lg .middle } **Quick Start**

    ---

    Get trading in under 10 minutes with our step-by-step tutorial.

    [:octicons-arrow-right-24: Quick Start](quickstart.md)

-   :material-cog:{ .lg .middle } **Configuration**

    ---

    Configure environment variables and application settings.

    [:octicons-arrow-right-24: Configuration](configuration.md)

-   :material-docker:{ .lg .middle } **Docker Setup**

    ---

    Deploy AlgoTrading using Docker containers.

    [:octicons-arrow-right-24: Docker Setup](docker-setup.md)

</div>

---

## Workflow Overview

Here's the typical workflow for using AlgoTrading:

```mermaid
graph LR
    A[Register Account] --> B[Connect Broker]
    B --> C[Browse Strategies]
    C --> D[Backtest Strategy]
    D --> E{Results OK?}
    E -->|Yes| F[Subscribe & Configure]
    E -->|No| C
    F --> G[Start Paper Trading]
    G --> H{Satisfied?}
    H -->|Yes| I[Go Live]
    H -->|No| F
```

1. **Register** - Create your AlgoTrading account
2. **Connect Broker** - Link your Fyers trading account
3. **Explore Strategies** - Browse the strategy marketplace
4. **Backtest** - Test strategies on historical data
5. **Subscribe** - Subscribe to a strategy with your preferred settings
6. **Paper Trade** - Test with simulated money first
7. **Go Live** - Start live trading when confident

---

## Next Steps

Ready to begin? Start with the [Installation Guide](installation.md) or jump straight to the [Quick Start](quickstart.md) if you prefer a hands-on approach.

!!! tip "New to Trading?"
    If you're new to algorithmic trading, we recommend reading the [Concepts](../concepts/index.md) section first to understand key terminology and principles.

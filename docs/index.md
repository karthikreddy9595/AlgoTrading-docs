# AlgoTrading Documentation

Welcome to the official documentation for **AlgoTrading** - a comprehensive algorithmic trading platform designed for Indian retail traders.

---

## What is AlgoTrading?

AlgoTrading is a full-stack algorithmic trading platform that enables users to:

- **Subscribe to Trading Strategies** - Browse and subscribe to professionally curated trading strategies
- **Connect Broker Accounts** - Integrate with brokers like Fyers via secure OAuth
- **Run Automated Trading** - Execute strategies automatically with real-time market data
- **Manage Risk** - Built-in risk controls including drawdown limits, daily loss limits, and kill switches
- **Backtest Strategies** - Test strategies on historical data before going live
- **Monitor Performance** - Real-time portfolio tracking and comprehensive reports

---

## Key Features

<div class="grid cards" markdown>

-   :material-chart-line:{ .lg .middle } **Strategy Marketplace**

    ---

    Browse and subscribe to pre-built trading strategies with detailed performance metrics and risk characteristics.

    [:octicons-arrow-right-24: Explore Strategies](user-guide/strategies/index.md)

-   :material-connection:{ .lg .middle } **Broker Integration**

    ---

    Connect your Fyers trading account via secure OAuth authentication. Support for more brokers coming soon.

    [:octicons-arrow-right-24: Connect Broker](user-guide/broker-connection/index.md)

-   :material-flask:{ .lg .middle } **Backtesting Engine**

    ---

    Test strategies on historical data with realistic order simulation, slippage, and comprehensive metrics.

    [:octicons-arrow-right-24: Run Backtests](user-guide/backtesting/index.md)

-   :material-shield-check:{ .lg .middle } **Risk Management**

    ---

    Built-in safeguards including max drawdown, daily loss limits, position limits, and emergency kill switches.

    [:octicons-arrow-right-24: Configure Limits](user-guide/risk-management/index.md)

</div>

---

## Quick Links

| I want to... | Go to... |
|-------------|----------|
| Get started quickly | [Quick Start Guide](getting-started/quickstart.md) |
| Connect my broker | [Broker Connection](user-guide/broker-connection/fyers.md) |
| Subscribe to a strategy | [Subscribing to Strategies](user-guide/strategies/subscribing.md) |
| Run a backtest | [Running a Backtest](user-guide/backtesting/running-backtest.md) |
| Develop a custom strategy | [Creating a Strategy](developer-guide/strategies/creating-strategy.md) |
| View API documentation | [API Reference](api-reference/index.md) |

---

## Tech Stack

| Component | Technology |
|-----------|------------|
| **Backend** | FastAPI (Python 3.11+), SQLAlchemy (async), Pydantic |
| **Frontend** | Next.js 14 (TypeScript), React 18, Tailwind CSS |
| **Database** | PostgreSQL 15 (async with asyncpg) |
| **Cache/PubSub** | Redis 7 |
| **Authentication** | JWT + Google OAuth 2.0 |
| **Broker** | Fyers API (OAuth) |

---

## Documentation Sections

### For Users

- **[Getting Started](getting-started/index.md)** - Installation, setup, and your first trade
- **[User Guide](user-guide/index.md)** - Complete guide to using the platform
- **[Concepts](concepts/index.md)** - Understanding trading concepts and metrics

### For Developers

- **[Developer Guide](developer-guide/index.md)** - Architecture, strategy development, and contributions
- **[API Reference](api-reference/index.md)** - Complete REST and WebSocket API documentation

### Support

- **[FAQ](faq.md)** - Frequently asked questions
- **[Troubleshooting](troubleshooting.md)** - Common issues and solutions
- **[Glossary](glossary.md)** - Trading and platform terminology

---

## Support

If you encounter any issues or have questions:

1. Check the [FAQ](faq.md) and [Troubleshooting](troubleshooting.md) guides
2. Search the documentation using the search bar above
3. Open an issue on [GitHub](https://github.com/yourusername/AlgoTrading/issues)

---

!!! warning "Disclaimer"
    Trading in financial markets involves substantial risk of loss. Past performance of any strategy does not guarantee future results. AlgoTrading is a tool to assist with trading decisions and does not provide financial advice. Always trade responsibly and only with capital you can afford to lose.

# Developer Guide

Technical documentation for developers working with AlgoTrading.

---

## Overview

This guide covers:

- System architecture and design patterns
- Setting up development environment
- Creating custom trading strategies
- Building broker plugins
- Understanding the execution engine
- Testing and contributing

---

## Quick Navigation

<div class="grid cards" markdown>

-   :material-sitemap:{ .lg .middle } **[Architecture](architecture/index.md)**

    ---

    System design, components, and data flow.

-   :material-code-braces:{ .lg .middle } **[Development Setup](setup/index.md)**

    ---

    Set up your local development environment.

-   :material-chart-line:{ .lg .middle } **[Strategy Development](strategies/index.md)**

    ---

    Create custom trading strategies.

-   :material-connection:{ .lg .middle } **[Broker Plugins](brokers/index.md)**

    ---

    Integrate new brokers.

-   :material-engine:{ .lg .middle } **[Execution Engine](execution-engine/index.md)**

    ---

    Understand strategy execution and risk management.

-   :material-test-tube:{ .lg .middle } **[Testing](testing/index.md)**

    ---

    Write and run tests.

-   :material-source-pull:{ .lg .middle } **[Contributing](contributing/index.md)**

    ---

    Contribute to the project.

</div>

---

## Tech Stack

| Component | Technology |
|-----------|------------|
| Backend | Python 3.11+, FastAPI, SQLAlchemy |
| Frontend | Next.js 14, TypeScript, React |
| Database | PostgreSQL 15 (async) |
| Cache | Redis 7 |
| Package Manager | uv (Python), npm (Node.js) |

---

## Key Concepts

### Strategy Pattern

All strategies inherit from `BaseStrategy`:

```python
from strategies.base import BaseStrategy, MarketData, Order

class MyStrategy(BaseStrategy):
    def on_market_data(self, data: MarketData) -> Optional[Order]:
        # Your trading logic
        pass
```

### Broker Plugin System

Brokers implement `BaseBroker` interface:

```python
from brokers.base import BaseBroker

class MyBroker(BaseBroker):
    async def place_order(self, ...):
        # Broker-specific implementation
        pass
```

### Async-First Architecture

All I/O operations are async:

```python
async def get_data():
    result = await db.execute(query)
    return result
```

---

## Getting Started

1. **[Set up development environment](setup/index.md)**
2. **[Understand the architecture](architecture/index.md)**
3. **[Create your first strategy](strategies/creating-strategy.md)**

---

## Need Help?

- Check the [API Reference](../api-reference/index.md)
- Review existing implementations
- Open a GitHub issue

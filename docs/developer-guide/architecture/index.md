# Architecture Overview

Understanding the AlgoTrading system architecture.

---

## High-Level Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                         Frontend                             │
│                     (Next.js / React)                        │
└─────────────────────────────┬───────────────────────────────┘
                              │ REST API / WebSocket
┌─────────────────────────────▼───────────────────────────────┐
│                         Backend                              │
│                        (FastAPI)                             │
├─────────────────────────────────────────────────────────────┤
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────┐  │
│  │   API       │  │  Execution  │  │   Broker            │  │
│  │   Layer     │  │   Engine    │  │   Plugins           │  │
│  └─────────────┘  └─────────────┘  └─────────────────────┘  │
├─────────────────────────────────────────────────────────────┤
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────┐  │
│  │  Strategy   │  │  Backtest   │  │   Risk              │  │
│  │  System     │  │   Engine    │  │   Manager           │  │
│  └─────────────┘  └─────────────┘  └─────────────────────┘  │
└─────────────────────────────┬───────────────────────────────┘
                              │
        ┌─────────────────────┼─────────────────────┐
        ▼                     ▼                     ▼
┌───────────────┐     ┌───────────────┐     ┌───────────────┐
│  PostgreSQL   │     │    Redis      │     │   Brokers     │
│  (Database)   │     │   (Cache)     │     │   (Fyers)     │
└───────────────┘     └───────────────┘     └───────────────┘
```

---

## Component Sections

- [Backend Architecture](backend.md)
- [Frontend Architecture](frontend.md)
- [Database Schema](database.md)
- [Real-time System](real-time.md)

---

## Key Design Decisions

### 1. Async-First Backend

All database and external calls are async for maximum throughput.

### 2. Plugin-Based Brokers

Broker integrations are isolated plugins for easy extension.

### 3. Strategy Abstraction

Uniform strategy interface allows backtesting and live trading with same code.

### 4. Event-Driven Execution

Market data events drive strategy execution through message queues.

### 5. Multi-Layer Risk Management

Risk checks at order, position, and portfolio levels.

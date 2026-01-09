# Real-time Architecture

WebSocket and event-driven systems.

---

## Overview

Real-time features powered by:

- **WebSocket** - Client connections
- **Redis Pub/Sub** - Inter-service messaging
- **Broker Streaming** - Market data

---

## WebSocket Endpoints

### Portfolio WebSocket

`ws://host/ws/portfolio?token=<jwt>`

**Messages:**

```json
// Server -> Client
{"type": "portfolio_snapshot", "data": {...}}
{"type": "position_update", "data": {...}}
{"type": "order_update", "data": {...}}
{"type": "pnl_update", "data": {...}}

// Client -> Server
{"type": "ping"}
{"type": "refresh"}
```

### Market Data WebSocket

`ws://host/ws/market?token=<jwt>`

**Messages:**

```json
// Server -> Client
{"type": "quote", "symbol": "NSE:RELIANCE", "data": {...}}
{"type": "indices", "data": {...}}

// Client -> Server
{"type": "subscribe", "symbols": ["NSE:RELIANCE"]}
{"type": "unsubscribe", "symbols": ["NSE:RELIANCE"]}
```

---

## Data Flow

```mermaid
sequenceDiagram
    participant B as Broker API
    participant E as Execution Engine
    participant R as Redis
    participant W as WebSocket Handler
    participant C as Client

    B->>E: Market Data Tick
    E->>E: Process Strategy
    E->>R: Publish Update
    R->>W: Subscribe Notification
    W->>C: WebSocket Message
```

---

## Redis Pub/Sub Channels

| Channel | Purpose |
|---------|---------|
| `portfolio:{user_id}` | User portfolio updates |
| `market:{symbol}` | Market data |
| `strategy:{subscription_id}` | Strategy events |
| `system` | System-wide events |

---

## Connection Management

```python
class ConnectionManager:
    def __init__(self):
        self.active: Dict[str, WebSocket] = {}

    async def connect(self, user_id: str, websocket: WebSocket):
        await websocket.accept()
        self.active[user_id] = websocket

    async def broadcast(self, user_id: str, message: dict):
        if user_id in self.active:
            await self.active[user_id].send_json(message)
```

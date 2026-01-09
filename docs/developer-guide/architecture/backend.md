# Backend Architecture

FastAPI-based backend structure and components.

---

## Directory Structure

```
backend/
├── app/
│   ├── main.py              # FastAPI application
│   ├── core/                # Configuration, security, database
│   ├── api/
│   │   ├── v1/              # REST API endpoints
│   │   ├── websocket/       # WebSocket handlers
│   │   └── deps.py          # Dependency injection
│   ├── models/              # SQLAlchemy ORM models
│   ├── schemas/             # Pydantic schemas
│   └── services/            # Business logic
├── brokers/
│   ├── base.py              # BaseBroker interface
│   ├── factory.py           # Broker factory
│   └── plugins/             # Broker implementations
├── strategies/
│   ├── base.py              # BaseStrategy class
│   └── implementations/     # Strategy implementations
├── execution_engine/
│   ├── engine.py            # Main execution orchestrator
│   ├── strategy_runner.py   # Strategy execution context
│   ├── risk_manager.py      # Risk validation
│   └── kill_switch.py       # Emergency controls
├── backtest/
│   ├── engine.py            # Backtest orchestrator
│   ├── simulator.py         # Order simulation
│   └── metrics.py           # Performance calculation
└── alembic/                 # Database migrations
```

---

## Core Module (`app/core/`)

### config.py

Settings management using Pydantic:

```python
from pydantic_settings import BaseSettings

class Settings(BaseSettings):
    DATABASE_URL: str
    REDIS_URL: str
    SECRET_KEY: str

    class Config:
        env_file = ".env"

settings = Settings()
```

### database.py

Async SQLAlchemy setup:

```python
from sqlalchemy.ext.asyncio import create_async_engine, AsyncSession

engine = create_async_engine(settings.DATABASE_URL)
async_session = sessionmaker(engine, class_=AsyncSession)

async def get_db() -> AsyncSession:
    async with async_session() as session:
        yield session
```

### security.py

JWT authentication:

```python
def create_access_token(user_id: str) -> str:
    payload = {"sub": user_id, "exp": datetime.utcnow() + timedelta(minutes=30)}
    return jwt.encode(payload, settings.SECRET_KEY, algorithm="HS256")
```

---

## API Layer (`app/api/`)

### Router Structure

```python
# router.py
from fastapi import APIRouter

api_router = APIRouter()
api_router.include_router(auth.router, prefix="/auth", tags=["Auth"])
api_router.include_router(strategies.router, prefix="/strategies", tags=["Strategies"])
api_router.include_router(portfolio.router, prefix="/portfolio", tags=["Portfolio"])
# ... more routers
```

### Endpoint Example

```python
@router.get("/strategies", response_model=List[StrategyResponse])
async def list_strategies(
    db: AsyncSession = Depends(get_db),
    current_user: User = Depends(get_current_user),
):
    result = await db.execute(select(Strategy).where(Strategy.is_active == True))
    return result.scalars().all()
```

### Dependency Injection

```python
# deps.py
async def get_current_user(
    token: str = Depends(oauth2_scheme),
    db: AsyncSession = Depends(get_db),
) -> User:
    # Validate token and return user
    pass
```

---

## Models Layer (`app/models/`)

SQLAlchemy async models:

```python
from sqlalchemy import Column, String, ForeignKey
from sqlalchemy.orm import relationship

class User(Base):
    __tablename__ = "users"

    id = Column(UUID, primary_key=True)
    email = Column(String, unique=True)

    subscriptions = relationship("StrategySubscription", back_populates="user")
```

---

## WebSocket Handling

```python
@router.websocket("/ws/portfolio")
async def portfolio_ws(
    websocket: WebSocket,
    token: str = Query(...),
):
    await websocket.accept()
    user = await validate_token(token)

    try:
        while True:
            # Send real-time updates
            data = await get_portfolio_update(user.id)
            await websocket.send_json(data)
    except WebSocketDisconnect:
        pass
```

---

## Request Flow

```mermaid
sequenceDiagram
    participant C as Client
    participant A as API Router
    participant D as Deps
    participant S as Service
    participant DB as Database

    C->>A: HTTP Request
    A->>D: Get Dependencies
    D->>DB: Validate Token
    DB-->>D: User
    D-->>A: Injected Dependencies
    A->>S: Business Logic
    S->>DB: Query/Update
    DB-->>S: Result
    S-->>A: Response Data
    A-->>C: HTTP Response
```

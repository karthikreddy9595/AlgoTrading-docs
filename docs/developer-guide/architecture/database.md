# Database Schema

PostgreSQL database structure.

---

## Entity Relationship

```mermaid
erDiagram
    User ||--o{ BrokerConnection : has
    User ||--o{ StrategySubscription : subscribes
    Strategy ||--o{ StrategySubscription : subscribed_to
    StrategySubscription ||--o{ Position : contains
    StrategySubscription ||--o{ Order : places
    StrategySubscription ||--o{ Trade : generates
    User ||--o{ Backtest : runs
    Strategy ||--o{ Backtest : tested_with
```

---

## Core Tables

### users

| Column | Type | Description |
|--------|------|-------------|
| id | UUID | Primary key |
| email | VARCHAR | Unique email |
| password_hash | VARCHAR | Hashed password |
| full_name | VARCHAR | User's name |
| is_active | BOOLEAN | Account status |
| is_admin | BOOLEAN | Admin flag |
| created_at | TIMESTAMP | Creation time |

### strategies

| Column | Type | Description |
|--------|------|-------------|
| id | UUID | Primary key |
| name | VARCHAR | Strategy name |
| slug | VARCHAR | URL-friendly name |
| description | TEXT | Description |
| module_path | VARCHAR | Python module |
| class_name | VARCHAR | Strategy class |
| min_capital | DECIMAL | Minimum capital |
| is_active | BOOLEAN | Available flag |

### strategy_subscriptions

| Column | Type | Description |
|--------|------|-------------|
| id | UUID | Primary key |
| user_id | UUID | FK to users |
| strategy_id | UUID | FK to strategies |
| capital_allocated | DECIMAL | Assigned capital |
| is_paper_trading | BOOLEAN | Paper mode |
| status | VARCHAR | running/paused/stopped |
| config_params | JSONB | Strategy parameters |

### positions

| Column | Type | Description |
|--------|------|-------------|
| id | UUID | Primary key |
| subscription_id | UUID | FK to subscriptions |
| symbol | VARCHAR | Stock symbol |
| quantity | INTEGER | Position size |
| avg_price | DECIMAL | Average entry |
| current_price | DECIMAL | Latest price |
| unrealized_pnl | DECIMAL | Paper P&L |

### orders

| Column | Type | Description |
|--------|------|-------------|
| id | UUID | Primary key |
| subscription_id | UUID | FK to subscriptions |
| symbol | VARCHAR | Stock symbol |
| order_type | VARCHAR | MARKET/LIMIT/SL |
| side | VARCHAR | BUY/SELL |
| quantity | INTEGER | Order quantity |
| status | VARCHAR | Order status |

### trades

| Column | Type | Description |
|--------|------|-------------|
| id | UUID | Primary key |
| subscription_id | UUID | FK to subscriptions |
| symbol | VARCHAR | Stock symbol |
| entry_price | DECIMAL | Entry price |
| exit_price | DECIMAL | Exit price |
| quantity | INTEGER | Trade quantity |
| pnl | DECIMAL | Realized P&L |

---

## Migrations

Using Alembic for migrations:

```bash
# Create migration
uv run alembic revision --autogenerate -m "description"

# Apply migrations
uv run alembic upgrade head

# Rollback
uv run alembic downgrade -1
```

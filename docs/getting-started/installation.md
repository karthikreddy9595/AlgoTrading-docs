# Installation

This guide covers the installation of AlgoTrading for both end-users and developers.

---

## Quick Install (Recommended)

For most users, we recommend using the hosted version at [app.algotrading.com](https://app.algotrading.com). Simply:

1. Visit the website
2. Create an account
3. Start trading!

---

## Self-Hosted Installation

If you prefer to run AlgoTrading on your own infrastructure, follow these steps.

### Prerequisites

- **Python 3.11+** - Backend runtime
- **Node.js 18+** - Frontend runtime
- **PostgreSQL 15+** - Primary database
- **Redis 7+** - Cache and pub/sub
- **Git** - Version control
- **Docker** (optional) - Containerized deployment

### Option 1: Docker Installation (Recommended)

The easiest way to self-host AlgoTrading is using Docker.

```bash
# Clone the repository
git clone https://github.com/yourusername/AlgoTrading.git
cd AlgoTrading

# Copy environment file
cp .env.example .env

# Edit .env with your configuration
# See Configuration guide for details

# Start all services
docker-compose up -d
```

This will start:

- PostgreSQL database on port 5432
- Redis on port 6379
- Backend API on port 8000
- Frontend on port 3000

Access the application at `http://localhost:3000`

### Option 2: Manual Installation

#### 1. Clone Repository

```bash
git clone https://github.com/yourusername/AlgoTrading.git
cd AlgoTrading
```

#### 2. Backend Setup

```bash
cd backend

# Install uv package manager (if not installed)
curl -LsSf https://astral.sh/uv/install.sh | sh

# Install dependencies
uv sync

# Copy and configure environment
cp .env.example .env
# Edit .env with your settings

# Run database migrations
uv run alembic upgrade head

# Start the backend server
uv run uvicorn app.main:app --reload --port 8000
```

#### 3. Frontend Setup

```bash
cd frontend

# Install dependencies
npm install

# Copy and configure environment
cp .env.example .env.local
# Edit .env.local with your settings

# Start the development server
npm run dev
```

#### 4. Database Setup

Ensure PostgreSQL is running and create a database:

```sql
CREATE DATABASE algotrading;
CREATE USER algotrading WITH PASSWORD 'your_password';
GRANT ALL PRIVILEGES ON DATABASE algotrading TO algotrading;
```

#### 5. Redis Setup

Ensure Redis is running:

```bash
# Using Docker
docker run -d --name redis -p 6379:6379 redis:7-alpine

# Or install natively
# macOS: brew install redis && brew services start redis
# Ubuntu: sudo apt install redis-server && sudo systemctl start redis
```

---

## Verify Installation

After installation, verify everything is working:

### Check Backend

```bash
curl http://localhost:8000/health
# Should return: {"status": "healthy"}
```

### Check Frontend

Open `http://localhost:3000` in your browser. You should see the login page.

### Check Database Connection

```bash
cd backend
uv run python -c "from app.core.database import engine; print('Database OK')"
```

---

## Common Issues

### Port Already in Use

If port 8000 or 3000 is already in use:

```bash
# Find process using port
lsof -i :8000

# Kill the process or use a different port
uv run uvicorn app.main:app --port 8001
```

### Database Connection Failed

1. Verify PostgreSQL is running
2. Check `DATABASE_URL` in `.env`
3. Ensure the database exists
4. Check firewall settings

### Redis Connection Failed

1. Verify Redis is running: `redis-cli ping`
2. Check `REDIS_URL` in `.env`
3. Ensure no firewall blocking port 6379

---

## Next Steps

Once installed, proceed to:

- [Configuration](configuration.md) - Set up environment variables
- [Quick Start](quickstart.md) - Make your first trade

# Docker Setup

Deploy AlgoTrading using Docker and Docker Compose for easy setup and management.

---

## Prerequisites

- Docker Engine 20.10+
- Docker Compose 2.0+
- 4GB RAM minimum
- 10GB disk space

---

## Quick Start

```bash
# Clone the repository
git clone https://github.com/yourusername/AlgoTrading.git
cd AlgoTrading

# Copy environment file
cp .env.example .env

# Edit .env with your configuration
nano .env  # or use your preferred editor

# Start all services
docker-compose up -d

# Check status
docker-compose ps
```

---

## Docker Compose Configuration

### Production (`docker-compose.yml`)

```yaml
version: '3.8'

services:
  postgres:
    image: postgres:15-alpine
    container_name: algotrading-db
    restart: unless-stopped
    environment:
      POSTGRES_USER: ${DB_USER:-algotrading}
      POSTGRES_PASSWORD: ${DB_PASSWORD:-algotrading}
      POSTGRES_DB: ${DB_NAME:-algotrading}
    volumes:
      - postgres_data:/var/lib/postgresql/data
    ports:
      - "5432:5432"
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U ${DB_USER:-algotrading}"]
      interval: 10s
      timeout: 5s
      retries: 5

  redis:
    image: redis:7-alpine
    container_name: algotrading-redis
    restart: unless-stopped
    command: redis-server --appendonly yes
    volumes:
      - redis_data:/data
    ports:
      - "6379:6379"
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 10s
      timeout: 5s
      retries: 5

  backend:
    build:
      context: ./backend
      dockerfile: Dockerfile
    container_name: algotrading-backend
    restart: unless-stopped
    environment:
      - DATABASE_URL=postgresql+asyncpg://${DB_USER:-algotrading}:${DB_PASSWORD:-algotrading}@postgres:5432/${DB_NAME:-algotrading}
      - REDIS_URL=redis://redis:6379/0
    env_file:
      - .env
    ports:
      - "8000:8000"
    depends_on:
      postgres:
        condition: service_healthy
      redis:
        condition: service_healthy
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:8000/health"]
      interval: 30s
      timeout: 10s
      retries: 3

  frontend:
    build:
      context: ./frontend
      dockerfile: Dockerfile
    container_name: algotrading-frontend
    restart: unless-stopped
    environment:
      - NEXT_PUBLIC_API_URL=http://backend:8000/api/v1
      - NEXT_PUBLIC_WS_URL=ws://backend:8000
    ports:
      - "3000:3000"
    depends_on:
      - backend

volumes:
  postgres_data:
  redis_data:
```

### Development (`docker-compose.dev.yml`)

For development with hot-reloading and additional tools:

```yaml
version: '3.8'

services:
  postgres:
    image: postgres:15-alpine
    container_name: algotrading-db-dev
    environment:
      POSTGRES_USER: algotrading
      POSTGRES_PASSWORD: algotrading
      POSTGRES_DB: algotrading
    ports:
      - "5432:5432"
    volumes:
      - postgres_data_dev:/var/lib/postgresql/data

  redis:
    image: redis:7-alpine
    container_name: algotrading-redis-dev
    ports:
      - "6379:6379"

  adminer:
    image: adminer
    container_name: algotrading-adminer
    ports:
      - "8080:8080"
    depends_on:
      - postgres

  redis-commander:
    image: rediscommander/redis-commander:latest
    container_name: algotrading-redis-commander
    environment:
      - REDIS_HOSTS=local:redis:6379
    ports:
      - "8081:8081"
    depends_on:
      - redis

volumes:
  postgres_data_dev:
```

---

## Building Images

### Backend Dockerfile

```dockerfile
# backend/Dockerfile
FROM python:3.11-slim

WORKDIR /app

# Install system dependencies
RUN apt-get update && apt-get install -y \
    gcc \
    libpq-dev \
    curl \
    && rm -rf /var/lib/apt/lists/*

# Install uv
RUN pip install uv

# Copy dependency files
COPY pyproject.toml uv.lock ./

# Install dependencies
RUN uv sync --no-dev

# Copy application code
COPY . .

# Run migrations and start server
CMD ["sh", "-c", "uv run alembic upgrade head && uv run uvicorn app.main:app --host 0.0.0.0 --port 8000"]
```

### Frontend Dockerfile

```dockerfile
# frontend/Dockerfile
FROM node:18-alpine AS builder

WORKDIR /app

# Copy package files
COPY package*.json ./

# Install dependencies
RUN npm ci

# Copy source code
COPY . .

# Build application
RUN npm run build

# Production image
FROM node:18-alpine AS runner

WORKDIR /app

ENV NODE_ENV=production

# Copy built application
COPY --from=builder /app/.next/standalone ./
COPY --from=builder /app/.next/static ./.next/static
COPY --from=builder /app/public ./public

EXPOSE 3000

CMD ["node", "server.js"]
```

---

## Common Operations

### Start Services

```bash
# Start all services
docker-compose up -d

# Start specific service
docker-compose up -d backend

# Start with rebuild
docker-compose up -d --build
```

### Stop Services

```bash
# Stop all services
docker-compose down

# Stop and remove volumes (WARNING: deletes data)
docker-compose down -v
```

### View Logs

```bash
# All services
docker-compose logs -f

# Specific service
docker-compose logs -f backend

# Last 100 lines
docker-compose logs --tail=100 backend
```

### Run Commands

```bash
# Run migrations
docker-compose exec backend uv run alembic upgrade head

# Create migration
docker-compose exec backend uv run alembic revision --autogenerate -m "description"

# Access database
docker-compose exec postgres psql -U algotrading -d algotrading

# Access Redis CLI
docker-compose exec redis redis-cli
```

### Scaling

```bash
# Scale backend (if using load balancer)
docker-compose up -d --scale backend=3
```

---

## Health Checks

Verify services are healthy:

```bash
# Check all services
docker-compose ps

# Backend health
curl http://localhost:8000/health

# Frontend
curl http://localhost:3000

# PostgreSQL
docker-compose exec postgres pg_isready

# Redis
docker-compose exec redis redis-cli ping
```

---

## Data Persistence

Data is stored in Docker volumes:

- `postgres_data` - Database files
- `redis_data` - Redis persistence

### Backup Database

```bash
# Backup
docker-compose exec postgres pg_dump -U algotrading algotrading > backup.sql

# Restore
docker-compose exec -T postgres psql -U algotrading algotrading < backup.sql
```

---

## Troubleshooting

### Container Won't Start

```bash
# Check logs
docker-compose logs backend

# Check resource usage
docker stats
```

### Database Connection Issues

```bash
# Verify postgres is running
docker-compose ps postgres

# Check network connectivity
docker-compose exec backend ping postgres
```

### Out of Memory

Increase Docker memory limit in Docker Desktop settings or add limits:

```yaml
services:
  backend:
    deploy:
      resources:
        limits:
          memory: 1G
```

---

## Production Considerations

!!! warning "Security Checklist"
    - [ ] Use strong passwords in `.env`
    - [ ] Enable HTTPS with reverse proxy (nginx/traefik)
    - [ ] Restrict port exposure
    - [ ] Set up automated backups
    - [ ] Configure log rotation
    - [ ] Set up monitoring (Prometheus/Grafana)

### Recommended Architecture

```
                    ┌─────────────┐
                    │   Nginx/    │
    Internet ──────▶│   Traefik   │
                    │ (HTTPS/SSL) │
                    └──────┬──────┘
                           │
              ┌────────────┼────────────┐
              ▼            ▼            ▼
        ┌──────────┐ ┌──────────┐ ┌──────────┐
        │ Frontend │ │ Backend  │ │ Backend  │
        │  (3000)  │ │  (8000)  │ │  (8001)  │
        └──────────┘ └────┬─────┘ └────┬─────┘
                          │            │
              ┌───────────┴────────────┴───────────┐
              ▼                                    ▼
        ┌──────────┐                        ┌──────────┐
        │ Postgres │                        │  Redis   │
        │  (5432)  │                        │  (6379)  │
        └──────────┘                        └──────────┘
```

---

## Next Steps

- [Configuration](configuration.md) - Configure environment variables
- [Quick Start](quickstart.md) - Start trading

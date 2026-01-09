# Configuration

This guide covers all configuration options for AlgoTrading.

---

## Environment Variables

AlgoTrading uses environment variables for configuration. Copy `.env.example` to `.env` and configure the following:

### Application Settings

```bash
# Application name and version
APP_NAME=AlgoTrading
APP_VERSION=1.0.0

# Debug mode (disable in production)
DEBUG=false

# Environment (development, staging, production)
ENVIRONMENT=production
```

### Security

```bash
# JWT Secret Key - MUST be at least 32 characters
# Generate with: openssl rand -hex 32
SECRET_KEY=your-super-secret-key-at-least-32-characters

# Token expiration times (in minutes)
ACCESS_TOKEN_EXPIRE_MINUTES=30
REFRESH_TOKEN_EXPIRE_MINUTES=10080  # 7 days
```

!!! danger "Security Warning"
    Never commit your `.env` file to version control. The `SECRET_KEY` must be kept confidential and should be unique for each environment.

### Database

```bash
# PostgreSQL connection string (async)
DATABASE_URL=postgresql+asyncpg://user:password@localhost:5432/algotrading

# Connection pool settings
DB_POOL_SIZE=20
DB_MAX_OVERFLOW=10
```

### Redis

```bash
# Redis connection string
REDIS_URL=redis://localhost:6379/0

# Redis settings
REDIS_MAX_CONNECTIONS=20
```

### Broker Configuration

#### Fyers

```bash
# Fyers API credentials
FYERS_APP_ID=your-fyers-app-id
FYERS_SECRET_KEY=your-fyers-secret-key
FYERS_REDIRECT_URI=http://localhost:8000/api/v1/broker/fyers/callback
```

To obtain Fyers credentials:

1. Log in to [Fyers API Dashboard](https://myapi.fyers.in/)
2. Create a new app
3. Note the App ID and Secret Key
4. Set the redirect URI to match your deployment

### OAuth (Google Sign-In)

```bash
# Google OAuth credentials
GOOGLE_CLIENT_ID=your-google-client-id
GOOGLE_CLIENT_SECRET=your-google-client-secret
GOOGLE_REDIRECT_URI=http://localhost:8000/api/v1/auth/google/callback
```

To set up Google OAuth:

1. Go to [Google Cloud Console](https://console.cloud.google.com/)
2. Create a new project or select existing
3. Enable Google+ API
4. Create OAuth 2.0 credentials
5. Add authorized redirect URIs

### Email Notifications

```bash
# SendGrid (recommended)
SENDGRID_API_KEY=your-sendgrid-api-key

# Or SMTP
SMTP_HOST=smtp.example.com
SMTP_PORT=587
SMTP_USER=your-email@example.com
SMTP_PASSWORD=your-email-password
SMTP_FROM=noreply@algotrading.com
```

### SMS Notifications

```bash
# SMS Provider (msg91 or twilio)
SMS_PROVIDER=msg91

# MSG91
MSG91_API_KEY=your-msg91-api-key
MSG91_SENDER_ID=ALGOTD

# Or Twilio
TWILIO_ACCOUNT_SID=your-twilio-sid
TWILIO_AUTH_TOKEN=your-twilio-token
TWILIO_PHONE_NUMBER=+1234567890
```

### Trading Defaults

```bash
# Minimum capital required (in INR)
MIN_CAPITAL=10000

# Default risk limits
DEFAULT_MAX_DRAWDOWN_PERCENT=10
DEFAULT_DAILY_LOSS_LIMIT_PERCENT=5
DEFAULT_PER_TRADE_SL_PERCENT=2
DEFAULT_MAX_POSITIONS=5
```

### CORS Settings

```bash
# Allowed origins (comma-separated)
CORS_ORIGINS=http://localhost:3000,https://app.algotrading.com
```

---

## Frontend Configuration

Create `.env.local` in the `frontend` directory:

```bash
# API URL
NEXT_PUBLIC_API_URL=http://localhost:8000/api/v1

# WebSocket URL
NEXT_PUBLIC_WS_URL=ws://localhost:8000

# Google OAuth Client ID (for frontend)
NEXT_PUBLIC_GOOGLE_CLIENT_ID=your-google-client-id
```

---

## Configuration Files

### Backend (`backend/app/core/config.py`)

The settings are loaded using Pydantic's `BaseSettings`:

```python
from pydantic_settings import BaseSettings

class Settings(BaseSettings):
    APP_NAME: str = "AlgoTrading"
    DEBUG: bool = False
    SECRET_KEY: str
    DATABASE_URL: str
    REDIS_URL: str
    # ... more settings

    class Config:
        env_file = ".env"
```

### Logging Configuration

Logging is configured in `backend/app/core/logging.py`:

```python
LOGGING_CONFIG = {
    "version": 1,
    "disable_existing_loggers": False,
    "formatters": {
        "default": {
            "format": "%(asctime)s - %(name)s - %(levelname)s - %(message)s"
        }
    },
    "handlers": {
        "console": {
            "class": "logging.StreamHandler",
            "formatter": "default"
        }
    },
    "root": {
        "level": "INFO",
        "handlers": ["console"]
    }
}
```

---

## Production Checklist

Before deploying to production, ensure:

- [ ] `DEBUG=false`
- [ ] Strong, unique `SECRET_KEY`
- [ ] Secure database credentials
- [ ] HTTPS enabled
- [ ] CORS properly configured
- [ ] Rate limiting enabled
- [ ] Logging configured
- [ ] Backup strategy in place
- [ ] Monitoring set up

---

## Troubleshooting

### Invalid SECRET_KEY

```
Error: SECRET_KEY must be at least 32 characters
```

Generate a new key:
```bash
openssl rand -hex 32
```

### Database Connection Failed

```
Error: Connection refused to PostgreSQL
```

1. Verify PostgreSQL is running
2. Check DATABASE_URL format
3. Ensure database exists
4. Check user permissions

### Redis Connection Failed

```
Error: Redis connection refused
```

1. Verify Redis is running: `redis-cli ping`
2. Check REDIS_URL format
3. Check firewall settings

---

## Next Steps

- [Docker Setup](docker-setup.md) - Deploy with Docker
- [Quick Start](quickstart.md) - Start trading

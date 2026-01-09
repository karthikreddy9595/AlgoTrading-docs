# Broker Connection

Connect your trading broker to enable live and paper trading on AlgoTrading.

---

## Overview

A broker connection allows AlgoTrading to:

- Access real-time market data
- Place and manage orders
- View your positions and holdings
- Check available margin

---

## Supported Brokers

| Broker | Status | Auth Type | Supported Features |
|--------|--------|-----------|-------------------|
| **Fyers** | Active | OAuth 2.0 | Equity, F&O, Indices |
| Zerodha | Coming Soon | - | - |
| Angel One | Coming Soon | - | - |
| Upstox | Coming Soon | - | - |

---

## Security

Your broker credentials are handled securely:

- **OAuth Authentication** - We never see your broker password
- **Token Storage** - Access tokens are encrypted at rest
- **Limited Permissions** - Only required permissions are requested
- **Session Expiry** - Tokens expire and require re-authentication

!!! info "Important"
    AlgoTrading cannot withdraw funds from your broker account. We only have permission to place trades and view data.

---

## Connection Status

Check your connection status on the **Broker** page:

| Status | Description |
|--------|-------------|
| :material-check-circle:{ .status-active } **Connected** | Active connection, ready to trade |
| :material-clock-outline:{ .status-paused } **Expiring** | Token expires soon, re-auth recommended |
| :material-close-circle:{ .status-stopped } **Disconnected** | No active connection |
| :material-alert-circle:{ .status-error } **Error** | Connection issue, action required |

---

## Quick Start

1. Navigate to **Dashboard** > **Broker Connection**
2. Select your broker (Fyers)
3. Click **Connect**
4. Complete OAuth authentication
5. Verify connection status

[:octicons-arrow-right-24: Fyers Setup Guide](fyers.md)

---

## Troubleshooting

Having connection issues? See our [Troubleshooting Guide](troubleshooting.md).

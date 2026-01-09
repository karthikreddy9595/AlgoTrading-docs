# Fyers Setup

Connect your Fyers trading account to AlgoTrading using OAuth.

---

## Prerequisites

Before connecting, ensure you have:

- An active Fyers trading account
- Fyers mobile app installed (for 2FA)
- Valid PAN and bank account linked to Fyers

---

## Connection Steps

### Step 1: Initiate Connection

1. Go to **Dashboard** > **Broker Connection**
2. Click **Connect Fyers**

### Step 2: Fyers Login

You'll be redirected to Fyers login page:

1. Enter your **Client ID** (e.g., FY1234)
2. Enter your **Password**
3. Complete 2FA verification via Fyers app

### Step 3: Authorize AlgoTrading

Review the permissions requested:

- View profile information
- View holdings and positions
- Place, modify, and cancel orders
- View order history

Click **Authorize** to grant access.

### Step 4: Verify Connection

You'll be redirected back to AlgoTrading. Verify:

- Status shows "Connected"
- Your name/client ID is displayed
- Margin information is visible

---

## Permissions Explained

| Permission | Purpose |
|------------|---------|
| Profile Access | Display your name and account type |
| Holdings View | Show your current holdings |
| Positions View | Display intraday positions |
| Order Placement | Execute strategy trades |
| Order History | Show executed orders |

!!! note "No Fund Access"
    AlgoTrading cannot transfer or withdraw funds from your account.

---

## Token Expiry

Fyers tokens are valid for **12 hours** from login.

### What Happens on Expiry?

1. Active strategies are paused
2. You receive a notification
3. You need to re-authenticate

### Best Practices

- Connect in the morning before market opens
- Enable notifications for expiry warnings
- Re-authenticate promptly when notified

---

## Market Hours

Fyers connection is required during market hours for live trading:

| Segment | Trading Hours |
|---------|---------------|
| Equity | 09:15 - 15:30 IST |
| F&O | 09:15 - 15:30 IST |
| Currency | 09:00 - 17:00 IST |
| Commodity | 09:00 - 23:30 IST |

---

## Connection Information

After connecting, you can view:

```
Broker:       Fyers
Client ID:    FY1234
Name:         John Doe
Connected:    09:00 AM
Expires:      09:00 PM
Status:       Active
```

### Available Margin

```
Equity Available:    ₹1,50,000
F&O Available:       ₹2,00,000
Commodity:           ₹50,000
```

---

## Disconnecting

To disconnect your Fyers account:

1. Go to **Broker Connection**
2. Click **Disconnect**
3. Confirm the action

!!! warning "Active Strategies"
    Disconnecting will stop all active live trading strategies. Paper trading strategies will continue.

---

## Common Issues

### "Invalid Client ID"

- Verify your Fyers Client ID (format: FY1234)
- Ensure no spaces before/after the ID

### "2FA Failed"

- Use the latest Fyers mobile app
- Check your phone's time sync
- Try regenerating the 2FA code

### "Authorization Denied"

- Ensure you clicked "Authorize"
- Try clearing browser cache
- Use a different browser

### "Token Expired"

- Re-authenticate by clicking "Connect" again
- This is normal after 12 hours

---

## Support

For Fyers-specific issues:

- **Fyers Support**: support@fyers.in
- **Fyers Helpline**: 080-4000-2020

For AlgoTrading connection issues:

- Check [Troubleshooting Guide](troubleshooting.md)
- Contact support@algotrading.com

---

## Related Topics

- [Troubleshooting](troubleshooting.md)
- [Paper Trading](../paper-trading.md)

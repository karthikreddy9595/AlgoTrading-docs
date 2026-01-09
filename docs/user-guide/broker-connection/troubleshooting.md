# Broker Troubleshooting

Solutions to common broker connection issues.

---

## Connection Issues

### Cannot Connect to Broker

**Symptoms:**
- "Connection failed" error
- Stuck on loading screen
- OAuth redirect fails

**Solutions:**

1. **Check Internet Connection**
   - Verify stable internet
   - Try a different network

2. **Clear Browser Cache**
   ```
   Chrome: Ctrl+Shift+Delete > Clear data
   Firefox: Ctrl+Shift+Delete > Clear Now
   ```

3. **Disable Browser Extensions**
   - Ad blockers may interfere
   - Try incognito/private mode

4. **Check Broker Status**
   - Visit broker's status page
   - Check for maintenance windows

---

### OAuth Redirect Error

**Symptoms:**
- "Redirect URI mismatch"
- "Invalid callback URL"

**Solutions:**

1. Ensure you're using the official AlgoTrading URL
2. Don't modify the URL during OAuth flow
3. Contact support if the issue persists

---

### Token Expired

**Symptoms:**
- "Session expired" message
- Strategies automatically paused
- Cannot view real-time data

**Solutions:**

1. **Re-authenticate**
   - Go to Broker Connection
   - Click "Reconnect"
   - Complete login again

2. **Set Up Daily Reconnection**
   - Connect before 9:00 AM IST
   - Tokens last 12 hours

---

## Authentication Issues

### Wrong Password

**Symptoms:**
- "Invalid credentials" on broker page
- Multiple failed attempts

**Solutions:**

1. Reset password on broker's website
2. Ensure caps lock is off
3. Use "Forgot Password" feature

### 2FA Not Working

**Symptoms:**
- "Invalid OTP" error
- 2FA code rejected

**Solutions:**

1. **Sync Time**
   - Enable automatic time on phone
   - Restart the authenticator app

2. **Use Fresh Code**
   - Wait for new code generation
   - Enter immediately when generated

3. **Check App Version**
   - Update broker mobile app
   - Try uninstall/reinstall

---

## Trading Issues

### Orders Not Executing

**Symptoms:**
- Strategy running but no orders
- "Order rejected" messages

**Causes & Solutions:**

| Cause | Solution |
|-------|----------|
| Insufficient margin | Add funds to broker account |
| Market closed | Wait for market hours |
| Circuit breaker | Stock hit price limits |
| Invalid symbol | Check symbol format |

### Wrong Order Quantity

**Symptoms:**
- Partial fills
- Quantity mismatch

**Solutions:**

1. Check lot size for F&O
2. Verify minimum order quantity
3. Review strategy position sizing

---

## Data Issues

### No Market Data

**Symptoms:**
- Prices not updating
- "Data unavailable" message

**Solutions:**

1. **Check Market Hours**
   - Data only during market hours
   - Pre-market starts at 9:00 AM

2. **Verify Connection**
   - Reconnect to broker
   - Check WebSocket status

3. **Check Symbol Validity**
   - Ensure symbol is correct
   - Some symbols may be delisted

### Delayed Quotes

**Symptoms:**
- Prices seem outdated
- Large price jumps

**Solutions:**

1. Check internet latency
2. Refresh the page
3. Verify real-time data subscription

---

## Performance Issues

### Slow Connection

**Symptoms:**
- Data updates slowly
- High latency in order execution

**Solutions:**

1. **Network Optimization**
   - Use wired connection
   - Close bandwidth-heavy apps
   - Reduce browser tabs

2. **Browser Optimization**
   - Clear cache
   - Update browser
   - Disable unused extensions

---

## Error Messages

### Common Error Codes

| Error Code | Meaning | Solution |
|------------|---------|----------|
| `AUTH_001` | Authentication failed | Re-login to broker |
| `AUTH_002` | Token expired | Reconnect broker |
| `ORD_001` | Order rejected | Check margin/limits |
| `ORD_002` | Invalid symbol | Verify symbol format |
| `CON_001` | Connection lost | Check internet |
| `CON_002` | Broker unavailable | Check broker status |

---

## Getting Help

If issues persist:

1. **Gather Information**
   - Error messages
   - Browser console logs
   - Time of occurrence

2. **Contact Support**
   - Email: support@algotrading.com
   - Include screenshots
   - Describe steps to reproduce

---

## Related Topics

- [Fyers Setup](fyers.md)
- [Broker Connection Overview](index.md)

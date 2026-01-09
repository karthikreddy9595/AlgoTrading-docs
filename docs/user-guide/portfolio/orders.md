# Orders

Track all orders placed by your strategies.

---

## Orders View

Navigate to **Portfolio** > **Orders**.

### Order Table

| Time | Order ID | Symbol | Type | Side | Qty | Price | Status |
|------|----------|--------|------|------|-----|-------|--------|
| 10:45:33 | ORD001 | RELIANCE | Market | Buy | 10 | - | Filled |
| 10:45:35 | ORD002 | RELIANCE | SL | Sell | 10 | 2793 | Open |
| 11:23:16 | ORD003 | TCS | Market | Buy | 5 | - | Filled |

---

## Order Statuses

| Status | Description | Color |
|--------|-------------|-------|
| **Pending** | Submitted, waiting | 🟡 |
| **Open** | Active in market | 🔵 |
| **Filled** | Completely executed | 🟢 |
| **Partial** | Partially filled | 🟣 |
| **Rejected** | Rejected by broker | 🔴 |
| **Cancelled** | User/system cancelled | ⚪ |

---

## Order Types

| Type | Description |
|------|-------------|
| **Market** | Execute immediately at current price |
| **Limit** | Execute only at specified price or better |
| **SL** | Stop Loss - triggers when price reaches level |
| **SL-M** | Stop Loss Market - market order on trigger |

---

## Order Details

Click any order to view details:

```
Order Details - ORD001
═══════════════════════════════════════

Order ID:       ORD001
Broker ID:      FY1234567890
Strategy:       SMA RSI Crossover
Subscription:   SUB_001

Symbol:         NSE:RELIANCE
Type:           Market
Side:           Buy
Quantity:       10

Status:         Filled
Fill Price:     ₹2,850.50
Fill Time:      10:45:35

Reason:         MA Crossover Signal
```

---

## Order Filters

### By Status
- All Orders
- Open Orders
- Filled Orders
- Pending Orders
- Rejected Orders

### By Time
- Today
- This Week
- This Month
- Custom Range

### By Strategy
Select specific strategy subscription.

---

## Managing Orders

### Cancel Open Order

1. Find the open order
2. Click **Cancel**
3. Confirm cancellation

!!! note
    Only pending/open orders can be cancelled. Filled orders cannot be reversed.

### Modify Order

Some orders can be modified:

1. Click **Modify**
2. Change price/quantity
3. Submit modification

---

## Order History Export

Export orders as CSV:

1. Apply filters
2. Click **Export**
3. Choose format (CSV)
4. Download file

---

## Common Issues

### Order Rejected

| Reason | Solution |
|--------|----------|
| Insufficient margin | Add funds |
| Invalid price | Check price limits |
| Market closed | Wait for market hours |
| Circuit breaker | Stock at limit |

### Order Stuck Pending

- Check broker connection
- Verify market is open
- Contact support if persists

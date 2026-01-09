# Exporting Data

Export your trading data for analysis or records.

---

## Export Options

### Trade History

Export completed trades:

**Fields included:**
- Trade ID
- Date/Time
- Symbol
- Side (Long/Short)
- Entry/Exit prices
- Quantity
- P&L
- Strategy name

### Order History

Export all orders:

**Fields included:**
- Order ID
- Timestamp
- Symbol
- Type
- Side
- Quantity
- Price
- Status

### Portfolio Snapshot

Current portfolio state:

**Fields included:**
- Positions
- Holdings
- P&L summary
- Account value

---

## Export Formats

### CSV

Best for spreadsheet analysis.

```csv
trade_id,date,symbol,side,entry,exit,qty,pnl
1,2025-01-15,RELIANCE,Long,2850,2920,10,700
2,2025-01-16,TCS,Long,3520,3480,5,-200
```

### PDF

Best for printing and sharing.

Includes formatted tables and charts.

### JSON

Best for developers.

```json
{
  "trades": [
    {"id": 1, "symbol": "RELIANCE", "pnl": 700}
  ]
}
```

---

## How to Export

1. Navigate to relevant section
2. Apply filters (date, strategy, etc.)
3. Click **Export**
4. Select format
5. Download file

---

## Tax Export

Generate tax-ready report:

1. Go to **Reports** > **Tax Report**
2. Select financial year
3. Generate report

Includes:
- STCG/LTCG breakdown
- STT paid
- Total P&L

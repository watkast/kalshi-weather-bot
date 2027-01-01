# Range-Scalp Bot

*Updated Fri Jan 01 18:33 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 109712 | 95709 | 14003 (291) | 3 | $-29492.30 | -4.3% |
| **+10¢** | 81114 | 64702 | 16412 (362) | 6 | $-28085.92 | -5.5% |
| **+15¢** | 67812 | 50168 | 17644 (457) | 7 | $-25229.99 | -5.9% |
| **+20¢** | 60342 | 41799 | 18543 (560) | 8 | $-22573.25 | -6.0% |
| **+10¢ (15¢ stop)** | 131866 | 131470 | 396 (239) | 5 | $-46419.76 | -5.6% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 01-01 18:33 | +5 | BNB | UP | 0.48 | 0.61 | 0.95 |
| 01-01 18:33 | +10 stop | XRP | DOWN | 0.65 | open |  |
| 01-01 18:33 | +20 | XRP | DOWN | 0.66 | open |  |
| 01-01 18:33 | +15 | XRP | DOWN | 0.66 | open |  |
| 01-01 18:33 | +10 | XRP | DOWN | 0.66 | open |  |
| 01-01 18:33 | +5 | XRP | DOWN | 0.66 | open |  |
| 01-01 18:33 | +10 stop | NEAR | UP | 0.56 | open |  |
| 01-01 18:33 | +10 | NEAR | UP | 0.56 | open |  |
| 01-01 18:33 | +5 | NEAR | UP | 0.56 | 0.64 | 0.45 |
| 01-01 18:32 | +20 | NEAR | UP | 0.65 | open |  |
| 01-01 18:32 | +15 | NEAR | UP | 0.65 | open |  |
| 01-01 18:32 | +10 stop | HYPE | UP | 0.65 | open |  |
| 01-01 18:32 | +20 | HYPE | UP | 0.65 | open |  |
| 01-01 18:32 | +15 | HYPE | UP | 0.65 | open |  |
| 01-01 18:32 | +10 | HYPE | UP | 0.65 | open |  |
| 01-01 18:32 | +5 | HYPE | UP | 0.65 | open |  |
| 01-01 18:32 | +10 stop | NEAR | UP | 0.59 | 0.69 | 0.68 |
| 01-01 18:32 | +10 | NEAR | UP | 0.59 | 0.69 | 0.68 |
| 01-01 18:32 | +10 stop | BNB | UP | 0.57 | open |  |
| 01-01 18:32 | +20 | BNB | UP | 0.57 | open |  |
| 01-01 18:32 | +15 | BNB | UP | 0.57 | open |  |
| 01-01 18:32 | +10 | BNB | UP | 0.57 | open |  |
| 01-01 18:32 | +5 | BNB | UP | 0.57 | 0.63 | 0.25 |
| 01-01 18:32 | +5 | NEAR | UP | 0.64 | 0.69 | 0.18 |
| 01-01 18:31 | +10 stop | BTC | UP | 0.53 | open |  |
| 01-01 18:31 | +20 | BTC | UP | 0.52 | open |  |
| 01-01 18:31 | +15 | BTC | UP | 0.52 | open |  |
| 01-01 18:31 | +10 | BTC | UP | 0.52 | open |  |
| 01-01 18:31 | +5 | BTC | UP | 0.52 | open |  |
| 01-01 18:31 | +10 stop | NEAR | UP | 0.47 | 0.61 | 1.05 |
| 01-01 18:31 | +20 | NEAR | UP | 0.47 | 0.67 | 1.66 |
| 01-01 18:31 | +15 | NEAR | UP | 0.48 | 0.67 | 1.56 |
| 01-01 18:31 | +10 | NEAR | UP | 0.48 | 0.61 | 0.95 |
| 01-01 18:31 | +5 | NEAR | UP | 0.48 | 0.54 | 0.24 |
| 01-01 18:31 | +10 stop | ZEC | UP | 0.61 | 0.73 | 0.89 |
| 01-01 18:31 | +20 | ZEC | UP | 0.60 | open |  |
| 01-01 18:31 | +15 | ZEC | UP | 0.60 | 0.75 | 1.19 |
| 01-01 18:31 | +10 | ZEC | UP | 0.60 | 0.73 | 0.99 |
| 01-01 18:31 | +5 | ZEC | UP | 0.60 | 0.73 | 0.99 |
| 01-01 18:31 | +10 stop | DOGE | DOWN | 0.56 | 0.67 | 0.76 |

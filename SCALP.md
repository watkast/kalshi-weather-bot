# Range-Scalp Bot

*Updated Sun Dec 27 19:46 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 103709 | 90531 | 13178 (270) | 4 | $-27490.58 | -4.2% |
| **+10¢** | 76646 | 61191 | 15455 (329) | 4 | $-26258.68 | -5.5% |
| **+15¢** | 64103 | 47499 | 16604 (413) | 4 | $-23413.95 | -5.8% |
| **+20¢** | 57028 | 39555 | 17473 (513) | 4 | $-21068.44 | -5.9% |
| **+10¢ (15¢ stop)** | 124746 | 124379 | 367 (219) | 4 | $-44275.85 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-27 19:45 | +10 stop | BNB | UP | 0.60 | open |  |
| 12-27 19:45 | +20 | BNB | UP | 0.60 | open |  |
| 12-27 19:45 | +15 | BNB | UP | 0.60 | open |  |
| 12-27 19:45 | +10 | BNB | UP | 0.60 | open |  |
| 12-27 19:45 | +5 | BNB | UP | 0.60 | open |  |
| 12-27 19:45 | +10 stop | BTC | UP | 0.62 | open |  |
| 12-27 19:45 | +20 | BTC | UP | 0.62 | open |  |
| 12-27 19:45 | +15 | BTC | UP | 0.63 | open |  |
| 12-27 19:45 | +10 | BTC | UP | 0.63 | open |  |
| 12-27 19:45 | +5 | BTC | UP | 0.63 | open |  |
| 12-27 19:45 | +10 stop | DOGE | UP | 0.68 | open |  |
| 12-27 19:45 | +20 | DOGE | UP | 0.68 | open |  |
| 12-27 19:45 | +15 | DOGE | UP | 0.68 | open |  |
| 12-27 19:45 | +10 | DOGE | UP | 0.68 | open |  |
| 12-27 19:45 | +5 | DOGE | UP | 0.68 | open |  |
| 12-27 19:45 | +10 stop | XRP | DOWN | 0.58 | open |  |
| 12-27 19:45 | +20 | XRP | DOWN | 0.58 | open |  |
| 12-27 19:45 | +15 | XRP | DOWN | 0.58 | open |  |
| 12-27 19:45 | +10 | XRP | DOWN | 0.58 | open |  |
| 12-27 19:45 | +5 | XRP | DOWN | 0.58 | open |  |
| 12-27 19:41 | +10 stop | NEAR | UP | 0.58 | 0.43 | -1.86 |
| 12-27 19:41 | +10 stop | HYPE | DOWN | 0.35 | 0.55 | 1.66 |
| 12-27 19:41 | +20 | HYPE | DOWN | 0.35 | 0.55 | 1.66 |
| 12-27 19:41 | +15 | HYPE | DOWN | 0.35 | 0.55 | 1.66 |
| 12-27 19:41 | +10 | HYPE | DOWN | 0.35 | 0.55 | 1.66 |
| 12-27 19:41 | +5 | HYPE | DOWN | 0.34 | 0.55 | 1.76 |
| 12-27 19:40 | +10 stop | XRP | DOWN | 0.54 | 0.65 | 0.76 |
| 12-27 19:40 | +5 | XRP | DOWN | 0.52 | 0.65 | 0.96 |
| 12-27 19:39 | +5 | ZEC | UP | 0.66 | 0.71 | 0.19 |
| 12-27 19:39 | +10 stop | ZEC | UP | 0.61 | 0.71 | 0.68 |
| 12-27 19:39 | +10 | ZEC | UP | 0.61 | 0.71 | 0.68 |
| 12-27 19:39 | +5 | ZEC | UP | 0.61 | 0.68 | 0.37 |
| 12-27 19:37 | +5 | XRP | DOWN | 0.62 | 0.74 | 0.89 |
| 12-27 19:37 | +10 stop | DOGE | DOWN | 0.70 | 0.83 | 1.05 |
| 12-27 19:37 | +20 | DOGE | DOWN | 0.70 | 0.92 | 1.97 |
| 12-27 19:37 | +15 | DOGE | DOWN | 0.70 | 0.86 | 1.36 |
| 12-27 19:37 | +10 | DOGE | DOWN | 0.70 | 0.83 | 1.05 |
| 12-27 19:37 | +5 | DOGE | DOWN | 0.70 | 0.75 | 0.21 |
| 12-27 19:37 | +10 stop | NEAR | UP | 0.48 | 0.58 | 0.64 |
| 12-27 19:37 | +20 | XRP | DOWN | 0.65 | 0.89 | 2.17 |

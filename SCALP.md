# Range-Scalp Bot

*Updated Tue Dec 22 03:25 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 95540 | 83350 | 12190 (250) | 2 | $-25579.92 | -4.3% |
| **+10¢** | 70763 | 56503 | 14260 (306) | 2 | $-24182.23 | -5.4% |
| **+15¢** | 59221 | 43880 | 15341 (390) | 2 | $-21661.30 | -5.8% |
| **+20¢** | 52663 | 36529 | 16134 (480) | 3 | $-19504.46 | -5.9% |
| **+10¢ (15¢ stop)** | 115341 | 115010 | 331 (199) | 1 | $-41637.19 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-22 03:24 | +10 stop | HYPE | DOWN | 0.65 | open |  |
| 12-22 03:23 | +5 | HYPE | DOWN | 0.69 | open |  |
| 12-22 03:22 | +10 stop | HYPE | DOWN | 0.61 | 0.72 | 0.78 |
| 12-22 03:22 | +5 | HYPE | DOWN | 0.61 | 0.66 | 0.17 |
| 12-22 03:22 | +10 stop | NEAR | DOWN | 0.60 | 0.74 | 1.09 |
| 12-22 03:19 | +10 stop | NEAR | DOWN | 0.68 | 0.78 | 0.71 |
| 12-22 03:17 | +5 | XRP | DOWN | 0.64 | 0.71 | 0.39 |
| 12-22 03:17 | +10 stop | XRP | DOWN | 0.61 | 0.71 | 0.68 |
| 12-22 03:17 | +20 | XRP | DOWN | 0.61 | 0.82 | 1.82 |
| 12-22 03:17 | +15 | XRP | DOWN | 0.61 | 0.82 | 1.82 |
| 12-22 03:17 | +10 | XRP | DOWN | 0.61 | 0.71 | 0.68 |
| 12-22 03:17 | +5 | XRP | DOWN | 0.61 | 0.69 | 0.48 |
| 12-22 03:17 | +10 stop | HYPE | DOWN | 0.66 | 0.78 | 0.91 |
| 12-22 03:16 | +10 stop | BTC | DOWN | 0.64 | 0.85 | 1.84 |
| 12-22 03:16 | +15 | BTC | DOWN | 0.64 | 0.85 | 1.84 |
| 12-22 03:16 | +10 | BTC | DOWN | 0.64 | 0.85 | 1.84 |
| 12-22 03:16 | +5 | BTC | DOWN | 0.64 | 0.69 | 0.18 |
| 12-22 03:16 | +10 stop | DOGE | DOWN | 0.68 | 0.78 | 0.71 |
| 12-22 03:16 | +20 | DOGE | DOWN | 0.68 | 0.89 | 1.87 |
| 12-22 03:16 | +15 | DOGE | DOWN | 0.68 | 0.84 | 1.34 |
| 12-22 03:16 | +10 | DOGE | DOWN | 0.68 | 0.78 | 0.71 |
| 12-22 03:16 | +5 | DOGE | DOWN | 0.68 | 0.76 | 0.51 |
| 12-22 03:16 | +10 stop | NEAR | UP | 0.67 | 0.49 | -2.14 |
| 12-22 03:16 | +20 | NEAR | UP | 0.67 | open |  |
| 12-22 03:16 | +15 | NEAR | UP | 0.67 | open |  |
| 12-22 03:16 | +10 | NEAR | UP | 0.67 | open |  |
| 12-22 03:16 | +5 | NEAR | UP | 0.67 | open |  |
| 12-22 03:16 | +10 stop | ZEC | DOWN | 0.63 | 0.79 | 1.31 |
| 12-22 03:16 | +20 | ZEC | DOWN | 0.63 | 0.84 | 1.83 |
| 12-22 03:16 | +15 | ZEC | DOWN | 0.63 | 0.79 | 1.31 |
| 12-22 03:16 | +10 | ZEC | DOWN | 0.63 | 0.79 | 1.31 |
| 12-22 03:16 | +5 | ZEC | DOWN | 0.63 | 0.79 | 1.31 |
| 12-22 03:16 | +5 | HYPE | DOWN | 0.66 | 0.73 | 0.40 |
| 12-22 03:16 | +10 stop | BTC | UP | 0.39 | 0.55 | 1.25 |
| 12-22 03:16 | +20 | BTC | UP | 0.39 | open |  |
| 12-22 03:16 | +15 | BTC | UP | 0.40 | 0.55 | 1.15 |
| 12-22 03:16 | +10 | BTC | UP | 0.40 | 0.55 | 1.15 |
| 12-22 03:16 | +5 | BTC | UP | 0.40 | 0.55 | 1.15 |
| 12-22 03:16 | +10 stop | BNB | DOWN | 0.71 | 0.85 | 1.16 |
| 12-22 03:16 | +20 | BNB | DOWN | 0.68 | 0.93 | 2.30 |

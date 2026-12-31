# Range-Scalp Bot

*Updated Thu Dec 31 13:43 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 108260 | 94454 | 13806 (284) | 4 | $-29054.21 | -4.3% |
| **+10¢** | 80025 | 63839 | 16186 (354) | 4 | $-27696.35 | -5.5% |
| **+15¢** | 66919 | 49521 | 17398 (446) | 5 | $-24835.07 | -5.9% |
| **+20¢** | 59540 | 41242 | 18298 (548) | 5 | $-22331.64 | -6.0% |
| **+10¢ (15¢ stop)** | 130125 | 129735 | 390 (235) | 0 | $-45955.45 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-31 13:43 | +10 stop | DOGE | UP | 0.60 | 0.40 | -2.34 |
| 12-31 13:43 | +10 | DOGE | UP | 0.65 | open |  |
| 12-31 13:43 | +5 | DOGE | UP | 0.65 | open |  |
| 12-31 13:42 | +10 stop | HYPE | UP | 0.52 | 0.63 | 0.75 |
| 12-31 13:42 | +10 stop | DOGE | UP | 0.57 | 0.68 | 0.76 |
| 12-31 13:42 | +15 | DOGE | UP | 0.57 | open |  |
| 12-31 13:42 | +10 | DOGE | UP | 0.57 | 0.68 | 0.76 |
| 12-31 13:42 | +5 | DOGE | UP | 0.57 | 0.68 | 0.76 |
| 12-31 13:41 | +5 | HYPE | DOWN | 0.60 | open |  |
| 12-31 13:41 | +10 stop | BTC | DOWN | 0.46 | 0.60 | 1.05 |
| 12-31 13:41 | +15 | BTC | DOWN | 0.46 | 0.64 | 1.45 |
| 12-31 13:41 | +10 | BTC | DOWN | 0.47 | 0.60 | 0.95 |
| 12-31 13:41 | +5 | BTC | DOWN | 0.47 | 0.60 | 0.95 |
| 12-31 13:41 | +5 | DOGE | UP | 0.70 | 0.75 | 0.21 |
| 12-31 13:41 | +10 stop | HYPE | DOWN | 0.64 | 0.42 | -2.55 |
| 12-31 13:41 | +10 | HYPE | DOWN | 0.63 | open |  |
| 12-31 13:41 | +5 | HYPE | DOWN | 0.63 | 0.69 | 0.28 |
| 12-31 13:41 | +10 stop | ZEC | UP | 0.68 | 0.44 | -2.74 |
| 12-31 13:41 | +10 | ZEC | UP | 0.67 | 0.82 | 1.24 |
| 12-31 13:41 | +5 | ZEC | UP | 0.67 | 0.82 | 1.24 |
| 12-31 13:40 | +10 stop | DOGE | DOWN | 0.57 | 0.32 | -2.84 |
| 12-31 13:40 | +5 | DOGE | DOWN | 0.57 | 0.64 | 0.35 |
| 12-31 13:39 | +5 | ETH | DOWN | 0.61 | 0.66 | 0.17 |
| 12-31 13:39 | +5 | DOGE | DOWN | 0.45 | 0.61 | 1.25 |
| 12-31 13:38 | +10 stop | DOGE | DOWN | 0.68 | 0.46 | -2.52 |
| 12-31 13:38 | +10 stop | ETH | UP | 0.48 | 0.33 | -1.84 |
| 12-31 13:38 | +20 | ETH | UP | 0.48 | 0.74 | 2.28 |
| 12-31 13:38 | +15 | ETH | UP | 0.48 | 0.74 | 2.28 |
| 12-31 13:38 | +5 | ETH | UP | 0.48 | 0.57 | 0.54 |
| 12-31 13:37 | +10 stop | XRP | UP | 0.57 | 0.69 | 0.87 |
| 12-31 13:36 | +10 stop | DOGE | UP | 0.69 | 0.49 | -2.33 |
| 12-31 13:36 | +20 | DOGE | UP | 0.69 | open |  |
| 12-31 13:36 | +10 | DOGE | UP | 0.69 | 0.83 | 1.15 |
| 12-31 13:36 | +10 stop | BTC | UP | 0.54 | 0.32 | -2.54 |
| 12-31 13:36 | +10 stop | HYPE | UP | 0.61 | 0.29 | -3.52 |
| 12-31 13:36 | +10 stop | ZEC | UP | 0.70 | 0.45 | -2.83 |
| 12-31 13:35 | +15 | DOGE | UP | 0.61 | 0.83 | 1.93 |
| 12-31 13:35 | +10 | DOGE | UP | 0.62 | 0.72 | 0.68 |
| 12-31 13:35 | +10 stop | NEAR | DOWN | 0.60 | 0.73 | 0.99 |
| 12-31 13:35 | +10 stop | XRP | UP | 0.63 | 0.76 | 1.00 |

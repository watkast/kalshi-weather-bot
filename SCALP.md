# Range-Scalp Bot

*Updated Thu Dec 17 20:29 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 88832 | 77469 | 11363 (229) | 2 | $-23995.27 | -4.3% |
| **+10¢** | 65899 | 52615 | 13284 (285) | 3 | $-22564.55 | -5.4% |
| **+15¢** | 55164 | 40872 | 14292 (362) | 3 | $-20257.27 | -5.9% |
| **+20¢** | 49095 | 34066 | 15029 (443) | 3 | $-18237.95 | -5.9% |
| **+10¢ (15¢ stop)** | 107535 | 107231 | 304 (185) | 0 | $-39131.79 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-17 20:26 | +10 stop | DOGE | UP | 0.48 | 0.66 | 1.46 |
| 12-17 20:26 | +15 | DOGE | UP | 0.49 | 0.66 | 1.36 |
| 12-17 20:26 | +10 | DOGE | UP | 0.49 | 0.66 | 1.36 |
| 12-17 20:26 | +5 | DOGE | UP | 0.49 | 0.66 | 1.36 |
| 12-17 20:26 | +10 stop | HYPE | UP | 0.61 | 0.77 | 1.30 |
| 12-17 20:25 | +10 stop | ZEC | UP | 0.31 | 0.54 | 1.97 |
| 12-17 20:23 | +10 stop | HYPE | UP | 0.62 | 0.73 | 0.79 |
| 12-17 20:23 | +10 stop | DOGE | UP | 0.62 | 0.77 | 1.20 |
| 12-17 20:23 | +20 | DOGE | UP | 0.65 | 0.92 | 2.49 |
| 12-17 20:23 | +15 | DOGE | UP | 0.65 | 0.82 | 1.43 |
| 12-17 20:23 | +10 | DOGE | UP | 0.65 | 0.77 | 0.91 |
| 12-17 20:23 | +5 | DOGE | UP | 0.65 | 0.77 | 0.91 |
| 12-17 20:23 | +10 stop | ZEC | UP | 0.70 | 0.52 | -2.13 |
| 12-17 20:23 | +15 | ZEC | UP | 0.71 | open |  |
| 12-17 20:23 | +10 | ZEC | UP | 0.71 | open |  |
| 12-17 20:23 | +5 | ZEC | UP | 0.71 | open |  |
| 12-17 20:22 | +10 stop | NEAR | UP | 0.63 | 0.73 | 0.69 |
| 12-17 20:22 | +5 | NEAR | UP | 0.63 | 0.69 | 0.28 |
| 12-17 20:21 | +10 stop | HYPE | DOWN | 0.45 | 0.56 | 0.74 |
| 12-17 20:21 | +10 | ETH | UP | 0.69 | 0.80 | 0.83 |
| 12-17 20:20 | +10 stop | ETH | UP | 0.71 | 0.83 | 0.95 |
| 12-17 20:20 | +5 | ETH | UP | 0.71 | 0.80 | 0.63 |
| 12-17 20:20 | +10 stop | NEAR | UP | 0.57 | 0.70 | 0.97 |
| 12-17 20:20 | +5 | NEAR | UP | 0.57 | 0.70 | 0.97 |
| 12-17 20:19 | +5 | HYPE | DOWN | 0.67 | open |  |
| 12-17 20:19 | +10 stop | ETH | DOWN | 0.61 | 0.36 | -2.84 |
| 12-17 20:18 | +10 stop | HYPE | DOWN | 0.62 | 0.43 | -2.25 |
| 12-17 20:18 | +5 | HYPE | DOWN | 0.62 | 0.67 | 0.17 |
| 12-17 20:18 | +5 | NEAR | DOWN | 0.53 | 0.61 | 0.45 |
| 12-17 20:18 | +10 stop | ETH | UP | 0.57 | 0.35 | -2.54 |
| 12-17 20:18 | +20 | ETH | UP | 0.57 | 0.80 | 2.00 |
| 12-17 20:18 | +15 | ETH | UP | 0.57 | 0.80 | 2.00 |
| 12-17 20:18 | +10 | ETH | UP | 0.57 | 0.67 | 0.66 |
| 12-17 20:18 | +5 | ETH | UP | 0.57 | 0.63 | 0.25 |
| 12-17 20:16 | +10 stop | ZEC | UP | 0.62 | 0.72 | 0.68 |
| 12-17 20:16 | +20 | ZEC | UP | 0.62 | open |  |
| 12-17 20:16 | +15 | ZEC | UP | 0.62 | 0.79 | 1.41 |
| 12-17 20:16 | +10 | ZEC | UP | 0.62 | 0.72 | 0.68 |
| 12-17 20:16 | +5 | ZEC | UP | 0.62 | 0.72 | 0.68 |
| 12-17 20:16 | +10 stop | NEAR | DOWN | 0.56 | 0.40 | -1.95 |

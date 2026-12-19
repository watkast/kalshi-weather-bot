# Range-Scalp Bot

*Updated Sat Dec 19 03:15 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 90917 | 79319 | 11598 (235) | 2 | $-24334.20 | -4.3% |
| **+10¢** | 67419 | 53852 | 13567 (292) | 2 | $-22884.49 | -5.4% |
| **+15¢** | 56443 | 41839 | 14604 (373) | 3 | $-20532.78 | -5.8% |
| **+20¢** | 50222 | 34871 | 15351 (457) | 4 | $-18390.00 | -5.8% |
| **+10¢ (15¢ stop)** | 109947 | 109638 | 309 (188) | 0 | $-39846.71 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-19 03:12 | +10 stop | DOGE | UP | 0.41 | 0.65 | 2.07 |
| 12-19 03:11 | +10 stop | ZEC | DOWN | 0.61 | 0.81 | 1.73 |
| 12-19 03:10 | +10 stop | XRP | UP | 0.53 | 0.80 | 2.40 |
| 12-19 03:10 | +10 stop | DOGE | DOWN | 0.65 | 0.49 | -1.94 |
| 12-19 03:10 | +10 | DOGE | DOWN | 0.65 | 0.80 | 1.22 |
| 12-19 03:10 | +5 | DOGE | DOWN | 0.65 | 0.80 | 1.22 |
| 12-19 03:10 | +10 stop | HYPE | UP | 0.71 | 0.87 | 1.38 |
| 12-19 03:10 | +10 | HYPE | UP | 0.68 | 0.80 | 0.92 |
| 12-19 03:10 | +5 | HYPE | UP | 0.68 | 0.75 | 0.40 |
| 12-19 03:09 | +10 stop | BTC | UP | 0.59 | 0.70 | 0.78 |
| 12-19 03:09 | +5 | XRP | DOWN | 0.62 | 0.82 | 1.72 |
| 12-19 03:09 | +10 stop | HYPE | DOWN | 0.47 | 0.64 | 1.35 |
| 12-19 03:09 | +10 | HYPE | DOWN | 0.47 | 0.64 | 1.35 |
| 12-19 03:09 | +5 | HYPE | DOWN | 0.48 | 0.64 | 1.26 |
| 12-19 03:09 | +10 stop | XRP | DOWN | 0.66 | 0.45 | -2.43 |
| 12-19 03:08 | +10 stop | SOL | UP | 0.53 | 0.64 | 0.75 |
| 12-19 03:07 | +10 stop | XRP | UP | 0.54 | 0.33 | -2.44 |
| 12-19 03:07 | +5 | ZEC | UP | 0.66 | open |  |
| 12-19 03:06 | +10 stop | NEAR | UP | 0.70 | 0.50 | -2.33 |
| 12-19 03:06 | +10 stop | BTC | UP | 0.70 | 0.52 | -2.13 |
| 12-19 03:06 | +20 | BTC | UP | 0.70 | open |  |
| 12-19 03:06 | +15 | BTC | UP | 0.70 | 0.87 | 1.47 |
| 12-19 03:06 | +10 | BTC | UP | 0.71 | 0.87 | 1.37 |
| 12-19 03:06 | +5 | BTC | UP | 0.70 | 0.79 | 0.63 |
| 12-19 03:05 | +10 stop | NEAR | DOWN | 0.66 | 0.48 | -2.14 |
| 12-19 03:05 | +10 | NEAR | DOWN | 0.66 | 0.79 | 1.02 |
| 12-19 03:05 | +5 | NEAR | DOWN | 0.66 | 0.79 | 1.02 |
| 12-19 03:05 | +10 stop | XRP | DOWN | 0.61 | 0.42 | -2.25 |
| 12-19 03:05 | +20 | XRP | DOWN | 0.61 | 0.82 | 1.82 |
| 12-19 03:05 | +15 | XRP | DOWN | 0.61 | 0.82 | 1.82 |
| 12-19 03:05 | +10 | XRP | DOWN | 0.61 | 0.82 | 1.82 |
| 12-19 03:05 | +5 | XRP | DOWN | 0.61 | 0.68 | 0.37 |
| 12-19 03:05 | +10 stop | ZEC | UP | 0.62 | 0.27 | -3.81 |
| 12-19 03:05 | +10 stop | DOGE | DOWN | 0.59 | 0.78 | 1.60 |
| 12-19 03:05 | +10 | DOGE | DOWN | 0.59 | 0.78 | 1.60 |
| 12-19 03:05 | +5 | DOGE | DOWN | 0.59 | 0.78 | 1.60 |
| 12-19 03:05 | +10 stop | HYPE | DOWN | 0.57 | 0.70 | 0.93 |
| 12-19 03:05 | +10 | HYPE | DOWN | 0.57 | 0.70 | 0.93 |
| 12-19 03:05 | +5 | HYPE | DOWN | 0.57 | 0.64 | 0.31 |
| 12-19 03:04 | +10 stop | SOL | DOWN | 0.54 | 0.27 | -3.02 |

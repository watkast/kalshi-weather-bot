# Range-Scalp Bot

*Updated Sun Dec 20 23:10 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 93894 | 81903 | 11991 (246) | 0 | $-25192.79 | -4.3% |
| **+10¢** | 69588 | 55550 | 14038 (303) | 0 | $-23875.61 | -5.5% |
| **+15¢** | 58239 | 43143 | 15096 (385) | 0 | $-21380.21 | -5.9% |
| **+20¢** | 51796 | 35926 | 15870 (470) | 0 | $-19254.26 | -5.9% |
| **+10¢ (15¢ stop)** | 113465 | 113137 | 328 (198) | 0 | $-41098.13 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-20 22:53 | +10 stop | HYPE | DOWN | 0.68 | 0.79 | 0.82 |
| 12-20 22:53 | +5 | HYPE | DOWN | 0.68 | 0.79 | 0.82 |
| 12-20 22:51 | +5 | HYPE | DOWN | 0.57 | 0.69 | 0.87 |
| 12-20 22:51 | +10 stop | ZEC | DOWN | 0.63 | 0.79 | 1.31 |
| 12-20 22:51 | +20 | ZEC | DOWN | 0.63 | 0.84 | 1.83 |
| 12-20 22:51 | +15 | ZEC | DOWN | 0.64 | 0.79 | 1.23 |
| 12-20 22:51 | +10 | ZEC | DOWN | 0.64 | 0.79 | 1.23 |
| 12-20 22:51 | +5 | ZEC | DOWN | 0.64 | 0.79 | 1.23 |
| 12-20 22:50 | +10 stop | HYPE | DOWN | 0.64 | 0.48 | -1.95 |
| 12-20 22:50 | +20 | HYPE | DOWN | 0.64 | 0.88 | 2.15 |
| 12-20 22:50 | +15 | HYPE | DOWN | 0.64 | 0.79 | 1.21 |
| 12-20 22:50 | +10 | HYPE | DOWN | 0.64 | 0.79 | 1.17 |
| 12-20 22:50 | +5 | HYPE | DOWN | 0.64 | 0.69 | 0.18 |
| 12-20 22:49 | +10 stop | NEAR | DOWN | 0.63 | 0.82 | 1.65 |
| 12-20 22:49 | +20 | NEAR | DOWN | 0.63 | 0.83 | 1.76 |
| 12-20 22:49 | +15 | NEAR | DOWN | 0.63 | 0.82 | 1.65 |
| 12-20 22:49 | +10 | NEAR | DOWN | 0.62 | 0.82 | 1.67 |
| 12-20 22:49 | +5 | NEAR | DOWN | 0.64 | 0.82 | 1.52 |
| 12-20 22:47 | +10 stop | ZEC | UP | 0.34 | 0.56 | 1.86 |
| 12-20 22:47 | +20 | ZEC | UP | 0.34 | 0.56 | 1.86 |
| 12-20 22:47 | +15 | ZEC | UP | 0.36 | 0.56 | 1.65 |
| 12-20 22:47 | +10 | ZEC | UP | 0.37 | 0.56 | 1.55 |
| 12-20 22:47 | +5 | ZEC | UP | 0.41 | 0.56 | 1.15 |
| 12-20 22:47 | +10 stop | SOL | UP | 0.37 | 0.57 | 1.65 |
| 12-20 22:47 | +20 | SOL | UP | 0.37 | 0.57 | 1.65 |
| 12-20 22:47 | +15 | SOL | UP | 0.37 | 0.57 | 1.65 |
| 12-20 22:47 | +10 | SOL | UP | 0.37 | 0.57 | 1.65 |
| 12-20 22:47 | +5 | SOL | UP | 0.37 | 0.57 | 1.65 |
| 12-20 22:46 | +10 stop | BTC | UP | 0.59 | 0.34 | -2.83 |
| 12-20 22:46 | +20 | BTC | UP | 0.59 | no | -6.07 |
| 12-20 22:46 | +15 | BTC | UP | 0.59 | no | -6.07 |
| 12-20 22:46 | +10 | BTC | UP | 0.59 | no | -6.07 |
| 12-20 22:46 | +5 | BTC | UP | 0.59 | no | -6.07 |
| 12-20 22:46 | +10 stop | DOGE | DOWN | 0.63 | 0.73 | 0.69 |
| 12-20 22:46 | +20 | DOGE | DOWN | 0.63 | 0.90 | 2.46 |
| 12-20 22:46 | +15 | DOGE | DOWN | 0.63 | 0.90 | 2.46 |
| 12-20 22:46 | +10 | DOGE | DOWN | 0.63 | 0.73 | 0.69 |
| 12-20 22:46 | +5 | DOGE | DOWN | 0.63 | 0.73 | 0.69 |
| 12-20 22:46 | +10 stop | NEAR | DOWN | 0.60 | 0.80 | 1.71 |
| 12-20 22:46 | +20 | NEAR | DOWN | 0.60 | 0.80 | 1.71 |

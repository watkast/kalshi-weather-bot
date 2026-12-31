# Range-Scalp Bot

*Updated Thu Dec 31 05:23 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 107832 | 94080 | 13752 (283) | 3 | $-28929.95 | -4.3% |
| **+10¢** | 79721 | 63599 | 16122 (352) | 3 | $-27585.04 | -5.5% |
| **+15¢** | 66672 | 49343 | 17329 (443) | 4 | $-24710.13 | -5.9% |
| **+20¢** | 59326 | 41099 | 18227 (545) | 6 | $-22234.34 | -6.0% |
| **+10¢ (15¢ stop)** | 129640 | 129252 | 388 (233) | 1 | $-45786.73 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-31 05:23 | +5 | ZEC | UP | 0.64 | open |  |
| 12-31 05:23 | +5 | XRP | DOWN | 0.68 | 0.73 | 0.20 |
| 12-31 05:22 | +10 stop | ZEC | UP | 0.59 | open |  |
| 12-31 05:22 | +5 | ZEC | UP | 0.59 | 0.64 | 0.16 |
| 12-31 05:21 | +5 | SOL | DOWN | 0.60 | 0.71 | 0.78 |
| 12-31 05:21 | +10 stop | XRP | DOWN | 0.59 | 0.73 | 1.09 |
| 12-31 05:21 | +20 | XRP | DOWN | 0.59 | open |  |
| 12-31 05:21 | +15 | XRP | DOWN | 0.58 | 0.73 | 1.18 |
| 12-31 05:21 | +10 | XRP | DOWN | 0.58 | 0.73 | 1.18 |
| 12-31 05:21 | +5 | XRP | DOWN | 0.58 | 0.65 | 0.36 |
| 12-31 05:21 | +10 stop | BNB | UP | 0.64 | 0.40 | -2.74 |
| 12-31 05:21 | +10 stop | BTC | DOWN | 0.66 | 0.81 | 1.23 |
| 12-31 05:21 | +10 | BTC | DOWN | 0.66 | 0.81 | 1.23 |
| 12-31 05:21 | +5 | BTC | DOWN | 0.66 | 0.71 | 0.19 |
| 12-31 05:21 | +10 stop | ETH | DOWN | 0.67 | 0.80 | 1.02 |
| 12-31 05:21 | +10 | ETH | DOWN | 0.67 | 0.80 | 1.02 |
| 12-31 05:21 | +5 | ETH | DOWN | 0.67 | 0.74 | 0.40 |
| 12-31 05:21 | +10 stop | ZEC | DOWN | 0.44 | 0.59 | 1.15 |
| 12-31 05:21 | +10 stop | HYPE | UP | 0.69 | 0.79 | 0.73 |
| 12-31 05:21 | +5 | ZEC | DOWN | 0.51 | 0.59 | 0.45 |
| 12-31 05:21 | +5 | SOL | DOWN | 0.55 | 0.61 | 0.25 |
| 12-31 05:20 | +10 | SOL | DOWN | 0.66 | 0.77 | 0.81 |
| 12-31 05:19 | +10 stop | SOL | DOWN | 0.58 | 0.71 | 0.97 |
| 12-31 05:19 | +5 | SOL | DOWN | 0.58 | 0.65 | 0.36 |
| 12-31 05:18 | +10 stop | HYPE | UP | 0.58 | 0.69 | 0.77 |
| 12-31 05:18 | +10 stop | XRP | DOWN | 0.58 | 0.69 | 0.78 |
| 12-31 05:18 | +20 | XRP | DOWN | 0.58 | 0.78 | 1.70 |
| 12-31 05:18 | +15 | XRP | DOWN | 0.58 | 0.78 | 1.70 |
| 12-31 05:18 | +10 | XRP | DOWN | 0.58 | 0.69 | 0.78 |
| 12-31 05:18 | +5 | XRP | DOWN | 0.58 | 0.66 | 0.49 |
| 12-31 05:18 | +10 stop | ETH | DOWN | 0.66 | 0.79 | 1.02 |
| 12-31 05:18 | +10 stop | BNB | DOWN | 0.57 | 0.42 | -1.86 |
| 12-31 05:17 | +10 stop | ETH | DOWN | 0.52 | 0.67 | 1.16 |
| 12-31 05:16 | +10 stop | SOL | DOWN | 0.48 | 0.58 | 0.64 |
| 12-31 05:16 | +20 | SOL | DOWN | 0.50 | 0.71 | 1.79 |
| 12-31 05:16 | +15 | SOL | DOWN | 0.51 | 0.71 | 1.67 |
| 12-31 05:16 | +10 | SOL | DOWN | 0.51 | 0.61 | 0.65 |
| 12-31 05:16 | +5 | SOL | DOWN | 0.51 | 0.58 | 0.34 |
| 12-31 05:16 | +10 stop | ZEC | UP | 0.70 | 0.45 | -2.83 |
| 12-31 05:16 | +20 | ZEC | UP | 0.70 | open |  |

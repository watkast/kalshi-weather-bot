# Range-Scalp Bot

*Updated Thu Dec 17 23:55 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 89069 | 77687 | 11382 (229) | 6 | $-23992.41 | -4.3% |
| **+10¢** | 66079 | 52767 | 13312 (285) | 3 | $-22571.86 | -5.4% |
| **+15¢** | 55317 | 40993 | 14324 (362) | 4 | $-20274.21 | -5.8% |
| **+20¢** | 49225 | 34165 | 15060 (443) | 6 | $-18226.76 | -5.9% |
| **+10¢ (15¢ stop)** | 107801 | 107497 | 304 (185) | 1 | $-39190.77 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-17 23:54 | +10 stop | XRP | UP | 0.60 | open |  |
| 12-17 23:54 | +5 | XRP | UP | 0.60 | open |  |
| 12-17 23:54 | +5 | DOGE | UP | 0.67 | open |  |
| 12-17 23:54 | +10 stop | ZEC | UP | 0.56 | 0.23 | -3.61 |
| 12-17 23:54 | +5 | ZEC | UP | 0.56 | open |  |
| 12-17 23:54 | +10 stop | SOL | UP | 0.71 | 0.42 | -3.23 |
| 12-17 23:53 | +10 stop | DOGE | UP | 0.70 | 0.51 | -2.23 |
| 12-17 23:53 | +10 stop | NEAR | DOWN | 0.69 | 0.83 | 1.15 |
| 12-17 23:50 | +5 | ETH | UP | 0.54 | 0.76 | 1.89 |
| 12-17 23:50 | +10 stop | HYPE | UP | 0.62 | 0.73 | 0.79 |
| 12-17 23:50 | +10 stop | ETH | UP | 0.57 | 0.76 | 1.59 |
| 12-17 23:50 | +10 stop | ZEC | UP | 0.61 | 0.72 | 0.76 |
| 12-17 23:50 | +5 | ZEC | UP | 0.61 | 0.72 | 0.76 |
| 12-17 23:48 | +10 stop | ZEC | DOWN | 0.55 | 0.65 | 0.66 |
| 12-17 23:48 | +20 | ZEC | DOWN | 0.56 | 0.76 | 1.69 |
| 12-17 23:48 | +15 | ZEC | DOWN | 0.56 | 0.76 | 1.69 |
| 12-17 23:48 | +10 | ZEC | DOWN | 0.56 | 0.76 | 1.69 |
| 12-17 23:48 | +5 | ZEC | DOWN | 0.56 | 0.65 | 0.56 |
| 12-17 23:47 | +10 stop | ETH | DOWN | 0.54 | 0.38 | -1.95 |
| 12-17 23:47 | +10 stop | SOL | DOWN | 0.53 | 0.38 | -1.85 |
| 12-17 23:47 | +10 stop | XRP | DOWN | 0.54 | 0.34 | -2.32 |
| 12-17 23:47 | +10 stop | DOGE | DOWN | 0.52 | 0.34 | -2.11 |
| 12-17 23:47 | +10 stop | BNB | DOWN | 0.55 | 0.31 | -2.73 |
| 12-17 23:47 | +10 stop | NEAR | DOWN | 0.53 | 0.64 | 0.75 |
| 12-17 23:47 | +10 stop | BTC | DOWN | 0.59 | 0.43 | -1.95 |
| 12-17 23:47 | +10 stop | HYPE | DOWN | 0.67 | 0.46 | -2.44 |
| 12-17 23:47 | +5 | HYPE | DOWN | 0.64 | open |  |
| 12-17 23:47 | +5 | BTC | DOWN | 0.66 | open |  |
| 12-17 23:46 | +5 | HYPE | UP | 0.50 | 0.57 | 0.34 |
| 12-17 23:46 | +10 stop | ETH | UP | 0.57 | 0.39 | -2.15 |
| 12-17 23:46 | +20 | ETH | UP | 0.57 | 0.81 | 2.11 |
| 12-17 23:46 | +15 | ETH | UP | 0.57 | 0.76 | 1.59 |
| 12-17 23:46 | +10 | ETH | UP | 0.57 | 0.76 | 1.59 |
| 12-17 23:46 | +5 | ETH | UP | 0.57 | 0.66 | 0.56 |
| 12-17 23:46 | +10 stop | DOGE | UP | 0.62 | 0.41 | -2.44 |
| 12-17 23:46 | +20 | DOGE | UP | 0.62 | open |  |
| 12-17 23:46 | +15 | DOGE | UP | 0.62 | open |  |
| 12-17 23:46 | +10 | DOGE | UP | 0.62 | open |  |
| 12-17 23:46 | +5 | DOGE | UP | 0.62 | 0.69 | 0.38 |
| 12-17 23:46 | +10 stop | SOL | UP | 0.59 | 0.40 | -2.25 |

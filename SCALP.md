# Range-Scalp Bot

*Updated Sat Dec 12 18:44 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 85250 | 74348 | 10902 (213) | 1 | $-23092.19 | -4.3% |
| **+10¢** | 63306 | 50550 | 12756 (266) | 1 | $-21789.34 | -5.5% |
| **+15¢** | 52987 | 39254 | 13733 (332) | 1 | $-19720.87 | -5.9% |
| **+20¢** | 47151 | 32711 | 14440 (408) | 2 | $-17800.07 | -6.0% |
| **+10¢ (15¢ stop)** | 103371 | 103088 | 283 (172) | 0 | $-37933.06 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-12 18:43 | +10 stop | BNB | DOWN | 0.69 | 0.79 | 0.73 |
| 12-12 18:42 | +10 stop | ZEC | UP | 0.40 | 0.63 | 1.96 |
| 12-12 18:42 | +10 | ZEC | UP | 0.42 | 0.63 | 1.75 |
| 12-12 18:42 | +5 | ZEC | UP | 0.42 | 0.63 | 1.75 |
| 12-12 18:42 | +5 | NEAR | DOWN | 0.64 | 0.78 | 1.10 |
| 12-12 18:42 | +10 stop | ZEC | DOWN | 0.44 | 0.61 | 1.35 |
| 12-12 18:42 | +10 | ZEC | DOWN | 0.44 | 0.61 | 1.35 |
| 12-12 18:42 | +5 | ZEC | DOWN | 0.44 | 0.61 | 1.35 |
| 12-12 18:41 | +10 stop | ETH | DOWN | 0.51 | 0.70 | 1.55 |
| 12-12 18:41 | +10 stop | ZEC | DOWN | 0.53 | 0.65 | 0.86 |
| 12-12 18:41 | +15 | ZEC | DOWN | 0.53 | 0.75 | 1.88 |
| 12-12 18:41 | +10 | ZEC | DOWN | 0.53 | 0.65 | 0.86 |
| 12-12 18:41 | +5 | ZEC | DOWN | 0.53 | 0.65 | 0.86 |
| 12-12 18:40 | +10 stop | BTC | DOWN | 0.52 | 0.65 | 0.96 |
| 12-12 18:40 | +5 | BTC | DOWN | 0.53 | 0.65 | 0.86 |
| 12-12 18:39 | +10 stop | NEAR | DOWN | 0.69 | 0.95 | 2.40 |
| 12-12 18:39 | +20 | NEAR | DOWN | 0.69 | 0.95 | 2.40 |
| 12-12 18:39 | +15 | NEAR | DOWN | 0.70 | 0.95 | 2.30 |
| 12-12 18:39 | +10 | NEAR | DOWN | 0.70 | 0.95 | 2.30 |
| 12-12 18:39 | +5 | NEAR | DOWN | 0.70 | 0.77 | 0.42 |
| 12-12 18:38 | +10 stop | ZEC | DOWN | 0.64 | 0.75 | 0.79 |
| 12-12 18:38 | +20 | ZEC | DOWN | 0.64 | open |  |
| 12-12 18:38 | +15 | ZEC | DOWN | 0.64 | 0.80 | 1.31 |
| 12-12 18:38 | +10 | ZEC | DOWN | 0.64 | 0.75 | 0.79 |
| 12-12 18:38 | +5 | ZEC | DOWN | 0.65 | 0.75 | 0.70 |
| 12-12 18:37 | +10 stop | ETH | UP | 0.64 | 0.40 | -2.74 |
| 12-12 18:37 | +10 stop | BNB | DOWN | 0.58 | 0.43 | -1.86 |
| 12-12 18:37 | +15 | BNB | DOWN | 0.58 | 0.79 | 1.80 |
| 12-12 18:37 | +10 | BNB | DOWN | 0.58 | 0.79 | 1.80 |
| 12-12 18:37 | +5 | BNB | DOWN | 0.58 | 0.79 | 1.80 |
| 12-12 18:37 | +10 stop | BTC | UP | 0.67 | 0.39 | -3.13 |
| 12-12 18:37 | +10 stop | NEAR | DOWN | 0.56 | 0.71 | 1.17 |
| 12-12 18:37 | +20 | NEAR | DOWN | 0.56 | 0.76 | 1.69 |
| 12-12 18:37 | +15 | NEAR | DOWN | 0.56 | 0.71 | 1.17 |
| 12-12 18:37 | +10 | NEAR | DOWN | 0.56 | 0.71 | 1.17 |
| 12-12 18:37 | +5 | NEAR | DOWN | 0.56 | 0.61 | 0.15 |
| 12-12 18:37 | +10 stop | DOGE | UP | 0.57 | 0.71 | 1.07 |
| 12-12 18:37 | +10 stop | SOL | UP | 0.56 | 0.71 | 1.17 |
| 12-12 18:36 | +10 stop | ETH | DOWN | 0.63 | 0.43 | -2.35 |
| 12-12 18:36 | +10 | ETH | DOWN | 0.64 | 0.81 | 1.42 |

# Range-Scalp Bot

*Updated Sun Dec 20 19:45 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 93661 | 81700 | 11961 (246) | 4 | $-25123.98 | -4.3% |
| **+10¢** | 69421 | 55419 | 14002 (303) | 5 | $-23796.62 | -5.5% |
| **+15¢** | 58105 | 43043 | 15062 (385) | 4 | $-21334.81 | -5.9% |
| **+20¢** | 51673 | 35842 | 15831 (470) | 6 | $-19197.97 | -5.9% |
| **+10¢ (15¢ stop)** | 113203 | 112875 | 328 (198) | 0 | $-40970.13 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-20 19:41 | +10 stop | HYPE | DOWN | 0.62 | 0.78 | 1.30 |
| 12-20 19:41 | +15 | HYPE | DOWN | 0.62 | 0.78 | 1.30 |
| 12-20 19:41 | +5 | HYPE | DOWN | 0.62 | 0.78 | 1.30 |
| 12-20 19:41 | +10 stop | BTC | DOWN | 0.48 | 0.62 | 1.05 |
| 12-20 19:41 | +20 | BTC | DOWN | 0.47 | open |  |
| 12-20 19:41 | +15 | BTC | DOWN | 0.48 | 0.65 | 1.36 |
| 12-20 19:41 | +10 | BTC | DOWN | 0.49 | 0.62 | 0.95 |
| 12-20 19:41 | +5 | BTC | DOWN | 0.49 | 0.62 | 0.95 |
| 12-20 19:41 | +10 stop | XRP | UP | 0.68 | 0.82 | 1.13 |
| 12-20 19:40 | +10 stop | DOGE | UP | 0.57 | 0.77 | 1.69 |
| 12-20 19:40 | +10 stop | ETH | DOWN | 0.69 | 0.42 | -3.03 |
| 12-20 19:40 | +10 | ETH | DOWN | 0.69 | open |  |
| 12-20 19:40 | +5 | ETH | DOWN | 0.69 | open |  |
| 12-20 19:40 | +5 | ZEC | UP | 0.65 | 0.79 | 1.12 |
| 12-20 19:39 | +15 | HYPE | UP | 0.50 | 0.65 | 1.16 |
| 12-20 19:39 | +5 | HYPE | UP | 0.50 | 0.65 | 1.16 |
| 12-20 19:39 | +5 | ZEC | UP | 0.61 | 0.67 | 0.28 |
| 12-20 19:37 | +10 | DOGE | DOWN | 0.59 | open |  |
| 12-20 19:37 | +5 | DOGE | DOWN | 0.59 | open |  |
| 12-20 19:37 | +15 | SOL | DOWN | 0.61 | open |  |
| 12-20 19:37 | +5 | BTC | DOWN | 0.62 | 0.69 | 0.38 |
| 12-20 19:37 | +10 stop | DOGE | DOWN | 0.61 | 0.41 | -2.34 |
| 12-20 19:37 | +10 stop | XRP | UP | 0.68 | 0.52 | -1.94 |
| 12-20 19:36 | +10 stop | SOL | DOWN | 0.68 | 0.49 | -2.19 |
| 12-20 19:36 | +10 stop | ZEC | UP | 0.69 | 0.46 | -2.63 |
| 12-20 19:36 | +10 | ZEC | UP | 0.69 | 0.79 | 0.73 |
| 12-20 19:36 | +5 | ZEC | UP | 0.69 | 0.74 | 0.21 |
| 12-20 19:36 | +10 | HYPE | UP | 0.69 | open |  |
| 12-20 19:36 | +5 | HYPE | UP | 0.69 | 0.74 | 0.21 |
| 12-20 19:36 | +10 stop | DOGE | UP | 0.62 | 0.41 | -2.44 |
| 12-20 19:36 | +10 stop | BNB | DOWN | 0.68 | 0.79 | 0.82 |
| 12-20 19:36 | +15 | BNB | DOWN | 0.68 | 0.87 | 1.66 |
| 12-20 19:36 | +10 | BNB | DOWN | 0.68 | 0.79 | 0.82 |
| 12-20 19:36 | +5 | BNB | DOWN | 0.68 | 0.75 | 0.40 |
| 12-20 19:36 | +10 stop | HYPE | UP | 0.69 | 0.49 | -2.33 |
| 12-20 19:35 | +5 | BTC | DOWN | 0.55 | 0.61 | 0.25 |
| 12-20 19:35 | +10 stop | SOL | UP | 0.63 | 0.43 | -2.35 |
| 12-20 19:35 | +5 | ETH | DOWN | 0.59 | 0.68 | 0.57 |
| 12-20 19:35 | +10 stop | BTC | DOWN | 0.64 | 0.75 | 0.79 |
| 12-20 19:35 | +10 | BTC | DOWN | 0.63 | 0.73 | 0.69 |

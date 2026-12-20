# Range-Scalp Bot

*Updated Sun Dec 20 21:38 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 93806 | 81825 | 11981 (246) | 3 | $-25171.82 | -4.3% |
| **+10¢** | 69526 | 55499 | 14027 (303) | 1 | $-23855.48 | -5.5% |
| **+15¢** | 58192 | 43107 | 15085 (385) | 1 | $-21368.42 | -5.9% |
| **+20¢** | 51752 | 35894 | 15858 (470) | 1 | $-19242.55 | -5.9% |
| **+10¢ (15¢ stop)** | 113368 | 113040 | 328 (198) | 0 | $-41062.57 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-20 21:37 | +10 stop | BNB | UP | 0.64 | 0.01 | -6.47 |
| 12-20 21:37 | +5 | BNB | UP | 0.64 | open |  |
| 12-20 21:37 | +10 stop | NEAR | DOWN | 0.58 | 0.95 | 3.47 |
| 12-20 21:37 | +5 | NEAR | DOWN | 0.58 | 0.95 | 3.47 |
| 12-20 21:37 | +10 stop | DOGE | DOWN | 0.53 | 0.97 | 4.22 |
| 12-20 21:37 | +10 stop | BTC | DOWN | 0.61 | 0.96 | 3.35 |
| 12-20 21:36 | +5 | XRP | UP | 0.61 | open |  |
| 12-20 21:35 | +10 stop | NEAR | UP | 0.66 | 0.45 | -2.44 |
| 12-20 21:35 | +10 stop | BNB | UP | 0.68 | 0.52 | -1.94 |
| 12-20 21:35 | +5 | BNB | UP | 0.68 | 0.73 | 0.20 |
| 12-20 21:35 | +10 stop | XRP | UP | 0.71 | 0.47 | -2.73 |
| 12-20 21:35 | +10 stop | BTC | UP | 0.62 | 0.42 | -2.35 |
| 12-20 21:35 | +20 | BTC | UP | 0.62 | open |  |
| 12-20 21:35 | +15 | BTC | UP | 0.62 | open |  |
| 12-20 21:35 | +10 | BTC | UP | 0.62 | open |  |
| 12-20 21:35 | +5 | BTC | UP | 0.62 | open |  |
| 12-20 21:34 | +10 stop | DOGE | UP | 0.68 | 0.41 | -3.03 |
| 12-20 21:34 | +5 | SOL | DOWN | 0.59 | 0.68 | 0.57 |
| 12-20 21:34 | +5 | XRP | UP | 0.54 | 0.64 | 0.65 |
| 12-20 21:33 | +5 | NEAR | DOWN | 0.51 | 0.69 | 1.47 |
| 12-20 21:33 | +10 stop | SOL | DOWN | 0.62 | 0.75 | 0.99 |
| 12-20 21:33 | +10 | SOL | DOWN | 0.62 | 0.75 | 0.99 |
| 12-20 21:33 | +5 | SOL | DOWN | 0.62 | 0.67 | 0.17 |
| 12-20 21:33 | +5 | XRP | DOWN | 0.53 | 0.58 | 0.14 |
| 12-20 21:33 | +5 | NEAR | DOWN | 0.58 | 0.69 | 0.77 |
| 12-20 21:33 | +5 | BNB | DOWN | 0.57 | 0.62 | 0.15 |
| 12-20 21:32 | +10 stop | BNB | DOWN | 0.60 | 0.44 | -1.95 |
| 12-20 21:32 | +20 | BNB | DOWN | 0.60 | 0.99 | 3.70 |
| 12-20 21:32 | +15 | BNB | DOWN | 0.60 | 0.99 | 3.70 |
| 12-20 21:32 | +10 | BNB | DOWN | 0.60 | 0.99 | 3.70 |
| 12-20 21:32 | +5 | BNB | DOWN | 0.60 | 0.65 | 0.17 |
| 12-20 21:32 | +10 stop | DOGE | DOWN | 0.60 | 0.45 | -1.85 |
| 12-20 21:32 | +20 | DOGE | DOWN | 0.60 | 0.97 | 3.53 |
| 12-20 21:32 | +15 | DOGE | DOWN | 0.60 | 0.97 | 3.53 |
| 12-20 21:32 | +10 | DOGE | DOWN | 0.60 | 0.97 | 3.53 |
| 12-20 21:32 | +5 | DOGE | DOWN | 0.60 | 0.97 | 3.53 |
| 12-20 21:31 | +10 stop | ZEC | DOWN | 0.70 | 0.82 | 0.94 |
| 12-20 21:31 | +20 | ZEC | DOWN | 0.70 | 0.91 | 1.87 |
| 12-20 21:31 | +15 | ZEC | DOWN | 0.70 | 0.85 | 1.26 |
| 12-20 21:31 | +10 | ZEC | DOWN | 0.70 | 0.82 | 0.94 |

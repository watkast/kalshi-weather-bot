# Range-Scalp Bot

*Updated Mon Dec 21 07:58 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 94507 | 82439 | 12068 (246) | 6 | $-25356.30 | -4.3% |
| **+10¢** | 70025 | 55905 | 14120 (303) | 5 | $-23995.14 | -5.5% |
| **+15¢** | 58596 | 43411 | 15185 (385) | 5 | $-21486.08 | -5.8% |
| **+20¢** | 52128 | 36161 | 15967 (471) | 5 | $-19335.65 | -5.9% |
| **+10¢ (15¢ stop)** | 114193 | 113865 | 328 (198) | 0 | $-41291.63 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-21 07:56 | +10 stop | XRP | UP | 0.53 | 0.67 | 1.03 |
| 12-21 07:56 | +10 stop | BNB | DOWN | 0.57 | 0.28 | -3.23 |
| 12-21 07:56 | +10 stop | XRP | UP | 0.55 | 0.66 | 0.76 |
| 12-21 07:56 | +10 stop | BNB | UP | 0.45 | 0.55 | 0.64 |
| 12-21 07:55 | +10 stop | BTC | DOWN | 0.58 | 0.73 | 1.18 |
| 12-21 07:54 | +10 | BTC | DOWN | 0.71 | 0.89 | 1.58 |
| 12-21 07:54 | +10 stop | BTC | DOWN | 0.71 | 0.55 | -1.93 |
| 12-21 07:54 | +5 | BTC | DOWN | 0.71 | 0.80 | 0.63 |
| 12-21 07:53 | +20 | ZEC | UP | 0.69 | 0.93 | 2.16 |
| 12-21 07:53 | +5 | ZEC | UP | 0.69 | 0.75 | 0.31 |
| 12-21 07:53 | +10 stop | SOL | UP | 0.62 | 0.80 | 1.51 |
| 12-21 07:53 | +10 stop | NEAR | UP | 0.63 | 0.80 | 1.41 |
| 12-21 07:53 | +10 stop | BNB | UP | 0.56 | 0.70 | 1.07 |
| 12-21 07:52 | +5 | DOGE | DOWN | 0.66 | 0.75 | 0.60 |
| 12-21 07:51 | +10 stop | SOL | UP | 0.60 | 0.70 | 0.68 |
| 12-21 07:50 | +10 stop | BNB | UP | 0.51 | 0.70 | 1.57 |
| 12-21 07:50 | +10 stop | ETH | UP | 0.71 | 0.85 | 1.16 |
| 12-21 07:49 | +5 | SOL | DOWN | 0.56 | open |  |
| 12-21 07:49 | +10 stop | ZEC | UP | 0.67 | 0.81 | 1.13 |
| 12-21 07:49 | +15 | ZEC | UP | 0.67 | 0.93 | 2.35 |
| 12-21 07:49 | +10 | ZEC | UP | 0.68 | 0.81 | 1.03 |
| 12-21 07:49 | +5 | ZEC | UP | 0.68 | 0.75 | 0.40 |
| 12-21 07:49 | +10 stop | HYPE | DOWN | 0.55 | 0.31 | -2.73 |
| 12-21 07:49 | +10 stop | XRP | DOWN | 0.69 | 0.48 | -2.43 |
| 12-21 07:49 | +20 | XRP | DOWN | 0.69 | open |  |
| 12-21 07:49 | +15 | XRP | DOWN | 0.69 | open |  |
| 12-21 07:49 | +10 | XRP | DOWN | 0.69 | open |  |
| 12-21 07:49 | +5 | XRP | DOWN | 0.69 | open |  |
| 12-21 07:48 | +5 | DOGE | DOWN | 0.64 | 0.69 | 0.18 |
| 12-21 07:48 | +5 | SOL | DOWN | 0.59 | 0.64 | 0.16 |
| 12-21 07:48 | +10 stop | HYPE | DOWN | 0.59 | 0.44 | -1.85 |
| 12-21 07:48 | +5 | HYPE | DOWN | 0.59 | open |  |
| 12-21 07:47 | +10 stop | ZEC | UP | 0.54 | 0.71 | 1.38 |
| 12-21 07:47 | +20 | ZEC | UP | 0.54 | 0.75 | 1.79 |
| 12-21 07:47 | +15 | ZEC | UP | 0.51 | 0.71 | 1.67 |
| 12-21 07:47 | +10 | ZEC | UP | 0.51 | 0.71 | 1.67 |
| 12-21 07:47 | +5 | ZEC | UP | 0.51 | 0.59 | 0.45 |
| 12-21 07:47 | +10 stop | ETH | DOWN | 0.54 | 0.32 | -2.54 |
| 12-21 07:47 | +20 | ETH | DOWN | 0.54 | open |  |
| 12-21 07:47 | +15 | ETH | DOWN | 0.53 | open |  |

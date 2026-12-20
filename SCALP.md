# Range-Scalp Bot

*Updated Sun Dec 20 23:41 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 93935 | 81938 | 11997 (246) | 6 | $-25206.75 | -4.3% |
| **+10¢** | 69615 | 55570 | 14045 (303) | 6 | $-23896.21 | -5.5% |
| **+15¢** | 58256 | 43155 | 15101 (385) | 6 | $-21391.75 | -5.9% |
| **+20¢** | 51809 | 35934 | 15875 (470) | 6 | $-19267.41 | -5.9% |
| **+10¢ (15¢ stop)** | 113516 | 113188 | 328 (198) | 5 | $-41119.33 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-20 23:40 | +5 | BNB | DOWN | 0.63 | open |  |
| 12-20 23:40 | +10 stop | SOL | DOWN | 0.61 | open |  |
| 12-20 23:40 | +10 stop | ZEC | UP | 0.67 | open |  |
| 12-20 23:40 | +10 stop | ETH | DOWN | 0.67 | open |  |
| 12-20 23:40 | +10 | ETH | DOWN | 0.68 | open |  |
| 12-20 23:40 | +5 | ETH | DOWN | 0.70 | open |  |
| 12-20 23:39 | +10 stop | BNB | DOWN | 0.61 | open |  |
| 12-20 23:39 | +10 | BNB | DOWN | 0.61 | open |  |
| 12-20 23:39 | +5 | BNB | DOWN | 0.61 | 0.67 | 0.27 |
| 12-20 23:39 | +10 stop | NEAR | DOWN | 0.68 | 0.52 | -1.94 |
| 12-20 23:39 | +5 | NEAR | DOWN | 0.68 | open |  |
| 12-20 23:39 | +10 stop | DOGE | DOWN | 0.65 | open |  |
| 12-20 23:39 | +5 | DOGE | DOWN | 0.65 | open |  |
| 12-20 23:39 | +10 | SOL | DOWN | 0.70 | open |  |
| 12-20 23:39 | +5 | SOL | DOWN | 0.70 | open |  |
| 12-20 23:39 | +10 stop | ZEC | DOWN | 0.49 | 0.34 | -1.84 |
| 12-20 23:39 | +10 stop | SOL | DOWN | 0.69 | 0.53 | -1.93 |
| 12-20 23:38 | +5 | NEAR | UP | 0.39 | 0.66 | 2.37 |
| 12-20 23:38 | +10 stop | DOGE | UP | 0.36 | 0.61 | 2.16 |
| 12-20 23:38 | +5 | DOGE | UP | 0.39 | 0.61 | 1.86 |
| 12-20 23:38 | +10 stop | XRP | DOWN | 0.68 | 0.80 | 0.92 |
| 12-20 23:38 | +15 | XRP | DOWN | 0.68 | 0.84 | 1.34 |
| 12-20 23:38 | +10 | XRP | DOWN | 0.68 | 0.80 | 0.92 |
| 12-20 23:38 | +5 | XRP | DOWN | 0.68 | 0.80 | 0.92 |
| 12-20 23:37 | +10 stop | ETH | DOWN | 0.52 | 0.74 | 1.88 |
| 12-20 23:37 | +5 | ETH | DOWN | 0.52 | 0.61 | 0.55 |
| 12-20 23:37 | +10 stop | HYPE | DOWN | 0.64 | 0.79 | 1.21 |
| 12-20 23:36 | +10 stop | NEAR | UP | 0.60 | 0.28 | -3.52 |
| 12-20 23:36 | +15 | NEAR | UP | 0.60 | open |  |
| 12-20 23:36 | +10 | NEAR | UP | 0.60 | open |  |
| 12-20 23:36 | +5 | NEAR | UP | 0.60 | 0.66 | 0.27 |
| 12-20 23:36 | +10 stop | ZEC | UP | 0.57 | 0.72 | 1.17 |
| 12-20 23:35 | +10 stop | BTC | DOWN | 0.60 | 0.75 | 1.19 |
| 12-20 23:35 | +15 | BTC | DOWN | 0.60 | 0.75 | 1.19 |
| 12-20 23:35 | +10 | BTC | DOWN | 0.60 | 0.75 | 1.19 |
| 12-20 23:35 | +5 | BTC | DOWN | 0.60 | 0.65 | 0.17 |
| 12-20 23:35 | +10 | ETH | DOWN | 0.60 | 0.74 | 1.09 |
| 12-20 23:35 | +5 | ETH | DOWN | 0.60 | 0.65 | 0.17 |
| 12-20 23:35 | +10 stop | XRP | DOWN | 0.61 | 0.73 | 0.89 |
| 12-20 23:35 | +10 | XRP | DOWN | 0.61 | 0.73 | 0.89 |

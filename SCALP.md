# Range-Scalp Bot

*Updated Mon Dec 21 00:39 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 94011 | 82003 | 12008 (246) | 0 | $-25231.88 | -4.3% |
| **+10¢** | 69668 | 55611 | 14057 (303) | 0 | $-23918.59 | -5.5% |
| **+15¢** | 58302 | 43189 | 15113 (385) | 0 | $-21401.50 | -5.9% |
| **+20¢** | 51852 | 35964 | 15888 (470) | 1 | $-19275.91 | -5.9% |
| **+10¢ (15¢ stop)** | 113592 | 113264 | 328 (198) | 0 | $-41120.09 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-21 00:37 | +10 stop | ZEC | DOWN | 0.66 | 0.81 | 1.23 |
| 12-21 00:37 | +15 | ZEC | DOWN | 0.65 | 0.81 | 1.33 |
| 12-21 00:37 | +10 | ZEC | DOWN | 0.66 | 0.81 | 1.27 |
| 12-21 00:37 | +5 | ZEC | DOWN | 0.65 | 0.81 | 1.33 |
| 12-21 00:33 | +10 stop | XRP | DOWN | 0.68 | 0.81 | 1.03 |
| 12-21 00:33 | +10 | XRP | DOWN | 0.68 | 0.81 | 1.03 |
| 12-21 00:33 | +5 | XRP | DOWN | 0.70 | 0.76 | 0.32 |
| 12-21 00:33 | +5 | NEAR | DOWN | 0.64 | 0.84 | 1.73 |
| 12-21 00:33 | +10 | BTC | DOWN | 0.71 | 0.83 | 0.95 |
| 12-21 00:33 | +5 | BTC | DOWN | 0.71 | 0.80 | 0.63 |
| 12-21 00:32 | +10 stop | BTC | DOWN | 0.60 | 0.72 | 0.88 |
| 12-21 00:32 | +20 | BTC | DOWN | 0.59 | 0.80 | 1.81 |
| 12-21 00:32 | +15 | BTC | DOWN | 0.58 | 0.80 | 1.90 |
| 12-21 00:32 | +10 | BTC | DOWN | 0.56 | 0.68 | 0.86 |
| 12-21 00:32 | +5 | BTC | DOWN | 0.56 | 0.68 | 0.86 |
| 12-21 00:32 | +10 stop | NEAR | DOWN | 0.64 | 0.84 | 1.75 |
| 12-21 00:32 | +10 | NEAR | DOWN | 0.62 | 0.84 | 1.93 |
| 12-21 00:32 | +5 | NEAR | DOWN | 0.62 | 0.67 | 0.17 |
| 12-21 00:32 | +10 stop | ETH | DOWN | 0.64 | 0.75 | 0.79 |
| 12-21 00:32 | +20 | ETH | DOWN | 0.64 | 0.89 | 2.26 |
| 12-21 00:32 | +15 | ETH | DOWN | 0.64 | 0.82 | 1.52 |
| 12-21 00:32 | +10 | ETH | DOWN | 0.64 | 0.75 | 0.79 |
| 12-21 00:32 | +5 | ETH | DOWN | 0.64 | 0.71 | 0.38 |
| 12-21 00:32 | +10 stop | DOGE | DOWN | 0.60 | 0.71 | 0.78 |
| 12-21 00:32 | +20 | DOGE | DOWN | 0.60 | 0.83 | 2.03 |
| 12-21 00:32 | +15 | DOGE | DOWN | 0.60 | 0.78 | 1.50 |
| 12-21 00:32 | +10 | DOGE | DOWN | 0.60 | 0.71 | 0.78 |
| 12-21 00:32 | +5 | DOGE | DOWN | 0.60 | 0.71 | 0.78 |
| 12-21 00:31 | +10 stop | ZEC | DOWN | 0.70 | 0.82 | 0.94 |
| 12-21 00:31 | +20 | ZEC | DOWN | 0.70 | open |  |
| 12-21 00:31 | +15 | ZEC | DOWN | 0.70 | 0.85 | 1.26 |
| 12-21 00:31 | +10 | ZEC | DOWN | 0.70 | 0.82 | 0.94 |
| 12-21 00:31 | +5 | ZEC | DOWN | 0.70 | 0.76 | 0.32 |
| 12-21 00:31 | +10 stop | SOL | DOWN | 0.66 | 0.76 | 0.71 |
| 12-21 00:31 | +20 | SOL | DOWN | 0.66 | 0.89 | 2.07 |
| 12-21 00:31 | +15 | SOL | DOWN | 0.66 | 0.83 | 1.44 |
| 12-21 00:31 | +10 | SOL | DOWN | 0.65 | 0.75 | 0.70 |
| 12-21 00:31 | +5 | SOL | DOWN | 0.65 | 0.71 | 0.29 |
| 12-21 00:31 | +10 stop | BNB | DOWN | 0.63 | 0.74 | 0.79 |
| 12-21 00:31 | +20 | BNB | DOWN | 0.63 | 0.86 | 2.04 |

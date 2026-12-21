# Range-Scalp Bot

*Updated Mon Dec 21 01:00 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 94029 | 82021 | 12008 (246) | 2 | $-25224.73 | -4.3% |
| **+10¢** | 69682 | 55625 | 14057 (303) | 1 | $-23902.66 | -5.5% |
| **+15¢** | 58313 | 43200 | 15113 (385) | 1 | $-21383.95 | -5.8% |
| **+20¢** | 51862 | 35974 | 15888 (470) | 1 | $-19256.01 | -5.9% |
| **+10¢ (15¢ stop)** | 113611 | 113283 | 328 (198) | 0 | $-41121.95 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-21 00:53 | +10 stop | ZEC | UP | 0.57 | 0.37 | -2.35 |
| 12-21 00:53 | +10 stop | NEAR | DOWN | 0.58 | 0.86 | 2.53 |
| 12-21 00:53 | +15 | NEAR | DOWN | 0.58 | 0.86 | 2.53 |
| 12-21 00:53 | +10 | NEAR | DOWN | 0.59 | 0.86 | 2.44 |
| 12-21 00:53 | +5 | NEAR | DOWN | 0.59 | 0.65 | 0.27 |
| 12-21 00:52 | +10 stop | ZEC | UP | 0.66 | 0.50 | -1.94 |
| 12-21 00:52 | +20 | ZEC | UP | 0.66 | open |  |
| 12-21 00:52 | +15 | ZEC | UP | 0.66 | open |  |
| 12-21 00:52 | +10 | ZEC | UP | 0.66 | open |  |
| 12-21 00:52 | +5 | ZEC | UP | 0.66 | open |  |
| 12-21 00:52 | +10 stop | ETH | DOWN | 0.68 | 0.79 | 0.82 |
| 12-21 00:52 | +10 | ETH | DOWN | 0.68 | 0.79 | 0.82 |
| 12-21 00:51 | +10 stop | HYPE | UP | 0.56 | 0.25 | -3.42 |
| 12-21 00:51 | +5 | BNB | DOWN | 0.62 | 0.75 | 0.99 |
| 12-21 00:50 | +10 | DOGE | DOWN | 0.68 | 0.79 | 0.82 |
| 12-21 00:50 | +5 | DOGE | DOWN | 0.68 | 0.79 | 0.82 |
| 12-21 00:50 | +15 | XRP | DOWN | 0.69 | 0.87 | 1.61 |
| 12-21 00:50 | +5 | XRP | DOWN | 0.68 | 0.76 | 0.51 |
| 12-21 00:49 | +10 stop | ETH | UP | 0.60 | 0.38 | -2.54 |
| 12-21 00:49 | +5 | ETH | UP | 0.60 | open |  |
| 12-21 00:48 | +10 stop | XRP | DOWN | 0.70 | 0.87 | 1.47 |
| 12-21 00:48 | +10 | XRP | DOWN | 0.70 | 0.87 | 1.47 |
| 12-21 00:48 | +5 | DOGE | DOWN | 0.64 | 0.69 | 0.18 |
| 12-21 00:48 | +5 | ETH | UP | 0.61 | 0.67 | 0.27 |
| 12-21 00:48 | +10 stop | ZEC | UP | 0.60 | 0.79 | 1.61 |
| 12-21 00:48 | +10 | ZEC | UP | 0.60 | 0.79 | 1.61 |
| 12-21 00:48 | +10 stop | HYPE | UP | 0.58 | 0.68 | 0.66 |
| 12-21 00:47 | +5 | ZEC | UP | 0.63 | 0.68 | 0.17 |
| 12-21 00:47 | +5 | XRP | DOWN | 0.65 | 0.71 | 0.29 |
| 12-21 00:47 | +10 stop | BTC | DOWN | 0.58 | 0.70 | 0.87 |
| 12-21 00:47 | +5 | ETH | UP | 0.55 | 0.60 | 0.15 |
| 12-21 00:46 | +10 stop | XRP | DOWN | 0.56 | 0.67 | 0.76 |
| 12-21 00:46 | +20 | XRP | DOWN | 0.56 | 0.76 | 1.69 |
| 12-21 00:46 | +15 | XRP | DOWN | 0.56 | 0.71 | 1.17 |
| 12-21 00:46 | +10 | XRP | DOWN | 0.56 | 0.67 | 0.76 |
| 12-21 00:46 | +5 | XRP | DOWN | 0.56 | 0.62 | 0.25 |
| 12-21 00:46 | +10 stop | ETH | DOWN | 0.50 | 0.32 | -2.14 |
| 12-21 00:46 | +20 | ETH | DOWN | 0.50 | 0.71 | 1.77 |
| 12-21 00:46 | +15 | ETH | DOWN | 0.50 | 0.71 | 1.77 |
| 12-21 00:46 | +10 | ETH | DOWN | 0.50 | 0.61 | 0.75 |

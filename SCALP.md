# Range-Scalp Bot

*Updated Mon Dec 21 01:41 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 94098 | 82083 | 12015 (246) | 4 | $-25231.85 | -4.3% |
| **+10¢** | 69730 | 55667 | 14063 (303) | 5 | $-23895.11 | -5.5% |
| **+15¢** | 58349 | 43228 | 15121 (385) | 5 | $-21388.01 | -5.8% |
| **+20¢** | 51894 | 35998 | 15896 (470) | 6 | $-19251.33 | -5.9% |
| **+10¢ (15¢ stop)** | 113709 | 113381 | 328 (198) | 2 | $-41208.96 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-21 01:40 | +10 stop | DOGE | UP | 0.51 | 0.65 | 1.06 |
| 12-21 01:40 | +10 stop | HYPE | UP | 0.61 | open |  |
| 12-21 01:39 | +10 stop | DOGE | DOWN | 0.51 | 0.61 | 0.65 |
| 12-21 01:39 | +10 stop | NEAR | DOWN | 0.55 | open |  |
| 12-21 01:39 | +10 stop | ETH | DOWN | 0.58 | 0.39 | -2.25 |
| 12-21 01:39 | +10 stop | HYPE | DOWN | 0.66 | 0.45 | -2.44 |
| 12-21 01:39 | +5 | XRP | UP | 0.60 | 0.79 | 1.61 |
| 12-21 01:39 | +10 stop | BTC | DOWN | 0.60 | 0.41 | -2.24 |
| 12-21 01:39 | +5 | BTC | DOWN | 0.59 | open |  |
| 12-21 01:38 | +10 stop | DOGE | DOWN | 0.69 | 0.54 | -1.83 |
| 12-21 01:38 | +5 | XRP | UP | 0.53 | 0.65 | 0.86 |
| 12-21 01:37 | +10 stop | XRP | UP | 0.68 | 0.79 | 0.82 |
| 12-21 01:37 | +10 | XRP | UP | 0.69 | 0.79 | 0.73 |
| 12-21 01:37 | +5 | XRP | UP | 0.69 | 0.75 | 0.31 |
| 12-21 01:36 | +5 | DOGE | UP | 0.57 | 0.65 | 0.46 |
| 12-21 01:36 | +10 stop | BTC | UP | 0.55 | 0.37 | -2.15 |
| 12-21 01:36 | +10 stop | ETH | UP | 0.60 | 0.41 | -2.23 |
| 12-21 01:36 | +10 stop | NEAR | UP | 0.57 | 0.41 | -1.95 |
| 12-21 01:36 | +10 | NEAR | UP | 0.57 | open |  |
| 12-21 01:36 | +15 | HYPE | UP | 0.62 | open |  |
| 12-21 01:36 | +10 stop | DOGE | UP | 0.57 | 0.38 | -2.24 |
| 12-21 01:36 | +10 | HYPE | UP | 0.66 | open |  |
| 12-21 01:35 | +10 stop | HYPE | UP | 0.64 | 0.46 | -2.15 |
| 12-21 01:35 | +5 | BTC | DOWN | 0.56 | 0.62 | 0.25 |
| 12-21 01:35 | +10 stop | NEAR | UP | 0.54 | 0.65 | 0.76 |
| 12-21 01:35 | +10 stop | BNB | UP | 0.66 | 0.80 | 1.12 |
| 12-21 01:35 | +5 | BTC | DOWN | 0.56 | 0.61 | 0.15 |
| 12-21 01:34 | +10 stop | BTC | DOWN | 0.65 | 0.35 | -3.32 |
| 12-21 01:34 | +20 | BTC | DOWN | 0.62 | open |  |
| 12-21 01:34 | +15 | BTC | DOWN | 0.62 | open |  |
| 12-21 01:34 | +10 | BTC | DOWN | 0.62 | open |  |
| 12-21 01:34 | +5 | BTC | DOWN | 0.62 | 0.67 | 0.17 |
| 12-21 01:34 | +10 stop | ETH | DOWN | 0.61 | 0.34 | -3.03 |
| 12-21 01:34 | +10 | ETH | DOWN | 0.61 | open |  |
| 12-21 01:34 | +5 | ETH | DOWN | 0.61 | open |  |
| 12-21 01:34 | +10 stop | HYPE | DOWN | 0.62 | 0.47 | -1.85 |
| 12-21 01:34 | +10 stop | DOGE | DOWN | 0.61 | 0.42 | -2.25 |
| 12-21 01:34 | +10 stop | NEAR | DOWN | 0.58 | 0.41 | -2.05 |
| 12-21 01:33 | +5 | HYPE | DOWN | 0.67 | open |  |
| 12-21 01:33 | +10 stop | XRP | DOWN | 0.54 | 0.39 | -1.85 |

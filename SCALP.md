# Range-Scalp Bot

*Updated Mon Dec 14 15:16 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 86467 | 75411 | 11056 (216) | 1 | $-23404.88 | -4.3% |
| **+10¢** | 64201 | 51270 | 12931 (270) | 1 | $-22030.00 | -5.5% |
| **+15¢** | 53735 | 39809 | 13926 (339) | 1 | $-19956.93 | -5.9% |
| **+20¢** | 47814 | 33161 | 14653 (417) | 1 | $-18082.04 | -6.0% |
| **+10¢ (15¢ stop)** | 104838 | 104550 | 288 (175) | 1 | $-38348.71 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-14 15:16 | +10 stop | HYPE | UP | 0.60 | open |  |
| 12-14 15:16 | +20 | HYPE | UP | 0.59 | open |  |
| 12-14 15:16 | +15 | HYPE | UP | 0.59 | open |  |
| 12-14 15:16 | +10 | HYPE | UP | 0.59 | open |  |
| 12-14 15:16 | +5 | HYPE | UP | 0.59 | open |  |
| 12-14 15:01 | +15 | NEAR | UP | 0.69 | 0.89 | 1.76 |
| 12-14 15:01 | +10 | NEAR | UP | 0.69 | 0.82 | 1.02 |
| 12-14 15:01 | +5 | NEAR | UP | 0.69 | 0.82 | 1.05 |
| 12-14 15:01 | +10 stop | NEAR | UP | 0.70 | 0.82 | 0.94 |
| 12-14 15:01 | +20 | NEAR | UP | 0.70 | 0.93 | 2.11 |
| 12-14 15:01 | +10 stop | XRP | UP | 0.70 | 0.86 | 1.36 |
| 12-14 15:01 | +20 | XRP | UP | 0.70 | 0.93 | 2.06 |
| 12-14 15:01 | +15 | XRP | UP | 0.70 | 0.86 | 1.36 |
| 12-14 15:01 | +10 | XRP | UP | 0.70 | 0.86 | 1.36 |
| 12-14 15:01 | +5 | XRP | UP | 0.70 | 0.86 | 1.36 |
| 12-14 14:57 | +10 stop | BNB | DOWN | 0.71 | 0.98 | 2.57 |
| 12-14 14:54 | +10 stop | ETH | DOWN | 0.70 | 0.41 | -3.22 |
| 12-14 14:54 | +20 | ETH | DOWN | 0.70 | 0.93 | 2.07 |
| 12-14 14:54 | +15 | ETH | DOWN | 0.69 | 0.93 | 2.17 |
| 12-14 14:54 | +10 | ETH | DOWN | 0.69 | 0.93 | 2.17 |
| 12-14 14:53 | +10 stop | XRP | UP | 0.60 | 0.74 | 1.09 |
| 12-14 14:53 | +10 stop | HYPE | DOWN | 0.62 | 0.74 | 0.89 |
| 12-14 14:53 | +10 stop | DOGE | UP | 0.65 | 0.75 | 0.70 |
| 12-14 14:53 | +15 | DOGE | UP | 0.65 | 0.81 | 1.33 |
| 12-14 14:53 | +10 | DOGE | UP | 0.65 | 0.75 | 0.70 |
| 12-14 14:53 | +5 | DOGE | UP | 0.65 | 0.72 | 0.39 |
| 12-14 14:53 | +10 stop | ZEC | UP | 0.68 | 0.80 | 0.93 |
| 12-14 14:53 | +20 | ZEC | UP | 0.68 | 0.94 | 2.35 |
| 12-14 14:53 | +15 | ZEC | UP | 0.68 | 0.94 | 2.35 |
| 12-14 14:53 | +10 | ZEC | UP | 0.68 | 0.80 | 0.93 |
| 12-14 14:53 | +5 | ZEC | UP | 0.68 | 0.80 | 0.93 |
| 12-14 14:52 | +10 stop | ETH | DOWN | 0.59 | 0.74 | 1.19 |
| 12-14 14:52 | +10 stop | BNB | DOWN | 0.55 | 0.74 | 1.63 |
| 12-14 14:52 | +10 stop | BTC | DOWN | 0.53 | 0.71 | 1.47 |
| 12-14 14:50 | +10 stop | HYPE | DOWN | 0.51 | 0.64 | 0.95 |
| 12-14 14:50 | +5 | ETH | UP | 0.71 | no | -7.25 |
| 12-14 14:49 | +5 | HYPE | DOWN | 0.62 | 0.74 | 0.90 |
| 12-14 14:49 | +10 stop | BNB | UP | 0.65 | 0.44 | -2.44 |
| 12-14 14:49 | +5 | BNB | UP | 0.70 | no | -7.15 |
| 12-14 14:49 | +5 | BTC | UP | 0.66 | no | -6.76 |

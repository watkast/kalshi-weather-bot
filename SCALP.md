# Range-Scalp Bot

*Updated Mon Dec 28 05:59 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 104304 | 91033 | 13271 (270) | 7 | $-27798.29 | -4.2% |
| **+10¢** | 77092 | 61532 | 15560 (329) | 6 | $-26557.60 | -5.5% |
| **+15¢** | 64482 | 47768 | 16714 (413) | 7 | $-23672.00 | -5.9% |
| **+20¢** | 57387 | 39799 | 17588 (513) | 7 | $-21286.05 | -5.9% |
| **+10¢ (15¢ stop)** | 125528 | 125161 | 367 (219) | 0 | $-44498.99 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-28 05:54 | +10 stop | BTC | DOWN | 0.64 | 0.74 | 0.69 |
| 12-28 05:54 | +10 stop | BNB | DOWN | 0.48 | 0.59 | 0.75 |
| 12-28 05:53 | +10 stop | BTC | DOWN | 0.60 | 0.75 | 1.19 |
| 12-28 05:52 | +10 stop | DOGE | DOWN | 0.70 | 0.87 | 1.47 |
| 12-28 05:52 | +5 | DOGE | UP | 0.43 | open |  |
| 12-28 05:52 | +10 stop | BNB | UP | 0.70 | 0.44 | -2.93 |
| 12-28 05:52 | +5 | BNB | UP | 0.70 | open |  |
| 12-28 05:51 | +10 stop | XRP | DOWN | 0.55 | 0.68 | 0.96 |
| 12-28 05:51 | +5 | DOGE | UP | 0.52 | 0.59 | 0.35 |
| 12-28 05:51 | +10 stop | SOL | DOWN | 0.69 | 0.79 | 0.73 |
| 12-28 05:51 | +5 | SOL | DOWN | 0.69 | 0.79 | 0.73 |
| 12-28 05:51 | +10 stop | ETH | UP | 0.58 | 0.43 | -1.86 |
| 12-28 05:51 | +5 | ETH | UP | 0.58 | open |  |
| 12-28 05:51 | +10 stop | HYPE | DOWN | 0.70 | 0.85 | 1.26 |
| 12-28 05:50 | +10 stop | DOGE | UP | 0.64 | 0.42 | -2.55 |
| 12-28 05:50 | +10 stop | BTC | UP | 0.66 | 0.47 | -2.24 |
| 12-28 05:50 | +5 | DOGE | UP | 0.57 | 0.63 | 0.25 |
| 12-28 05:50 | +10 stop | NEAR | DOWN | 0.65 | 0.76 | 0.81 |
| 12-28 05:50 | +15 | NEAR | DOWN | 0.65 | 0.81 | 1.33 |
| 12-28 05:50 | +10 | NEAR | DOWN | 0.65 | 0.76 | 0.81 |
| 12-28 05:50 | +5 | NEAR | DOWN | 0.65 | 0.71 | 0.29 |
| 12-28 05:50 | +10 stop | SOL | DOWN | 0.49 | 0.59 | 0.65 |
| 12-28 05:50 | +5 | SOL | DOWN | 0.49 | 0.59 | 0.65 |
| 12-28 05:50 | +5 | DOGE | DOWN | 0.50 | 0.65 | 1.16 |
| 12-28 05:49 | +10 stop | BNB | DOWN | 0.62 | 0.39 | -2.64 |
| 12-28 05:49 | +10 stop | BTC | DOWN | 0.66 | 0.49 | -2.04 |
| 12-28 05:48 | +10 stop | ZEC | DOWN | 0.71 | 0.83 | 0.95 |
| 12-28 05:48 | +10 stop | SOL | DOWN | 0.62 | 0.76 | 1.10 |
| 12-28 05:48 | +5 | SOL | DOWN | 0.62 | 0.76 | 1.10 |
| 12-28 05:47 | +10 stop | HYPE | DOWN | 0.63 | 0.47 | -1.95 |
| 12-28 05:47 | +10 stop | XRP | DOWN | 0.66 | 0.81 | 1.23 |
| 12-28 05:47 | +10 stop | BNB | DOWN | 0.66 | 0.51 | -1.84 |
| 12-28 05:47 | +10 stop | ETH | DOWN | 0.69 | 0.48 | -2.43 |
| 12-28 05:47 | +10 | ETH | DOWN | 0.69 | 0.79 | 0.73 |
| 12-28 05:47 | +5 | ETH | DOWN | 0.69 | 0.76 | 0.42 |
| 12-28 05:47 | +10 stop | DOGE | DOWN | 0.65 | 0.42 | -2.64 |
| 12-28 05:47 | +20 | DOGE | DOWN | 0.65 | 0.87 | 1.96 |
| 12-28 05:47 | +15 | DOGE | DOWN | 0.65 | 0.87 | 1.96 |
| 12-28 05:47 | +10 | DOGE | DOWN | 0.65 | 0.87 | 1.96 |
| 12-28 05:47 | +5 | DOGE | DOWN | 0.65 | 0.71 | 0.29 |

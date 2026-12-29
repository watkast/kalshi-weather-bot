# Range-Scalp Bot

*Updated Tue Dec 29 18:29 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 105974 | 92461 | 13513 (280) | 4 | $-28384.34 | -4.3% |
| **+10¢** | 78344 | 62502 | 15842 (348) | 4 | $-27077.13 | -5.5% |
| **+15¢** | 65516 | 48487 | 17029 (435) | 5 | $-24291.61 | -5.9% |
| **+20¢** | 58319 | 40407 | 17912 (536) | 4 | $-21825.87 | -6.0% |
| **+10¢ (15¢ stop)** | 127536 | 127157 | 379 (227) | 0 | $-45153.36 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-29 18:28 | +10 stop | XRP | DOWN | 0.22 | 0.58 | 3.29 |
| 12-29 18:28 | +20 | XRP | DOWN | 0.23 | 0.58 | 3.19 |
| 12-29 18:28 | +15 | XRP | DOWN | 0.23 | 0.58 | 3.19 |
| 12-29 18:28 | +10 | XRP | DOWN | 0.23 | 0.58 | 3.19 |
| 12-29 18:28 | +10 stop | ETH | DOWN | 0.65 | 0.77 | 0.91 |
| 12-29 18:27 | +10 stop | NEAR | DOWN | 0.69 | 0.82 | 1.04 |
| 12-29 18:27 | +20 | NEAR | DOWN | 0.69 | 0.91 | 1.96 |
| 12-29 18:27 | +10 | NEAR | DOWN | 0.69 | 0.82 | 1.04 |
| 12-29 18:27 | +5 | NEAR | DOWN | 0.69 | 0.82 | 1.04 |
| 12-29 18:26 | +10 stop | BNB | DOWN | 0.67 | 0.86 | 1.66 |
| 12-29 18:26 | +10 stop | ETH | DOWN | 0.70 | 0.82 | 0.94 |
| 12-29 18:25 | +10 stop | ETH | UP | 0.56 | 0.41 | -1.85 |
| 12-29 18:25 | +10 stop | DOGE | DOWN | 0.69 | 0.84 | 1.25 |
| 12-29 18:25 | +10 stop | BNB | UP | 0.62 | 0.35 | -3.03 |
| 12-29 18:25 | +10 stop | XRP | UP | 0.49 | 0.25 | -2.72 |
| 12-29 18:25 | +5 | BNB | UP | 0.62 | open |  |
| 12-29 18:25 | +5 | BTC | DOWN | 0.70 | 0.85 | 1.26 |
| 12-29 18:24 | +5 | BNB | DOWN | 0.46 | 0.62 | 1.25 |
| 12-29 18:24 | +10 stop | NEAR | UP | 0.67 | 0.81 | 1.13 |
| 12-29 18:24 | +15 | NEAR | UP | 0.67 | open |  |
| 12-29 18:23 | +10 stop | BNB | DOWN | 0.57 | 0.39 | -2.15 |
| 12-29 18:23 | +20 | BNB | DOWN | 0.57 | 0.86 | 2.63 |
| 12-29 18:23 | +15 | BNB | DOWN | 0.57 | 0.75 | 1.48 |
| 12-29 18:23 | +10 | BNB | DOWN | 0.57 | 0.75 | 1.48 |
| 12-29 18:23 | +5 | BNB | DOWN | 0.57 | 0.63 | 0.25 |
| 12-29 18:23 | +10 stop | BTC | DOWN | 0.70 | 0.85 | 1.26 |
| 12-29 18:23 | +5 | BTC | DOWN | 0.71 | 0.79 | 0.53 |
| 12-29 18:23 | +10 stop | ETH | DOWN | 0.57 | 0.39 | -2.15 |
| 12-29 18:23 | +10 stop | XRP | DOWN | 0.65 | 0.40 | -2.83 |
| 12-29 18:23 | +20 | XRP | DOWN | 0.65 | 0.85 | 1.75 |
| 12-29 18:23 | +15 | XRP | DOWN | 0.65 | 0.85 | 1.75 |
| 12-29 18:23 | +10 | XRP | DOWN | 0.65 | 0.78 | 1.01 |
| 12-29 18:20 | +10 stop | BNB | DOWN | 0.59 | 0.74 | 1.19 |
| 12-29 18:20 | +10 | BNB | DOWN | 0.59 | 0.74 | 1.19 |
| 12-29 18:20 | +5 | BNB | DOWN | 0.71 | 0.76 | 0.22 |
| 12-29 18:19 | +10 stop | BNB | DOWN | 0.57 | 0.68 | 0.76 |
| 12-29 18:19 | +20 | BNB | DOWN | 0.57 | 0.83 | 2.32 |
| 12-29 18:19 | +15 | BNB | DOWN | 0.57 | 0.74 | 1.38 |
| 12-29 18:19 | +10 | BNB | DOWN | 0.57 | 0.68 | 0.76 |
| 12-29 18:19 | +5 | BNB | DOWN | 0.58 | 0.66 | 0.46 |

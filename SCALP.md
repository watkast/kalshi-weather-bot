# Range-Scalp Bot

*Updated Tue Dec 29 17:58 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 105925 | 92413 | 13512 (280) | 1 | $-28412.16 | -4.3% |
| **+10¢** | 78305 | 62465 | 15840 (348) | 2 | $-27112.03 | -5.5% |
| **+15¢** | 65486 | 48459 | 17027 (435) | 2 | $-24326.97 | -5.9% |
| **+20¢** | 58291 | 40382 | 17909 (536) | 3 | $-21860.72 | -6.0% |
| **+10¢ (15¢ stop)** | 127474 | 127095 | 379 (227) | 0 | $-45147.36 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-29 17:58 | +10 stop | NEAR | UP | 0.57 | 0.68 | 0.78 |
| 12-29 17:56 | +10 stop | XRP | DOWN | 0.61 | 0.78 | 1.40 |
| 12-29 17:56 | +20 | XRP | DOWN | 0.61 | 0.83 | 1.93 |
| 12-29 17:56 | +15 | XRP | DOWN | 0.61 | 0.78 | 1.40 |
| 12-29 17:56 | +10 | XRP | DOWN | 0.61 | 0.78 | 1.40 |
| 12-29 17:56 | +5 | XRP | DOWN | 0.61 | 0.70 | 0.58 |
| 12-29 17:55 | +10 stop | DOGE | UP | 0.71 | 0.81 | 0.74 |
| 12-29 17:54 | +5 | BTC | DOWN | 0.65 | 0.79 | 1.12 |
| 12-29 17:54 | +10 stop | NEAR | UP | 0.67 | 0.81 | 1.18 |
| 12-29 17:54 | +10 stop | BTC | DOWN | 0.57 | 0.34 | -2.64 |
| 12-29 17:54 | +15 | BTC | DOWN | 0.58 | 0.79 | 1.80 |
| 12-29 17:54 | +10 | BTC | DOWN | 0.59 | 0.79 | 1.71 |
| 12-29 17:54 | +5 | BTC | DOWN | 0.59 | 0.65 | 0.27 |
| 12-29 17:54 | +10 stop | DOGE | UP | 0.69 | 0.53 | -1.93 |
| 12-29 17:53 | +10 stop | BNB | DOWN | 0.67 | 0.39 | -3.13 |
| 12-29 17:53 | +15 | BNB | DOWN | 0.69 | 0.95 | 2.40 |
| 12-29 17:53 | +10 | BNB | DOWN | 0.69 | 0.95 | 2.40 |
| 12-29 17:53 | +5 | BNB | DOWN | 0.70 | 0.95 | 2.30 |
| 12-29 17:52 | +10 stop | SOL | UP | 0.67 | 0.44 | -2.64 |
| 12-29 17:52 | +10 stop | XRP | DOWN | 0.44 | 0.62 | 1.45 |
| 12-29 17:52 | +20 | XRP | DOWN | 0.45 | 0.70 | 2.17 |
| 12-29 17:52 | +15 | XRP | DOWN | 0.45 | 0.62 | 1.35 |
| 12-29 17:52 | +10 | XRP | DOWN | 0.45 | 0.62 | 1.35 |
| 12-29 17:52 | +5 | XRP | DOWN | 0.45 | 0.62 | 1.35 |
| 12-29 17:52 | +10 stop | BNB | UP | 0.65 | 0.75 | 0.70 |
| 12-29 17:51 | +10 stop | BTC | UP | 0.60 | 0.79 | 1.61 |
| 12-29 17:51 | +10 stop | ZEC | UP | 0.63 | 0.88 | 2.26 |
| 12-29 17:50 | +10 stop | DOGE | UP | 0.59 | 0.71 | 0.88 |
| 12-29 17:50 | +10 stop | NEAR | DOWN | 0.63 | 0.34 | -3.23 |
| 12-29 17:50 | +20 | NEAR | DOWN | 0.63 | open |  |
| 12-29 17:50 | +15 | NEAR | DOWN | 0.63 | open |  |
| 12-29 17:50 | +10 | NEAR | DOWN | 0.63 | open |  |
| 12-29 17:50 | +5 | NEAR | DOWN | 0.63 | open |  |
| 12-29 17:50 | +10 stop | SOL | DOWN | 0.68 | 0.49 | -2.24 |
| 12-29 17:50 | +20 | SOL | DOWN | 0.68 | 0.90 | 1.98 |
| 12-29 17:50 | +15 | SOL | DOWN | 0.68 | 0.83 | 1.24 |
| 12-29 17:50 | +10 | SOL | DOWN | 0.68 | 0.79 | 0.82 |
| 12-29 17:50 | +5 | SOL | DOWN | 0.68 | 0.79 | 0.82 |
| 12-29 17:50 | +10 stop | ETH | DOWN | 0.64 | 0.45 | -2.25 |
| 12-29 17:49 | +10 stop | BTC | DOWN | 0.67 | 0.49 | -2.14 |

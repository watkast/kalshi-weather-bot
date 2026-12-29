# Range-Scalp Bot

*Updated Tue Dec 29 15:45 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 105778 | 92278 | 13500 (280) | 1 | $-28419.13 | -4.3% |
| **+10¢** | 78186 | 62362 | 15824 (348) | 2 | $-27127.29 | -5.5% |
| **+15¢** | 65387 | 48381 | 17006 (435) | 2 | $-24320.77 | -5.9% |
| **+20¢** | 58203 | 40317 | 17886 (536) | 2 | $-21852.80 | -6.0% |
| **+10¢ (15¢ stop)** | 127277 | 126898 | 379 (227) | 0 | $-45081.09 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-29 15:43 | +10 stop | XRP | UP | 0.35 | 0.59 | 2.07 |
| 12-29 15:43 | +20 | XRP | UP | 0.35 | 0.59 | 2.07 |
| 12-29 15:43 | +15 | XRP | UP | 0.35 | 0.59 | 2.07 |
| 12-29 15:43 | +10 | XRP | UP | 0.35 | 0.59 | 2.07 |
| 12-29 15:43 | +5 | XRP | UP | 0.36 | 0.59 | 1.97 |
| 12-29 15:43 | +5 | BNB | UP | 0.49 | 0.61 | 0.85 |
| 12-29 15:42 | +5 | BNB | UP | 0.58 | 0.63 | 0.15 |
| 12-29 15:42 | +10 stop | BNB | UP | 0.70 | 0.42 | -3.13 |
| 12-29 15:42 | +20 | BNB | UP | 0.70 | open |  |
| 12-29 15:42 | +15 | BNB | UP | 0.70 | open |  |
| 12-29 15:42 | +10 | BNB | UP | 0.70 | open |  |
| 12-29 15:41 | +10 stop | DOGE | UP | 0.63 | 0.34 | -3.23 |
| 12-29 15:41 | +20 | DOGE | UP | 0.63 | open |  |
| 12-29 15:41 | +15 | DOGE | UP | 0.63 | open |  |
| 12-29 15:41 | +10 | DOGE | UP | 0.63 | open |  |
| 12-29 15:41 | +5 | DOGE | UP | 0.63 | open |  |
| 12-29 15:37 | +10 stop | BNB | UP | 0.57 | 0.75 | 1.48 |
| 12-29 15:37 | +10 stop | ETH | UP | 0.62 | 0.77 | 1.20 |
| 12-29 15:37 | +10 stop | BTC | UP | 0.59 | 0.70 | 0.78 |
| 12-29 15:37 | +10 stop | XRP | UP | 0.66 | 0.77 | 0.81 |
| 12-29 15:34 | +10 stop | DOGE | DOWN | 0.61 | 0.41 | -2.34 |
| 12-29 15:34 | +10 stop | BTC | DOWN | 0.64 | 0.38 | -2.94 |
| 12-29 15:34 | +10 stop | ETH | DOWN | 0.62 | 0.47 | -1.85 |
| 12-29 15:34 | +10 | SOL | UP | 0.67 | 0.77 | 0.71 |
| 12-29 15:34 | +5 | SOL | UP | 0.67 | 0.72 | 0.19 |
| 12-29 15:34 | +20 | ZEC | UP | 0.67 | 0.88 | 1.87 |
| 12-29 15:34 | +15 | ZEC | UP | 0.67 | 0.82 | 1.24 |
| 12-29 15:34 | +5 | ZEC | UP | 0.67 | 0.72 | 0.20 |
| 12-29 15:34 | +10 stop | BNB | DOWN | 0.63 | 0.45 | -2.15 |
| 12-29 15:32 | +5 | DOGE | UP | 0.66 | 0.72 | 0.29 |
| 12-29 15:32 | +10 stop | NEAR | UP | 0.64 | 0.77 | 1.00 |
| 12-29 15:32 | +20 | NEAR | UP | 0.64 | 0.86 | 1.94 |
| 12-29 15:32 | +15 | NEAR | UP | 0.64 | 0.79 | 1.21 |
| 12-29 15:32 | +10 | NEAR | UP | 0.64 | 0.77 | 1.00 |
| 12-29 15:32 | +5 | NEAR | UP | 0.64 | 0.71 | 0.38 |
| 12-29 15:32 | +10 | ZEC | UP | 0.71 | 0.82 | 0.84 |
| 12-29 15:31 | +10 stop | ETH | UP | 0.60 | 0.44 | -1.95 |
| 12-29 15:31 | +10 | ETH | UP | 0.60 | 0.71 | 0.78 |
| 12-29 15:31 | +5 | ETH | UP | 0.67 | 0.77 | 0.71 |
| 12-29 15:31 | +10 stop | HYPE | UP | 0.71 | 0.85 | 1.16 |

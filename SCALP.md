# Range-Scalp Bot

*Updated Mon Nov 30 05:08 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 76287 | 66522 | 9765 (172) | 0 | $-20798.23 | -4.3% |
| **+10¢** | 56812 | 45410 | 11402 (219) | 0 | $-19428.89 | -5.4% |
| **+15¢** | 47576 | 35303 | 12273 (279) | 0 | $-17417.50 | -5.8% |
| **+20¢** | 42336 | 29423 | 12913 (348) | 0 | $-15750.49 | -5.9% |
| **+10¢ (15¢ stop)** | 92915 | 92691 | 224 (136) | 0 | $-34507.32 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 11-30 05:02 | +10 stop | NEAR | UP | 0.64 | 0.84 | 1.73 |
| 11-30 05:02 | +20 | NEAR | UP | 0.64 | 0.84 | 1.73 |
| 11-30 05:02 | +15 | NEAR | UP | 0.64 | 0.84 | 1.73 |
| 11-30 05:02 | +10 | NEAR | UP | 0.64 | 0.84 | 1.73 |
| 11-30 05:02 | +5 | NEAR | UP | 0.66 | 0.71 | 0.21 |
| 11-30 04:58 | +10 stop | SOL | UP | 0.44 | 0.66 | 1.86 |
| 11-30 04:58 | +10 stop | DOGE | UP | 0.37 | 0.60 | 1.96 |
| 11-30 04:58 | +5 | DOGE | UP | 0.39 | 0.60 | 1.76 |
| 11-30 04:57 | +5 | DOGE | DOWN | 0.47 | 0.58 | 0.74 |
| 11-30 04:56 | +10 stop | BTC | UP | 0.71 | 0.82 | 0.84 |
| 11-30 04:56 | +5 | BTC | UP | 0.70 | 0.82 | 0.94 |
| 11-30 04:56 | +10 stop | BTC | UP | 0.55 | 0.65 | 0.66 |
| 11-30 04:56 | +5 | BTC | UP | 0.55 | 0.65 | 0.66 |
| 11-30 04:55 | +5 | HYPE | UP | 0.70 | 0.78 | 0.52 |
| 11-30 04:55 | +10 stop | ZEC | UP | 0.69 | 0.81 | 0.94 |
| 11-30 04:55 | +10 stop | SOL | DOWN | 0.62 | 0.75 | 0.99 |
| 11-30 04:55 | +10 stop | DOGE | DOWN | 0.63 | 0.46 | -2.05 |
| 11-30 04:55 | +10 | DOGE | DOWN | 0.63 | yes | -6.47 |
| 11-30 04:55 | +5 | DOGE | DOWN | 0.63 | 0.70 | 0.38 |
| 11-30 04:54 | +10 stop | HYPE | UP | 0.63 | 0.74 | 0.79 |
| 11-30 04:54 | +10 stop | DOGE | DOWN | 0.54 | 0.65 | 0.76 |
| 11-30 04:54 | +10 | DOGE | DOWN | 0.54 | 0.65 | 0.76 |
| 11-30 04:54 | +5 | DOGE | DOWN | 0.54 | 0.65 | 0.76 |
| 11-30 04:54 | +10 stop | HYPE | DOWN | 0.39 | 0.60 | 1.76 |
| 11-30 04:54 | +10 stop | ETH | DOWN | 0.57 | 0.41 | -1.95 |
| 11-30 04:54 | +10 stop | ZEC | DOWN | 0.64 | 0.48 | -1.95 |
| 11-30 04:54 | +15 | ZEC | DOWN | 0.64 | yes | -6.57 |
| 11-30 04:54 | +10 | ZEC | DOWN | 0.64 | yes | -6.57 |
| 11-30 04:54 | +5 | ZEC | DOWN | 0.64 | yes | -6.57 |
| 11-30 04:54 | +10 stop | XRP | UP | 0.71 | 0.83 | 0.95 |
| 11-30 04:54 | +20 | XRP | UP | 0.71 | 0.97 | 2.40 |
| 11-30 04:54 | +15 | XRP | UP | 0.71 | 0.87 | 1.37 |
| 11-30 04:54 | +10 | XRP | UP | 0.71 | 0.83 | 0.95 |
| 11-30 04:54 | +5 | XRP | UP | 0.71 | 0.76 | 0.22 |
| 11-30 04:54 | +5 | BTC | UP | 0.49 | 0.62 | 0.95 |
| 11-30 04:54 | +10 stop | DOGE | UP | 0.39 | 0.56 | 1.35 |
| 11-30 04:54 | +10 | DOGE | UP | 0.39 | 0.56 | 1.35 |
| 11-30 04:54 | +5 | DOGE | UP | 0.39 | 0.56 | 1.35 |
| 11-30 04:53 | +10 stop | HYPE | UP | 0.67 | 0.41 | -2.93 |
| 11-30 04:52 | +10 stop | BNB | UP | 0.58 | 0.32 | -2.91 |

# Range-Scalp Bot

*Updated Mon Nov 30 17:40 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 76768 | 66934 | 9834 (172) | 5 | $-20993.28 | -4.3% |
| **+10¢** | 57154 | 45664 | 11490 (219) | 7 | $-19689.46 | -5.5% |
| **+15¢** | 47862 | 35493 | 12369 (279) | 7 | $-17711.04 | -5.9% |
| **+20¢** | 42589 | 29579 | 13010 (348) | 7 | $-16023.51 | -6.0% |
| **+10¢ (15¢ stop)** | 93541 | 93312 | 229 (138) | 2 | $-34842.41 | -6.0% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 11-30 17:39 | +10 stop | SOL | UP | 0.65 | open |  |
| 11-30 17:39 | +10 stop | ZEC | DOWN | 0.56 | open |  |
| 11-30 17:39 | +15 | ZEC | DOWN | 0.57 | open |  |
| 11-30 17:39 | +10 | ZEC | DOWN | 0.57 | open |  |
| 11-30 17:39 | +5 | ZEC | DOWN | 0.56 | 0.63 | 0.35 |
| 11-30 17:39 | +10 | SOL | DOWN | 0.65 | open |  |
| 11-30 17:39 | +5 | SOL | DOWN | 0.64 | open |  |
| 11-30 17:38 | +10 stop | XRP | DOWN | 0.59 | 0.41 | -2.14 |
| 11-30 17:38 | +10 stop | BTC | UP | 0.64 | 0.82 | 1.52 |
| 11-30 17:36 | +10 stop | DOGE | DOWN | 0.33 | 0.56 | 1.96 |
| 11-30 17:36 | +10 stop | BTC | UP | 0.60 | 0.71 | 0.78 |
| 11-30 17:36 | +10 stop | ETH | UP | 0.69 | 0.89 | 1.78 |
| 11-30 17:35 | +10 stop | HYPE | UP | 0.65 | 0.78 | 1.01 |
| 11-30 17:35 | +10 stop | SOL | DOWN | 0.68 | 0.42 | -2.94 |
| 11-30 17:35 | +5 | SOL | DOWN | 0.68 | 0.75 | 0.40 |
| 11-30 17:35 | +10 stop | NEAR | DOWN | 0.61 | 0.45 | -1.95 |
| 11-30 17:35 | +5 | NEAR | DOWN | 0.61 | 0.69 | 0.48 |
| 11-30 17:35 | +10 stop | BNB | DOWN | 0.55 | 0.40 | -1.85 |
| 11-30 17:35 | +5 | DOGE | DOWN | 0.71 | open |  |
| 11-30 17:34 | +10 stop | SOL | DOWN | 0.62 | 0.73 | 0.79 |
| 11-30 17:34 | +10 stop | ZEC | DOWN | 0.65 | 0.77 | 0.91 |
| 11-30 17:34 | +10 stop | DOGE | DOWN | 0.59 | 0.69 | 0.68 |
| 11-30 17:34 | +10 stop | XRP | UP | 0.65 | 0.50 | -1.84 |
| 11-30 17:34 | +20 | XRP | UP | 0.64 | 0.84 | 1.73 |
| 11-30 17:34 | +15 | XRP | UP | 0.64 | 0.84 | 1.73 |
| 11-30 17:34 | +10 | XRP | UP | 0.65 | 0.77 | 0.91 |
| 11-30 17:34 | +5 | XRP | UP | 0.65 | 0.74 | 0.60 |
| 11-30 17:34 | +10 stop | ETH | UP | 0.67 | 0.50 | -2.04 |
| 11-30 17:33 | +5 | BTC | UP | 0.70 | 0.82 | 0.94 |
| 11-30 17:33 | +10 stop | NEAR | UP | 0.48 | 0.31 | -2.03 |
| 11-30 17:33 | +10 stop | ZEC | UP | 0.60 | 0.40 | -2.34 |
| 11-30 17:32 | +10 stop | HYPE | UP | 0.68 | 0.53 | -1.84 |
| 11-30 17:32 | +10 stop | SOL | UP | 0.64 | 0.47 | -2.05 |
| 11-30 17:32 | +10 stop | BNB | UP | 0.69 | 0.52 | -2.03 |
| 11-30 17:32 | +10 stop | DOGE | UP | 0.66 | 0.45 | -2.44 |
| 11-30 17:32 | +10 stop | BTC | UP | 0.70 | 0.51 | -2.23 |
| 11-30 17:32 | +20 | BTC | UP | 0.69 | 0.89 | 1.78 |
| 11-30 17:32 | +15 | BTC | UP | 0.69 | 0.85 | 1.36 |
| 11-30 17:32 | +10 | BTC | UP | 0.69 | 0.82 | 1.04 |
| 11-30 17:32 | +5 | BTC | UP | 0.69 | 0.75 | 0.31 |

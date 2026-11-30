# Range-Scalp Bot

*Updated Mon Nov 30 05:59 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 76338 | 66572 | 9766 (172) | 3 | $-20771.69 | -4.3% |
| **+10¢** | 56849 | 45445 | 11404 (219) | 4 | $-19404.71 | -5.4% |
| **+15¢** | 47605 | 35330 | 12275 (279) | 4 | $-17389.07 | -5.8% |
| **+20¢** | 42360 | 29445 | 12915 (348) | 4 | $-15719.01 | -5.9% |
| **+10¢ (15¢ stop)** | 92978 | 92754 | 224 (136) | 0 | $-34497.08 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 11-30 05:57 | +10 stop | XRP | DOWN | 0.57 | 0.80 | 2.00 |
| 11-30 05:56 | +10 stop | DOGE | DOWN | 0.65 | 0.89 | 2.17 |
| 11-30 05:56 | +5 | DOGE | DOWN | 0.66 | 0.71 | 0.24 |
| 11-30 05:56 | +10 stop | SOL | UP | 0.59 | 0.44 | -1.85 |
| 11-30 05:56 | +10 stop | NEAR | UP | 0.56 | 0.05 | -5.36 |
| 11-30 05:56 | +5 | NEAR | UP | 0.56 | open |  |
| 11-30 05:56 | +10 stop | BTC | DOWN | 0.64 | 0.76 | 0.90 |
| 11-30 05:55 | +10 stop | DOGE | DOWN | 0.34 | 0.56 | 1.86 |
| 11-30 05:54 | +10 stop | SOL | UP | 0.61 | 0.74 | 0.99 |
| 11-30 05:54 | +10 stop | DOGE | DOWN | 0.69 | 0.54 | -1.83 |
| 11-30 05:54 | +10 stop | BNB | DOWN | 0.60 | 0.72 | 0.88 |
| 11-30 05:53 | +10 | BTC | DOWN | 0.69 | 0.83 | 1.15 |
| 11-30 05:53 | +10 stop | NEAR | DOWN | 0.67 | 0.50 | -2.04 |
| 11-30 05:53 | +5 | BTC | DOWN | 0.65 | 0.71 | 0.29 |
| 11-30 05:53 | +10 stop | ETH | DOWN | 0.65 | 0.75 | 0.70 |
| 11-30 05:53 | +10 stop | BTC | DOWN | 0.67 | 0.51 | -1.94 |
| 11-30 05:53 | +10 stop | DOGE | UP | 0.52 | 0.36 | -1.95 |
| 11-30 05:53 | +10 | DOGE | UP | 0.53 | open |  |
| 11-30 05:53 | +5 | DOGE | UP | 0.53 | 0.58 | 0.17 |
| 11-30 05:52 | +10 stop | NEAR | UP | 0.61 | 0.35 | -2.93 |
| 11-30 05:52 | +20 | NEAR | UP | 0.61 | open |  |
| 11-30 05:52 | +15 | NEAR | UP | 0.61 | open |  |
| 11-30 05:52 | +10 | NEAR | UP | 0.61 | open |  |
| 11-30 05:52 | +5 | NEAR | UP | 0.61 | 0.70 | 0.58 |
| 11-30 05:52 | +10 stop | BNB | UP | 0.63 | 0.45 | -2.12 |
| 11-30 05:52 | +15 | BNB | UP | 0.63 | open |  |
| 11-30 05:52 | +10 | BNB | UP | 0.63 | open |  |
| 11-30 05:52 | +5 | BNB | UP | 0.63 | open |  |
| 11-30 05:51 | +10 stop | ETH | UP | 0.66 | 0.50 | -1.94 |
| 11-30 05:51 | +20 | ETH | UP | 0.66 | open |  |
| 11-30 05:51 | +15 | ETH | UP | 0.66 | open |  |
| 11-30 05:51 | +10 | ETH | UP | 0.66 | open |  |
| 11-30 05:51 | +5 | ETH | UP | 0.66 | open |  |
| 11-30 05:51 | +10 stop | SOL | UP | 0.70 | 0.44 | -2.93 |
| 11-30 05:51 | +10 stop | BTC | UP | 0.64 | 0.49 | -1.85 |
| 11-30 05:51 | +10 stop | XRP | UP | 0.67 | 0.77 | 0.71 |
| 11-30 05:49 | +10 stop | SOL | UP | 0.58 | 0.69 | 0.77 |
| 11-30 05:49 | +10 stop | BTC | UP | 0.57 | 0.72 | 1.17 |
| 11-30 05:49 | +10 stop | XRP | UP | 0.56 | 0.71 | 1.17 |
| 11-30 05:49 | +10 stop | ETH | UP | 0.58 | 0.73 | 1.18 |

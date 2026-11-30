# Range-Scalp Bot

*Updated Mon Nov 30 03:45 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 76193 | 66446 | 9747 (172) | 1 | $-20717.63 | -4.3% |
| **+10¢** | 56746 | 45366 | 11380 (219) | 1 | $-19332.32 | -5.4% |
| **+15¢** | 47521 | 35271 | 12250 (278) | 1 | $-17329.61 | -5.8% |
| **+20¢** | 42288 | 29399 | 12889 (347) | 1 | $-15653.82 | -5.9% |
| **+10¢ (15¢ stop)** | 92792 | 92568 | 224 (136) | 1 | $-34448.21 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 11-30 03:45 | +10 stop | BNB | UP | 0.67 | open |  |
| 11-30 03:45 | +20 | BNB | UP | 0.67 | open |  |
| 11-30 03:45 | +15 | BNB | UP | 0.67 | open |  |
| 11-30 03:45 | +10 | BNB | UP | 0.67 | open |  |
| 11-30 03:45 | +5 | BNB | UP | 0.67 | open |  |
| 11-30 03:42 | +10 stop | ETH | DOWN | 0.59 | 0.40 | -2.24 |
| 11-30 03:42 | +20 | ETH | DOWN | 0.59 | yes | -6.07 |
| 11-30 03:42 | +15 | ETH | DOWN | 0.59 | yes | -6.07 |
| 11-30 03:42 | +10 | ETH | DOWN | 0.59 | yes | -6.07 |
| 11-30 03:42 | +5 | ETH | DOWN | 0.60 | yes | -6.17 |
| 11-30 03:42 | +15 | HYPE | DOWN | 0.40 | 0.63 | 1.96 |
| 11-30 03:42 | +10 stop | HYPE | DOWN | 0.52 | 0.63 | 0.75 |
| 11-30 03:42 | +10 | HYPE | DOWN | 0.51 | 0.63 | 0.85 |
| 11-30 03:42 | +5 | HYPE | DOWN | 0.51 | 0.63 | 0.85 |
| 11-30 03:42 | +10 stop | SOL | UP | 0.59 | 0.39 | -2.34 |
| 11-30 03:42 | +10 stop | BTC | UP | 0.67 | 0.82 | 1.23 |
| 11-30 03:42 | +10 stop | NEAR | UP | 0.54 | 0.35 | -2.24 |
| 11-30 03:42 | +10 | NEAR | UP | 0.36 | 0.55 | 1.55 |
| 11-30 03:42 | +5 | NEAR | UP | 0.36 | 0.55 | 1.55 |
| 11-30 03:41 | +10 stop | HYPE | DOWN | 0.48 | 0.59 | 0.75 |
| 11-30 03:41 | +20 | HYPE | DOWN | 0.48 | yes | -4.98 |
| 11-30 03:41 | +15 | HYPE | DOWN | 0.48 | 0.63 | 1.15 |
| 11-30 03:41 | +10 | HYPE | DOWN | 0.49 | 0.59 | 0.65 |
| 11-30 03:41 | +5 | HYPE | DOWN | 0.50 | 0.59 | 0.55 |
| 11-30 03:41 | +10 | NEAR | DOWN | 0.37 | 0.56 | 1.55 |
| 11-30 03:41 | +5 | NEAR | DOWN | 0.37 | 0.56 | 1.55 |
| 11-30 03:40 | +10 stop | DOGE | UP | 0.63 | 0.73 | 0.69 |
| 11-30 03:40 | +5 | DOGE | UP | 0.62 | 0.73 | 0.79 |
| 11-30 03:40 | +10 | NEAR | DOWN | 0.61 | 0.71 | 0.68 |
| 11-30 03:40 | +5 | NEAR | DOWN | 0.61 | 0.71 | 0.68 |
| 11-30 03:40 | +10 stop | BNB | DOWN | 0.52 | 0.68 | 1.26 |
| 11-30 03:40 | +10 stop | BTC | DOWN | 0.58 | 0.38 | -2.35 |
| 11-30 03:40 | +5 | DOGE | DOWN | 0.44 | 0.60 | 1.26 |
| 11-30 03:38 | +10 stop | ETH | DOWN | 0.70 | 0.85 | 1.26 |
| 11-30 03:38 | +10 | ETH | DOWN | 0.70 | 0.85 | 1.26 |
| 11-30 03:38 | +5 | ETH | DOWN | 0.70 | 0.75 | 0.21 |
| 11-30 03:37 | +10 | DOGE | DOWN | 0.57 | yes | -5.88 |
| 11-30 03:37 | +5 | DOGE | DOWN | 0.56 | 0.65 | 0.56 |
| 11-30 03:36 | +15 | NEAR | DOWN | 0.65 | yes | -6.66 |
| 11-30 03:36 | +10 stop | ETH | DOWN | 0.64 | 0.74 | 0.69 |

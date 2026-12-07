# Range-Scalp Bot

*Updated Mon Dec 07 05:23 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 81434 | 71019 | 10415 (192) | 5 | $-22126.94 | -4.3% |
| **+10¢** | 60535 | 48346 | 12189 (240) | 5 | $-20939.81 | -5.5% |
| **+15¢** | 50714 | 37593 | 13121 (302) | 8 | $-18881.98 | -5.9% |
| **+20¢** | 45135 | 31330 | 13805 (376) | 8 | $-17102.65 | -6.0% |
| **+10¢ (15¢ stop)** | 98910 | 98655 | 255 (151) | 4 | $-36457.85 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-07 05:23 | +10 stop | SOL | DOWN | 0.60 | open |  |
| 12-07 05:23 | +10 stop | BTC | UP | 0.68 | 0.81 | 1.03 |
| 12-07 05:23 | +15 | BTC | UP | 0.68 | open |  |
| 12-07 05:23 | +10 | BTC | UP | 0.68 | 0.81 | 1.03 |
| 12-07 05:23 | +5 | BTC | UP | 0.68 | 0.81 | 1.03 |
| 12-07 05:22 | +10 stop | DOGE | UP | 0.58 | 0.68 | 0.66 |
| 12-07 05:22 | +15 | DOGE | UP | 0.58 | open |  |
| 12-07 05:22 | +10 | DOGE | UP | 0.58 | 0.68 | 0.66 |
| 12-07 05:22 | +5 | DOGE | UP | 0.58 | 0.68 | 0.66 |
| 12-07 05:22 | +5 | ZEC | UP | 0.62 | open |  |
| 12-07 05:21 | +10 stop | XRP | DOWN | 0.65 | open |  |
| 12-07 05:21 | +10 stop | NEAR | DOWN | 0.67 | 0.78 | 0.77 |
| 12-07 05:21 | +10 stop | ZEC | UP | 0.56 | open |  |
| 12-07 05:21 | +15 | ZEC | UP | 0.55 | open |  |
| 12-07 05:21 | +10 | ZEC | UP | 0.55 | open |  |
| 12-07 05:21 | +5 | ZEC | UP | 0.55 | 0.60 | 0.15 |
| 12-07 05:21 | +10 stop | SOL | UP | 0.58 | 0.36 | -2.55 |
| 12-07 05:21 | +15 | SOL | UP | 0.58 | open |  |
| 12-07 05:21 | +10 | SOL | UP | 0.58 | open |  |
| 12-07 05:21 | +5 | SOL | UP | 0.58 | open |  |
| 12-07 05:21 | +10 stop | ETH | DOWN | 0.70 | open |  |
| 12-07 05:21 | +10 stop | ETH | UP | 0.33 | 0.65 | 2.88 |
| 12-07 05:19 | +10 stop | BNB | UP | 0.63 | 0.74 | 0.79 |
| 12-07 05:19 | +10 | BNB | UP | 0.63 | 0.74 | 0.79 |
| 12-07 05:19 | +5 | BNB | UP | 0.63 | 0.71 | 0.48 |
| 12-07 05:19 | +10 stop | NEAR | UP | 0.61 | 0.37 | -2.74 |
| 12-07 05:19 | +10 | NEAR | UP | 0.61 | open |  |
| 12-07 05:19 | +5 | NEAR | UP | 0.61 | open |  |
| 12-07 05:19 | +10 stop | ETH | UP | 0.52 | 0.64 | 0.85 |
| 12-07 05:18 | +5 | SOL | UP | 0.68 | 0.77 | 0.62 |
| 12-07 05:18 | +10 stop | XRP | DOWN | 0.53 | 0.65 | 0.86 |
| 12-07 05:18 | +5 | BNB | UP | 0.57 | 0.65 | 0.46 |
| 12-07 05:18 | +5 | DOGE | UP | 0.62 | 0.79 | 1.41 |
| 12-07 05:18 | +10 stop | NEAR | UP | 0.64 | 0.77 | 1.00 |
| 12-07 05:18 | +10 | NEAR | UP | 0.65 | 0.77 | 0.91 |
| 12-07 05:18 | +5 | NEAR | UP | 0.65 | 0.70 | 0.19 |
| 12-07 05:17 | +10 | ZEC | UP | 0.65 | 0.76 | 0.81 |
| 12-07 05:17 | +5 | ETH | UP | 0.61 | open |  |
| 12-07 05:17 | +5 | ZEC | UP | 0.67 | 0.76 | 0.61 |
| 12-07 05:17 | +10 stop | BNB | UP | 0.67 | 0.78 | 0.81 |

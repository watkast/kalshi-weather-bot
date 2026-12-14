# Range-Scalp Bot

*Updated Mon Dec 14 13:23 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 86335 | 75297 | 11038 (216) | 4 | $-23361.38 | -4.3% |
| **+10¢** | 64108 | 51195 | 12913 (270) | 5 | $-22004.25 | -5.5% |
| **+15¢** | 53653 | 39747 | 13906 (339) | 6 | $-19934.73 | -5.9% |
| **+20¢** | 47745 | 33115 | 14630 (417) | 6 | $-18035.46 | -6.0% |
| **+10¢ (15¢ stop)** | 104702 | 104414 | 288 (175) | 0 | $-38352.01 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-14 13:22 | +5 | BNB | UP | 0.64 | 0.72 | 0.48 |
| 12-14 13:21 | +10 stop | BTC | UP | 0.59 | 0.76 | 1.40 |
| 12-14 13:21 | +10 stop | XRP | UP | 0.47 | 0.69 | 1.87 |
| 12-14 13:21 | +10 stop | ETH | UP | 0.60 | 0.76 | 1.30 |
| 12-14 13:21 | +10 stop | BNB | UP | 0.54 | 0.72 | 1.45 |
| 12-14 13:21 | +20 | BNB | UP | 0.54 | 0.84 | 2.72 |
| 12-14 13:21 | +15 | BNB | UP | 0.54 | 0.72 | 1.45 |
| 12-14 13:21 | +10 | BNB | UP | 0.55 | 0.72 | 1.37 |
| 12-14 13:21 | +5 | BNB | UP | 0.54 | 0.59 | 0.15 |
| 12-14 13:20 | +5 | NEAR | UP | 0.70 | 0.87 | 1.44 |
| 12-14 13:20 | +10 | ZEC | UP | 0.57 | 0.78 | 1.79 |
| 12-14 13:20 | +5 | ZEC | UP | 0.57 | 0.64 | 0.35 |
| 12-14 13:19 | +10 stop | SOL | UP | 0.67 | 0.80 | 1.02 |
| 12-14 13:19 | +5 | SOL | UP | 0.67 | 0.73 | 0.30 |
| 12-14 13:19 | +10 stop | NEAR | UP | 0.65 | 0.87 | 1.96 |
| 12-14 13:19 | +10 stop | BTC | DOWN | 0.65 | 0.48 | -2.04 |
| 12-14 13:19 | +15 | BTC | DOWN | 0.65 | open |  |
| 12-14 13:19 | +10 | BTC | DOWN | 0.65 | open |  |
| 12-14 13:19 | +5 | BTC | DOWN | 0.65 | open |  |
| 12-14 13:19 | +10 stop | ETH | DOWN | 0.66 | 0.51 | -1.84 |
| 12-14 13:19 | +20 | ETH | DOWN | 0.66 | open |  |
| 12-14 13:19 | +15 | ETH | DOWN | 0.66 | open |  |
| 12-14 13:19 | +10 | ETH | DOWN | 0.66 | open |  |
| 12-14 13:19 | +5 | ETH | DOWN | 0.66 | open |  |
| 12-14 13:19 | +10 stop | DOGE | DOWN | 0.68 | 0.50 | -2.14 |
| 12-14 13:19 | +15 | DOGE | DOWN | 0.68 | open |  |
| 12-14 13:19 | +10 | DOGE | DOWN | 0.68 | open |  |
| 12-14 13:19 | +5 | DOGE | DOWN | 0.68 | open |  |
| 12-14 13:19 | +10 stop | XRP | DOWN | 0.67 | 0.47 | -2.33 |
| 12-14 13:19 | +10 | XRP | DOWN | 0.67 | open |  |
| 12-14 13:19 | +5 | XRP | DOWN | 0.67 | open |  |
| 12-14 13:18 | +5 | SOL | DOWN | 0.48 | 0.57 | 0.54 |
| 12-14 13:18 | +10 stop | ZEC | DOWN | 0.50 | 0.35 | -1.84 |
| 12-14 13:18 | +20 | ZEC | DOWN | 0.50 | open |  |
| 12-14 13:18 | +15 | ZEC | DOWN | 0.49 | open |  |
| 12-14 13:18 | +10 | ZEC | DOWN | 0.49 | 0.59 | 0.65 |
| 12-14 13:18 | +5 | ZEC | DOWN | 0.50 | 0.58 | 0.44 |
| 12-14 13:18 | +10 stop | NEAR | DOWN | 0.61 | 0.43 | -2.15 |
| 12-14 13:17 | +10 stop | SOL | DOWN | 0.64 | 0.47 | -2.04 |
| 12-14 13:17 | +20 | SOL | DOWN | 0.64 | open |  |

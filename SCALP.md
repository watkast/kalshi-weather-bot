# Range-Scalp Bot

*Updated Wed Dec 23 05:01 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 96964 | 84576 | 12388 (251) | 0 | $-26158.12 | -4.3% |
| **+10¢** | 71785 | 57292 | 14493 (307) | 0 | $-24781.38 | -5.5% |
| **+15¢** | 60091 | 44500 | 15591 (391) | 0 | $-22231.79 | -5.9% |
| **+20¢** | 53428 | 37027 | 16401 (482) | 0 | $-20098.56 | -6.0% |
| **+10¢ (15¢ stop)** | 116995 | 116653 | 342 (203) | 0 | $-42170.57 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-23 04:56 | +5 | XRP | UP | 0.59 | 0.73 | 1.09 |
| 12-23 04:53 | +10 stop | SOL | DOWN | 0.71 | 0.87 | 1.37 |
| 12-23 04:53 | +10 stop | XRP | UP | 0.56 | 0.73 | 1.42 |
| 12-23 04:53 | +15 | XRP | UP | 0.55 | 0.73 | 1.48 |
| 12-23 04:53 | +10 | XRP | UP | 0.56 | 0.73 | 1.38 |
| 12-23 04:53 | +5 | XRP | UP | 0.56 | 0.61 | 0.15 |
| 12-23 04:53 | +10 stop | BNB | DOWN | 0.69 | 0.86 | 1.46 |
| 12-23 04:53 | +10 stop | BNB | DOWN | 0.55 | 0.66 | 0.76 |
| 12-23 04:52 | +10 stop | ZEC | DOWN | 0.65 | 0.46 | -2.21 |
| 12-23 04:51 | +10 stop | BNB | UP | 0.57 | 0.41 | -1.95 |
| 12-23 04:51 | +15 | BNB | UP | 0.58 | no | -5.98 |
| 12-23 04:51 | +10 | BNB | UP | 0.58 | no | -5.98 |
| 12-23 04:51 | +5 | BNB | UP | 0.58 | no | -5.98 |
| 12-23 04:51 | +10 stop | SOL | UP | 0.62 | 0.44 | -2.18 |
| 12-23 04:51 | +10 | SOL | UP | 0.62 | no | -6.40 |
| 12-23 04:51 | +5 | SOL | UP | 0.62 | no | -6.40 |
| 12-23 04:51 | +10 stop | ZEC | UP | 0.59 | 0.37 | -2.54 |
| 12-23 04:51 | +10 | ZEC | UP | 0.59 | no | -6.07 |
| 12-23 04:51 | +5 | ZEC | UP | 0.59 | no | -6.07 |
| 12-23 04:50 | +5 | DOGE | UP | 0.65 | no | -6.66 |
| 12-23 04:50 | +5 | BTC | UP | 0.66 | no | -6.76 |
| 12-23 04:50 | +10 stop | NEAR | UP | 0.67 | 0.43 | -2.74 |
| 12-23 04:50 | +10 | NEAR | UP | 0.71 | no | -7.25 |
| 12-23 04:50 | +5 | NEAR | UP | 0.71 | no | -7.25 |
| 12-23 04:49 | +10 stop | NEAR | UP | 0.55 | 0.65 | 0.66 |
| 12-23 04:49 | +10 | NEAR | UP | 0.55 | 0.65 | 0.66 |
| 12-23 04:49 | +5 | NEAR | UP | 0.55 | 0.65 | 0.66 |
| 12-23 04:49 | +10 stop | DOGE | UP | 0.65 | 0.39 | -2.93 |
| 12-23 04:49 | +5 | DOGE | UP | 0.65 | 0.71 | 0.29 |
| 12-23 04:49 | +5 | HYPE | DOWN | 0.58 | 0.80 | 1.90 |
| 12-23 04:48 | +10 stop | NEAR | UP | 0.50 | 0.63 | 0.95 |
| 12-23 04:48 | +10 | NEAR | UP | 0.50 | 0.63 | 0.95 |
| 12-23 04:48 | +5 | NEAR | UP | 0.50 | 0.63 | 0.95 |
| 12-23 04:48 | +5 | ETH | UP | 0.66 | no | -6.76 |
| 12-23 04:48 | +5 | HYPE | UP | 0.53 | 0.61 | 0.45 |
| 12-23 04:47 | +10 stop | ZEC | UP | 0.61 | 0.45 | -1.95 |
| 12-23 04:47 | +20 | ZEC | UP | 0.60 | no | -6.17 |
| 12-23 04:47 | +15 | ZEC | UP | 0.60 | no | -6.17 |
| 12-23 04:47 | +10 | ZEC | UP | 0.60 | 0.71 | 0.78 |
| 12-23 04:47 | +5 | ZEC | UP | 0.60 | 0.68 | 0.47 |

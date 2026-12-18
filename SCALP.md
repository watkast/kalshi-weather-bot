# Range-Scalp Bot

*Updated Fri Dec 18 20:22 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 90435 | 78895 | 11540 (233) | 7 | $-24242.69 | -4.3% |
| **+10¢** | 67059 | 53564 | 13495 (290) | 8 | $-22775.54 | -5.4% |
| **+15¢** | 56150 | 41629 | 14521 (368) | 8 | $-20412.25 | -5.8% |
| **+20¢** | 49958 | 34693 | 15265 (451) | 8 | $-18293.04 | -5.8% |
| **+10¢ (15¢ stop)** | 109385 | 109078 | 307 (187) | 5 | $-39648.37 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-18 20:22 | +10 stop | ZEC | DOWN | 0.64 | open |  |
| 12-18 20:21 | +10 stop | BTC | DOWN | 0.52 | open |  |
| 12-18 20:21 | +5 | XRP | UP | 0.56 | open |  |
| 12-18 20:21 | +5 | BNB | UP | 0.62 | open |  |
| 12-18 20:21 | +10 stop | SOL | UP | 0.58 | 0.31 | -3.03 |
| 12-18 20:21 | +10 | SOL | UP | 0.58 | open |  |
| 12-18 20:21 | +5 | SOL | UP | 0.58 | open |  |
| 12-18 20:20 | +10 stop | NEAR | DOWN | 0.68 | 0.79 | 0.78 |
| 12-18 20:20 | +10 stop | ZEC | UP | 0.59 | 0.44 | -1.85 |
| 12-18 20:20 | +5 | NEAR | DOWN | 0.60 | 0.69 | 0.60 |
| 12-18 20:20 | +5 | XRP | UP | 0.64 | 0.70 | 0.28 |
| 12-18 20:20 | +5 | BNB | UP | 0.62 | 0.67 | 0.17 |
| 12-18 20:19 | +5 | NEAR | UP | 0.42 | 0.55 | 0.94 |
| 12-18 20:19 | +10 stop | XRP | UP | 0.62 | open |  |
| 12-18 20:19 | +10 | XRP | UP | 0.62 | open |  |
| 12-18 20:19 | +5 | XRP | UP | 0.62 | 0.68 | 0.27 |
| 12-18 20:19 | +5 | BNB | UP | 0.55 | 0.68 | 0.96 |
| 12-18 20:19 | +10 stop | ETH | UP | 0.69 | 0.53 | -1.93 |
| 12-18 20:19 | +10 | ETH | UP | 0.69 | open |  |
| 12-18 20:19 | +5 | ETH | UP | 0.69 | open |  |
| 12-18 20:18 | +10 stop | ZEC | DOWN | 0.63 | 0.46 | -2.05 |
| 12-18 20:18 | +10 | ZEC | DOWN | 0.63 | open |  |
| 12-18 20:18 | +5 | DOGE | UP | 0.62 | open |  |
| 12-18 20:18 | +5 | ZEC | DOWN | 0.65 | open |  |
| 12-18 20:18 | +5 | BNB | UP | 0.62 | 0.71 | 0.58 |
| 12-18 20:17 | +5 | XRP | UP | 0.66 | 0.72 | 0.29 |
| 12-18 20:17 | +5 | SOL | UP | 0.67 | 0.76 | 0.65 |
| 12-18 20:17 | +10 stop | BTC | UP | 0.61 | 0.46 | -1.85 |
| 12-18 20:17 | +20 | BTC | UP | 0.61 | open |  |
| 12-18 20:17 | +15 | BTC | UP | 0.61 | open |  |
| 12-18 20:17 | +10 | BTC | UP | 0.61 | open |  |
| 12-18 20:17 | +5 | BTC | UP | 0.61 | open |  |
| 12-18 20:17 | +10 stop | ZEC | DOWN | 0.52 | 0.65 | 0.96 |
| 12-18 20:17 | +20 | ZEC | DOWN | 0.52 | open |  |
| 12-18 20:17 | +15 | ZEC | DOWN | 0.52 | open |  |
| 12-18 20:17 | +10 | ZEC | DOWN | 0.53 | 0.65 | 0.86 |
| 12-18 20:17 | +5 | ZEC | DOWN | 0.53 | 0.59 | 0.25 |
| 12-18 20:17 | +5 | HYPE | UP | 0.66 | 0.74 | 0.50 |
| 12-18 20:16 | +5 | SOL | UP | 0.66 | 0.74 | 0.50 |
| 12-18 20:16 | +10 stop | HYPE | UP | 0.57 | 0.74 | 1.38 |

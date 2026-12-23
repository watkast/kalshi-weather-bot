# Range-Scalp Bot

*Updated Wed Dec 23 20:35 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 97744 | 85269 | 12475 (251) | 2 | $-26306.32 | -4.3% |
| **+10¢** | 72342 | 57741 | 14601 (307) | 2 | $-24954.87 | -5.5% |
| **+15¢** | 60561 | 44862 | 15699 (391) | 6 | $-22310.34 | -5.9% |
| **+20¢** | 53853 | 37341 | 16512 (483) | 5 | $-20095.53 | -6.0% |
| **+10¢ (15¢ stop)** | 117886 | 117544 | 342 (203) | 2 | $-42405.41 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-23 20:35 | +10 stop | NEAR | UP | 0.60 | open |  |
| 12-23 20:35 | +5 | NEAR | UP | 0.60 | open |  |
| 12-23 20:35 | +10 stop | ZEC | UP | 0.56 | open |  |
| 12-23 20:34 | +5 | BNB | UP | 0.70 | 0.81 | 0.84 |
| 12-23 20:33 | +10 stop | BNB | UP | 0.67 | 0.81 | 1.13 |
| 12-23 20:33 | +15 | BNB | UP | 0.67 | open |  |
| 12-23 20:33 | +10 | BNB | UP | 0.67 | 0.81 | 1.13 |
| 12-23 20:33 | +5 | BNB | UP | 0.67 | 0.74 | 0.40 |
| 12-23 20:32 | +5 | BTC | UP | 0.63 | 0.72 | 0.58 |
| 12-23 20:32 | +5 | NEAR | UP | 0.62 | 0.69 | 0.38 |
| 12-23 20:31 | +5 | ETH | UP | 0.67 | 0.72 | 0.19 |
| 12-23 20:31 | +5 | SOL | UP | 0.69 | 0.75 | 0.31 |
| 12-23 20:31 | +10 stop | BTC | UP | 0.62 | 0.72 | 0.68 |
| 12-23 20:31 | +20 | BTC | UP | 0.62 | open |  |
| 12-23 20:31 | +15 | BTC | UP | 0.61 | open |  |
| 12-23 20:31 | +10 | BTC | UP | 0.61 | 0.72 | 0.78 |
| 12-23 20:31 | +5 | BTC | UP | 0.61 | 0.69 | 0.48 |
| 12-23 20:31 | +10 stop | HYPE | UP | 0.70 | 0.81 | 0.81 |
| 12-23 20:31 | +20 | HYPE | UP | 0.70 | open |  |
| 12-23 20:31 | +15 | HYPE | UP | 0.70 | open |  |
| 12-23 20:31 | +10 | HYPE | UP | 0.70 | 0.81 | 0.81 |
| 12-23 20:31 | +5 | HYPE | UP | 0.70 | 0.81 | 0.81 |
| 12-23 20:31 | +5 | BNB | UP | 0.67 | 0.72 | 0.19 |
| 12-23 20:31 | +10 stop | DOGE | UP | 0.61 | 0.73 | 0.89 |
| 12-23 20:31 | +10 | DOGE | UP | 0.61 | 0.73 | 0.89 |
| 12-23 20:31 | +5 | DOGE | UP | 0.61 | 0.73 | 0.89 |
| 12-23 20:31 | +5 | ZEC | DOWN | 0.55 | open |  |
| 12-23 20:30 | +10 stop | ETH | UP | 0.59 | 0.72 | 0.98 |
| 12-23 20:30 | +20 | ETH | UP | 0.59 | 0.79 | 1.71 |
| 12-23 20:30 | +15 | ETH | UP | 0.59 | 0.79 | 1.71 |
| 12-23 20:30 | +10 | ETH | UP | 0.59 | 0.72 | 0.98 |
| 12-23 20:30 | +5 | ETH | UP | 0.59 | 0.65 | 0.27 |
| 12-23 20:30 | +10 stop | SOL | UP | 0.60 | 0.73 | 0.99 |
| 12-23 20:30 | +20 | SOL | UP | 0.60 | 0.81 | 1.82 |
| 12-23 20:30 | +15 | SOL | UP | 0.60 | 0.75 | 1.19 |
| 12-23 20:30 | +10 | SOL | UP | 0.60 | 0.73 | 0.99 |
| 12-23 20:30 | +5 | SOL | UP | 0.60 | 0.68 | 0.47 |
| 12-23 20:30 | +10 stop | BNB | UP | 0.57 | 0.67 | 0.66 |
| 12-23 20:30 | +20 | BNB | UP | 0.57 | 0.81 | 2.11 |
| 12-23 20:30 | +15 | BNB | UP | 0.57 | 0.72 | 1.17 |

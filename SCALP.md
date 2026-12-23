# Range-Scalp Bot

*Updated Wed Dec 23 06:13 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 97044 | 84647 | 12397 (251) | 4 | $-26173.22 | -4.3% |
| **+10¢** | 71841 | 57336 | 14505 (307) | 4 | $-24803.90 | -5.5% |
| **+15¢** | 60134 | 44531 | 15603 (391) | 5 | $-22253.19 | -5.9% |
| **+20¢** | 53468 | 37055 | 16413 (482) | 5 | $-20108.25 | -6.0% |
| **+10¢ (15¢ stop)** | 117095 | 116753 | 342 (203) | 1 | $-42217.21 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-23 06:11 | +10 stop | SOL | DOWN | 0.59 | 0.34 | -2.83 |
| 12-23 06:11 | +10 stop | HYPE | DOWN | 0.66 | 0.78 | 0.91 |
| 12-23 06:10 | +10 stop | BNB | DOWN | 0.69 | open |  |
| 12-23 06:10 | +10 stop | NEAR | UP | 0.65 | 0.87 | 1.96 |
| 12-23 06:10 | +15 | NEAR | UP | 0.66 | 0.87 | 1.86 |
| 12-23 06:10 | +10 | NEAR | UP | 0.66 | 0.87 | 1.86 |
| 12-23 06:10 | +5 | NEAR | UP | 0.66 | 0.72 | 0.29 |
| 12-23 06:10 | +10 stop | HYPE | DOWN | 0.56 | 0.68 | 0.86 |
| 12-23 06:09 | +10 stop | ZEC | UP | 0.63 | 0.83 | 1.73 |
| 12-23 06:09 | +10 stop | SOL | UP | 0.61 | 0.35 | -2.93 |
| 12-23 06:08 | +10 stop | BNB | UP | 0.65 | 0.49 | -1.94 |
| 12-23 06:08 | +15 | BNB | UP | 0.65 | open |  |
| 12-23 06:08 | +10 | BNB | UP | 0.65 | open |  |
| 12-23 06:08 | +5 | BNB | UP | 0.65 | open |  |
| 12-23 06:08 | +10 stop | NEAR | UP | 0.69 | 0.82 | 1.04 |
| 12-23 06:08 | +10 | NEAR | UP | 0.69 | 0.82 | 1.04 |
| 12-23 06:08 | +5 | NEAR | UP | 0.69 | 0.76 | 0.42 |
| 12-23 06:08 | +10 stop | ETH | DOWN | 0.59 | 0.73 | 1.09 |
| 12-23 06:07 | +10 stop | BTC | UP | 0.62 | 0.76 | 1.10 |
| 12-23 06:07 | +20 | BTC | UP | 0.62 | 0.87 | 2.25 |
| 12-23 06:07 | +15 | BTC | UP | 0.62 | 0.77 | 1.20 |
| 12-23 06:07 | +10 | BTC | UP | 0.62 | 0.76 | 1.10 |
| 12-23 06:07 | +5 | BTC | UP | 0.62 | 0.76 | 1.10 |
| 12-23 06:07 | +10 stop | DOGE | UP | 0.58 | 0.70 | 0.87 |
| 12-23 06:07 | +15 | DOGE | UP | 0.58 | open |  |
| 12-23 06:07 | +10 | DOGE | UP | 0.59 | 0.70 | 0.78 |
| 12-23 06:07 | +5 | DOGE | UP | 0.59 | 0.70 | 0.78 |
| 12-23 06:06 | +10 stop | SOL | UP | 0.65 | 0.46 | -2.24 |
| 12-23 06:06 | +10 | SOL | UP | 0.65 | open |  |
| 12-23 06:06 | +5 | SOL | UP | 0.65 | open |  |
| 12-23 06:06 | +10 stop | HYPE | UP | 0.57 | 0.41 | -1.95 |
| 12-23 06:05 | +10 stop | ETH | UP | 0.53 | 0.37 | -1.95 |
| 12-23 06:04 | +10 stop | ZEC | UP | 0.68 | 0.53 | -1.84 |
| 12-23 06:04 | +10 stop | SOL | DOWN | 0.48 | 0.29 | -2.23 |
| 12-23 06:03 | +10 stop | ETH | DOWN | 0.61 | 0.44 | -2.05 |
| 12-23 06:03 | +10 stop | DOGE | UP | 0.61 | 0.73 | 0.89 |
| 12-23 06:03 | +20 | DOGE | UP | 0.61 | open |  |
| 12-23 06:03 | +15 | DOGE | UP | 0.61 | 0.78 | 1.40 |
| 12-23 06:03 | +10 | DOGE | UP | 0.61 | 0.73 | 0.89 |
| 12-23 06:03 | +5 | DOGE | UP | 0.61 | 0.68 | 0.38 |

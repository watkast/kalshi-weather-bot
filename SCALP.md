# Range-Scalp Bot

*Updated Thu Dec 03 23:25 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 78175 | 68179 | 9996 (176) | 1 | $-21255.24 | -4.3% |
| **+10¢** | 58153 | 46463 | 11690 (223) | 3 | $-20012.85 | -5.5% |
| **+15¢** | 48709 | 36120 | 12589 (284) | 5 | $-18022.34 | -5.9% |
| **+20¢** | 43344 | 30096 | 13248 (355) | 7 | $-16347.96 | -6.0% |
| **+10¢ (15¢ stop)** | 95171 | 94938 | 233 (138) | 0 | $-35416.38 | -6.0% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-03 23:21 | +5 | NEAR | DOWN | 0.64 | 0.69 | 0.18 |
| 12-03 23:20 | +10 | BNB | DOWN | 0.71 | 0.86 | 1.26 |
| 12-03 23:20 | +5 | NEAR | DOWN | 0.58 | 0.66 | 0.46 |
| 12-03 23:20 | +10 stop | NEAR | DOWN | 0.62 | 0.81 | 1.62 |
| 12-03 23:20 | +5 | NEAR | DOWN | 0.62 | 0.69 | 0.38 |
| 12-03 23:19 | +5 | ETH | DOWN | 0.70 | 0.77 | 0.42 |
| 12-03 23:19 | +5 | BNB | DOWN | 0.62 | 0.77 | 1.20 |
| 12-03 23:19 | +10 | ZEC | DOWN | 0.62 | 0.72 | 0.68 |
| 12-03 23:19 | +10 stop | HYPE | DOWN | 0.64 | 0.75 | 0.79 |
| 12-03 23:19 | +10 | HYPE | DOWN | 0.64 | 0.75 | 0.79 |
| 12-03 23:19 | +5 | HYPE | DOWN | 0.64 | 0.75 | 0.79 |
| 12-03 23:18 | +10 stop | XRP | DOWN | 0.66 | 0.78 | 0.91 |
| 12-03 23:18 | +10 stop | BNB | DOWN | 0.54 | 0.66 | 0.86 |
| 12-03 23:18 | +15 | BNB | DOWN | 0.54 | 0.77 | 2.00 |
| 12-03 23:18 | +10 | BNB | DOWN | 0.53 | 0.63 | 0.66 |
| 12-03 23:18 | +5 | BNB | DOWN | 0.52 | 0.58 | 0.24 |
| 12-03 23:18 | +10 stop | ETH | DOWN | 0.60 | 0.70 | 0.68 |
| 12-03 23:18 | +20 | ETH | DOWN | 0.60 | 0.82 | 1.92 |
| 12-03 23:18 | +15 | ETH | DOWN | 0.60 | 0.77 | 1.40 |
| 12-03 23:18 | +10 | ETH | DOWN | 0.60 | 0.70 | 0.68 |
| 12-03 23:18 | +5 | ETH | DOWN | 0.60 | 0.67 | 0.37 |
| 12-03 23:18 | +10 stop | ZEC | DOWN | 0.60 | 0.72 | 0.88 |
| 12-03 23:18 | +10 | XRP | DOWN | 0.61 | 0.71 | 0.68 |
| 12-03 23:18 | +5 | XRP | DOWN | 0.61 | 0.66 | 0.17 |
| 12-03 23:18 | +10 stop | SOL | DOWN | 0.59 | 0.76 | 1.40 |
| 12-03 23:18 | +15 | SOL | DOWN | 0.59 | 0.76 | 1.40 |
| 12-03 23:18 | +10 | SOL | DOWN | 0.59 | 0.76 | 1.40 |
| 12-03 23:18 | +5 | SOL | DOWN | 0.59 | 0.76 | 1.40 |
| 12-03 23:18 | +10 stop | BTC | DOWN | 0.61 | 0.76 | 1.20 |
| 12-03 23:18 | +5 | BTC | DOWN | 0.61 | 0.67 | 0.27 |
| 12-03 23:18 | +10 stop | ZEC | UP | 0.42 | 0.68 | 2.26 |
| 12-03 23:18 | +5 | DOGE | UP | 0.25 | 0.64 | 3.59 |
| 12-03 23:17 | +5 | ZEC | UP | 0.66 | open |  |
| 12-03 23:17 | +10 stop | BTC | UP | 0.63 | 0.45 | -2.15 |
| 12-03 23:17 | +20 | BTC | UP | 0.63 | open |  |
| 12-03 23:17 | +15 | BTC | UP | 0.63 | open |  |
| 12-03 23:17 | +10 | BTC | UP | 0.63 | open |  |
| 12-03 23:17 | +5 | BTC | UP | 0.63 | 0.71 | 0.48 |
| 12-03 23:16 | +10 stop | SOL | UP | 0.69 | 0.86 | 1.46 |
| 12-03 23:16 | +20 | SOL | UP | 0.69 | open |  |

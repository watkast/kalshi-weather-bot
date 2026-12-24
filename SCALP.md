# Range-Scalp Bot

*Updated Thu Dec 24 19:25 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 98995 | 86372 | 12623 (253) | 4 | $-26570.53 | -4.3% |
| **+10¢** | 73258 | 58470 | 14788 (309) | 5 | $-25297.88 | -5.5% |
| **+15¢** | 61318 | 45424 | 15894 (393) | 7 | $-22588.51 | -5.9% |
| **+20¢** | 54530 | 37806 | 16724 (488) | 7 | $-20386.81 | -6.0% |
| **+10¢ (15¢ stop)** | 119351 | 119008 | 343 (203) | 1 | $-42836.91 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-24 19:25 | +10 stop | BNB | UP | 0.56 | open |  |
| 12-24 19:25 | +10 | BNB | UP | 0.57 | open |  |
| 12-24 19:25 | +10 stop | NEAR | UP | 0.50 | 0.65 | 1.16 |
| 12-24 19:25 | +5 | NEAR | UP | 0.49 | 0.65 | 1.26 |
| 12-24 19:24 | +10 stop | SOL | UP | 0.63 | 0.76 | 1.00 |
| 12-24 19:24 | +20 | SOL | UP | 0.63 | open |  |
| 12-24 19:24 | +10 | SOL | UP | 0.63 | 0.76 | 1.00 |
| 12-24 19:24 | +5 | SOL | UP | 0.63 | 0.76 | 1.00 |
| 12-24 19:24 | +5 | ETH | UP | 0.65 | 0.70 | 0.23 |
| 12-24 19:24 | +10 stop | DOGE | DOWN | 0.66 | 0.44 | -2.54 |
| 12-24 19:23 | +10 stop | BNB | DOWN | 0.62 | 0.34 | -3.13 |
| 12-24 19:23 | +5 | BNB | DOWN | 0.62 | open |  |
| 12-24 19:23 | +10 stop | BTC | UP | 0.65 | 0.76 | 0.81 |
| 12-24 19:23 | +20 | BTC | UP | 0.65 | 0.86 | 1.85 |
| 12-24 19:23 | +15 | BTC | UP | 0.65 | 0.82 | 1.43 |
| 12-24 19:23 | +10 | BTC | UP | 0.65 | 0.76 | 0.81 |
| 12-24 19:23 | +5 | BTC | UP | 0.65 | 0.73 | 0.50 |
| 12-24 19:23 | +10 stop | ETH | UP | 0.59 | 0.70 | 0.78 |
| 12-24 19:23 | +10 | ETH | UP | 0.59 | 0.70 | 0.78 |
| 12-24 19:23 | +5 | ETH | UP | 0.59 | 0.67 | 0.47 |
| 12-24 19:23 | +10 stop | DOGE | DOWN | 0.45 | 0.64 | 1.55 |
| 12-24 19:23 | +10 stop | ETH | DOWN | 0.25 | 0.56 | 2.78 |
| 12-24 19:22 | +5 | NEAR | UP | 0.51 | 0.62 | 0.75 |
| 12-24 19:22 | +10 stop | ZEC | DOWN | 0.58 | 0.76 | 1.49 |
| 12-24 19:22 | +10 stop | BTC | UP | 0.60 | 0.73 | 0.99 |
| 12-24 19:22 | +10 | BTC | UP | 0.60 | 0.73 | 0.99 |
| 12-24 19:22 | +5 | BTC | UP | 0.60 | 0.73 | 0.99 |
| 12-24 19:21 | +10 stop | SOL | UP | 0.69 | 0.81 | 0.94 |
| 12-24 19:21 | +15 | SOL | UP | 0.69 | open |  |
| 12-24 19:21 | +10 | SOL | UP | 0.69 | 0.81 | 0.94 |
| 12-24 19:21 | +5 | SOL | UP | 0.69 | 0.81 | 0.94 |
| 12-24 19:21 | +10 stop | DOGE | UP | 0.56 | 0.37 | -2.24 |
| 12-24 19:21 | +10 stop | NEAR | UP | 0.59 | 0.42 | -2.05 |
| 12-24 19:21 | +5 | BNB | DOWN | 0.67 | 0.73 | 0.30 |
| 12-24 19:21 | +10 stop | ZEC | DOWN | 0.50 | 0.65 | 1.17 |
| 12-24 19:20 | +10 stop | DOGE | DOWN | 0.60 | 0.40 | -2.34 |
| 12-24 19:20 | +10 stop | XRP | DOWN | 0.59 | 0.44 | -1.85 |
| 12-24 19:19 | +5 | BTC | UP | 0.54 | 0.62 | 0.45 |
| 12-24 19:19 | +10 stop | BNB | DOWN | 0.70 | 0.53 | -2.03 |
| 12-24 19:19 | +10 stop | ETH | UP | 0.47 | 0.57 | 0.64 |

# Range-Scalp Bot

*Updated Sun Dec 27 18:24 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 103605 | 90441 | 13164 (270) | 4 | $-27453.69 | -4.2% |
| **+10¢** | 76571 | 61136 | 15435 (329) | 5 | $-26194.15 | -5.4% |
| **+15¢** | 64041 | 47457 | 16584 (413) | 5 | $-23362.08 | -5.8% |
| **+20¢** | 56970 | 39515 | 17455 (513) | 5 | $-21039.65 | -5.9% |
| **+10¢ (15¢ stop)** | 124627 | 124261 | 366 (219) | 2 | $-44214.27 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-27 18:23 | +10 stop | SOL | DOWN | 0.60 | open |  |
| 12-27 18:23 | +5 | DOGE | UP | 0.54 | open |  |
| 12-27 18:22 | +5 | DOGE | UP | 0.53 | 0.60 | 0.35 |
| 12-27 18:22 | +10 stop | ETH | DOWN | 0.70 | 0.82 | 0.94 |
| 12-27 18:22 | +10 | ETH | DOWN | 0.70 | 0.82 | 0.94 |
| 12-27 18:22 | +5 | ETH | DOWN | 0.70 | 0.82 | 0.94 |
| 12-27 18:21 | +10 stop | XRP | DOWN | 0.63 | 0.74 | 0.79 |
| 12-27 18:21 | +10 stop | BTC | UP | 0.67 | 0.43 | -2.74 |
| 12-27 18:21 | +10 stop | DOGE | UP | 0.60 | 0.44 | -1.95 |
| 12-27 18:21 | +15 | DOGE | UP | 0.59 | open |  |
| 12-27 18:21 | +10 | DOGE | UP | 0.60 | open |  |
| 12-27 18:21 | +5 | DOGE | UP | 0.60 | 0.65 | 0.17 |
| 12-27 18:21 | +5 | SOL | UP | 0.55 | open |  |
| 12-27 18:21 | +10 stop | BNB | UP | 0.48 | open |  |
| 12-27 18:20 | +10 stop | ZEC | DOWN | 0.67 | 0.82 | 1.23 |
| 12-27 18:20 | +5 | NEAR | DOWN | 0.68 | 0.79 | 0.82 |
| 12-27 18:20 | +10 stop | XRP | UP | 0.69 | 0.47 | -2.53 |
| 12-27 18:19 | +10 stop | NEAR | DOWN | 0.65 | 0.79 | 1.12 |
| 12-27 18:19 | +10 stop | ETH | DOWN | 0.59 | 0.73 | 1.09 |
| 12-27 18:19 | +5 | DOGE | UP | 0.62 | 0.68 | 0.27 |
| 12-27 18:18 | +10 stop | ZEC | DOWN | 0.67 | 0.50 | -2.04 |
| 12-27 18:18 | +20 | ZEC | DOWN | 0.67 | 0.89 | 1.97 |
| 12-27 18:18 | +15 | ZEC | DOWN | 0.67 | 0.82 | 1.23 |
| 12-27 18:18 | +10 | ZEC | DOWN | 0.67 | 0.82 | 1.23 |
| 12-27 18:18 | +5 | ZEC | DOWN | 0.67 | 0.82 | 1.23 |
| 12-27 18:17 | +10 stop | BNB | UP | 0.54 | 0.68 | 1.06 |
| 12-27 18:17 | +10 stop | DOGE | UP | 0.65 | 0.77 | 0.91 |
| 12-27 18:17 | +20 | DOGE | UP | 0.65 | open |  |
| 12-27 18:17 | +15 | DOGE | UP | 0.66 | 0.81 | 1.23 |
| 12-27 18:17 | +10 | DOGE | UP | 0.66 | 0.77 | 0.81 |
| 12-27 18:17 | +5 | DOGE | UP | 0.66 | 0.72 | 0.29 |
| 12-27 18:17 | +10 stop | XRP | UP | 0.68 | 0.53 | -1.84 |
| 12-27 18:17 | +20 | XRP | UP | 0.68 | open |  |
| 12-27 18:17 | +15 | XRP | UP | 0.68 | open |  |
| 12-27 18:17 | +10 | XRP | UP | 0.67 | open |  |
| 12-27 18:17 | +5 | XRP | UP | 0.67 | open |  |
| 12-27 18:17 | +10 stop | BTC | UP | 0.62 | 0.74 | 0.89 |
| 12-27 18:17 | +10 stop | SOL | UP | 0.67 | 0.50 | -2.04 |
| 12-27 18:17 | +20 | SOL | UP | 0.67 | open |  |
| 12-27 18:17 | +15 | SOL | UP | 0.67 | open |  |

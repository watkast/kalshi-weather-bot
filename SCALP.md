# Range-Scalp Bot

*Updated Thu Dec 24 13:43 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 98782 | 86188 | 12594 (253) | 5 | $-26499.27 | -4.3% |
| **+10¢** | 73098 | 58346 | 14752 (309) | 4 | $-25202.62 | -5.5% |
| **+15¢** | 61191 | 45334 | 15857 (393) | 4 | $-22505.95 | -5.9% |
| **+20¢** | 54411 | 37727 | 16684 (487) | 4 | $-20318.14 | -6.0% |
| **+10¢ (15¢ stop)** | 119114 | 118771 | 343 (203) | 1 | $-42818.46 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-24 13:43 | +10 stop | ZEC | DOWN | 0.60 | open |  |
| 12-24 13:43 | +20 | ZEC | DOWN | 0.61 | open |  |
| 12-24 13:43 | +15 | ZEC | DOWN | 0.61 | open |  |
| 12-24 13:43 | +10 | ZEC | DOWN | 0.61 | open |  |
| 12-24 13:43 | +5 | ZEC | DOWN | 0.58 | open |  |
| 12-24 13:42 | +10 stop | BTC | DOWN | 0.59 | 0.26 | -3.61 |
| 12-24 13:40 | +10 stop | BTC | UP | 0.56 | 0.35 | -2.44 |
| 12-24 13:40 | +20 | BTC | UP | 0.56 | 0.85 | 2.63 |
| 12-24 13:40 | +15 | BTC | UP | 0.56 | 0.73 | 1.38 |
| 12-24 13:40 | +10 | BTC | UP | 0.56 | 0.73 | 1.38 |
| 12-24 13:40 | +5 | BTC | UP | 0.56 | 0.73 | 1.38 |
| 12-24 13:40 | +10 stop | ETH | UP | 0.69 | 0.81 | 0.94 |
| 12-24 13:40 | +10 stop | DOGE | UP | 0.59 | 0.39 | -2.34 |
| 12-24 13:40 | +5 | DOGE | UP | 0.59 | open |  |
| 12-24 13:38 | +10 stop | BNB | DOWN | 0.54 | 0.67 | 0.96 |
| 12-24 13:38 | +20 | BNB | DOWN | 0.55 | 0.76 | 1.79 |
| 12-24 13:38 | +15 | BNB | DOWN | 0.55 | 0.76 | 1.79 |
| 12-24 13:38 | +10 | BNB | DOWN | 0.55 | 0.67 | 0.86 |
| 12-24 13:38 | +5 | BNB | DOWN | 0.55 | 0.62 | 0.35 |
| 12-24 13:37 | +20 | DOGE | DOWN | 0.57 | 0.83 | 2.32 |
| 12-24 13:37 | +15 | DOGE | DOWN | 0.57 | 0.76 | 1.59 |
| 12-24 13:37 | +10 | DOGE | DOWN | 0.58 | 0.69 | 0.77 |
| 12-24 13:37 | +10 | ETH | DOWN | 0.63 | open |  |
| 12-24 13:37 | +5 | ETH | DOWN | 0.61 | open |  |
| 12-24 13:37 | +10 stop | ZEC | DOWN | 0.63 | 0.48 | -1.85 |
| 12-24 13:37 | +10 stop | DOGE | DOWN | 0.65 | 0.50 | -1.84 |
| 12-24 13:37 | +10 stop | SOL | UP | 0.64 | 0.75 | 0.81 |
| 12-24 13:37 | +20 | SOL | UP | 0.65 | 0.87 | 2.00 |
| 12-24 13:37 | +15 | SOL | UP | 0.65 | 0.87 | 2.00 |
| 12-24 13:37 | +10 | SOL | UP | 0.64 | 0.75 | 0.76 |
| 12-24 13:37 | +5 | SOL | UP | 0.63 | 0.68 | 0.17 |
| 12-24 13:37 | +10 stop | XRP | UP | 0.54 | 0.67 | 0.96 |
| 12-24 13:36 | +10 stop | ETH | DOWN | 0.65 | 0.34 | -3.42 |
| 12-24 13:35 | +10 stop | BTC | DOWN | 0.71 | 0.81 | 0.74 |
| 12-24 13:34 | +10 stop | DOGE | UP | 0.67 | 0.49 | -2.14 |
| 12-24 13:34 | +5 | DOGE | UP | 0.67 | 0.74 | 0.40 |
| 12-24 13:34 | +10 stop | ZEC | UP | 0.58 | 0.42 | -1.96 |
| 12-24 13:34 | +10 stop | ETH | UP | 0.61 | 0.43 | -2.15 |
| 12-24 13:34 | +10 stop | BNB | UP | 0.56 | 0.38 | -2.15 |
| 12-24 13:34 | +10 stop | BTC | UP | 0.56 | 0.41 | -1.85 |

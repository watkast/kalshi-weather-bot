# Range-Scalp Bot

*Updated Sat Dec 19 07:28 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 91255 | 79616 | 11639 (235) | 4 | $-24424.89 | -4.3% |
| **+10¢** | 67659 | 54043 | 13616 (292) | 4 | $-22970.56 | -5.4% |
| **+15¢** | 56639 | 41982 | 14657 (373) | 5 | $-20628.94 | -5.8% |
| **+20¢** | 50387 | 34982 | 15405 (457) | 5 | $-18480.21 | -5.8% |
| **+10¢ (15¢ stop)** | 110329 | 110019 | 310 (188) | 0 | $-39996.80 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-19 07:27 | +5 | BTC | UP | 0.70 | 0.79 | 0.63 |
| 12-19 07:26 | +5 | BTC | UP | 0.54 | 0.61 | 0.35 |
| 12-19 07:26 | +10 stop | BTC | UP | 0.52 | 0.64 | 0.85 |
| 12-19 07:26 | +15 | BTC | UP | 0.52 | 0.79 | 2.40 |
| 12-19 07:26 | +10 | BTC | UP | 0.52 | 0.64 | 0.85 |
| 12-19 07:26 | +5 | BTC | UP | 0.52 | 0.61 | 0.55 |
| 12-19 07:24 | +5 | BNB | UP | 0.61 | open |  |
| 12-19 07:23 | +10 stop | BNB | UP | 0.61 | 0.39 | -2.54 |
| 12-19 07:23 | +10 | BNB | UP | 0.61 | open |  |
| 12-19 07:23 | +5 | BNB | UP | 0.61 | 0.67 | 0.27 |
| 12-19 07:22 | +10 stop | ETH | UP | 0.59 | 0.40 | -2.24 |
| 12-19 07:22 | +10 stop | NEAR | DOWN | 0.70 | 0.83 | 1.07 |
| 12-19 07:22 | +5 | NEAR | DOWN | 0.70 | 0.76 | 0.34 |
| 12-19 07:21 | +10 stop | ETH | UP | 0.71 | 0.56 | -1.83 |
| 12-19 07:21 | +10 stop | XRP | DOWN | 0.64 | 0.82 | 1.52 |
| 12-19 07:21 | +20 | XRP | DOWN | 0.64 | 0.89 | 2.26 |
| 12-19 07:21 | +15 | XRP | DOWN | 0.64 | 0.82 | 1.52 |
| 12-19 07:21 | +10 | XRP | DOWN | 0.64 | 0.82 | 1.52 |
| 12-19 07:21 | +10 stop | SOL | DOWN | 0.64 | 0.77 | 1.00 |
| 12-19 07:21 | +20 | SOL | DOWN | 0.64 | 0.85 | 1.84 |
| 12-19 07:21 | +15 | SOL | DOWN | 0.64 | 0.82 | 1.52 |
| 12-19 07:21 | +10 | SOL | DOWN | 0.64 | 0.77 | 1.00 |
| 12-19 07:21 | +5 | SOL | DOWN | 0.64 | 0.71 | 0.38 |
| 12-19 07:20 | +5 | NEAR | DOWN | 0.67 | 0.73 | 0.30 |
| 12-19 07:19 | +10 stop | NEAR | UP | 0.46 | 0.28 | -2.13 |
| 12-19 07:19 | +5 | NEAR | UP | 0.46 | 0.55 | 0.54 |
| 12-19 07:19 | +10 stop | ZEC | DOWN | 0.62 | 0.74 | 0.89 |
| 12-19 07:19 | +10 stop | ETH | UP | 0.65 | 0.47 | -2.14 |
| 12-19 07:19 | +20 | ETH | UP | 0.65 | open |  |
| 12-19 07:19 | +15 | ETH | UP | 0.65 | open |  |
| 12-19 07:19 | +10 | ETH | UP | 0.65 | open |  |
| 12-19 07:19 | +5 | ETH | UP | 0.66 | open |  |
| 12-19 07:19 | +10 stop | BTC | UP | 0.69 | 0.86 | 1.46 |
| 12-19 07:19 | +20 | BTC | UP | 0.69 | 0.97 | 2.58 |
| 12-19 07:19 | +15 | BTC | UP | 0.69 | 0.86 | 1.46 |
| 12-19 07:19 | +10 | BTC | UP | 0.69 | 0.86 | 1.46 |
| 12-19 07:19 | +5 | BTC | UP | 0.69 | 0.86 | 1.46 |
| 12-19 07:18 | +5 | ZEC | UP | 0.67 | open |  |
| 12-19 07:18 | +10 stop | XRP | UP | 0.70 | 0.52 | -2.13 |
| 12-19 07:18 | +5 | XRP | UP | 0.70 | open |  |

# Range-Scalp Bot

*Updated Thu Dec 24 03:43 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 98266 | 85734 | 12532 (252) | 1 | $-26390.35 | -4.3% |
| **+10¢** | 72716 | 58041 | 14675 (308) | 2 | $-25067.00 | -5.5% |
| **+15¢** | 60883 | 45101 | 15782 (392) | 2 | $-22423.21 | -5.9% |
| **+20¢** | 54138 | 37539 | 16599 (486) | 2 | $-20196.06 | -6.0% |
| **+10¢ (15¢ stop)** | 118505 | 118162 | 343 (203) | 0 | $-42636.21 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-24 03:40 | +10 stop | NEAR | DOWN | 0.64 | 0.85 | 1.84 |
| 12-24 03:39 | +10 stop | NEAR | DOWN | 0.63 | 0.48 | -1.85 |
| 12-24 03:38 | +10 stop | NEAR | UP | 0.65 | 0.35 | -3.32 |
| 12-24 03:38 | +5 | NEAR | UP | 0.66 | open |  |
| 12-24 03:36 | +10 stop | XRP | DOWN | 0.56 | 0.81 | 2.21 |
| 12-24 03:36 | +15 | XRP | DOWN | 0.55 | 0.81 | 2.31 |
| 12-24 03:36 | +10 | XRP | DOWN | 0.59 | 0.81 | 1.92 |
| 12-24 03:36 | +5 | XRP | DOWN | 0.59 | 0.64 | 0.16 |
| 12-24 03:36 | +10 stop | DOGE | DOWN | 0.62 | 0.75 | 0.99 |
| 12-24 03:36 | +5 | DOGE | DOWN | 0.62 | 0.75 | 0.99 |
| 12-24 03:36 | +10 stop | NEAR | UP | 0.59 | 0.70 | 0.78 |
| 12-24 03:36 | +5 | NEAR | UP | 0.59 | 0.68 | 0.57 |
| 12-24 03:34 | +10 stop | ZEC | DOWN | 0.71 | 0.83 | 0.95 |
| 12-24 03:34 | +20 | ZEC | DOWN | 0.71 | 0.97 | 2.47 |
| 12-24 03:34 | +10 | ZEC | DOWN | 0.71 | 0.83 | 0.95 |
| 12-24 03:34 | +5 | ZEC | DOWN | 0.71 | 0.77 | 0.32 |
| 12-24 03:33 | +10 stop | NEAR | UP | 0.54 | 0.65 | 0.76 |
| 12-24 03:33 | +15 | ZEC | DOWN | 0.64 | 0.79 | 1.21 |
| 12-24 03:32 | +5 | BTC | DOWN | 0.70 | 0.77 | 0.42 |
| 12-24 03:32 | +5 | DOGE | DOWN | 0.59 | 0.70 | 0.78 |
| 12-24 03:32 | +5 | BNB | DOWN | 0.69 | 0.78 | 0.62 |
| 12-24 03:32 | +10 stop | ZEC | DOWN | 0.62 | 0.76 | 1.10 |
| 12-24 03:32 | +10 | ZEC | DOWN | 0.62 | 0.76 | 1.10 |
| 12-24 03:32 | +5 | ZEC | DOWN | 0.62 | 0.76 | 1.10 |
| 12-24 03:31 | +5 | SOL | DOWN | 0.67 | 0.72 | 0.19 |
| 12-24 03:31 | +10 stop | BNB | DOWN | 0.61 | 0.71 | 0.68 |
| 12-24 03:31 | +20 | BNB | DOWN | 0.61 | 0.87 | 2.35 |
| 12-24 03:31 | +15 | BNB | DOWN | 0.61 | 0.78 | 1.40 |
| 12-24 03:31 | +10 | BNB | DOWN | 0.61 | 0.71 | 0.68 |
| 12-24 03:31 | +5 | BNB | DOWN | 0.61 | 0.68 | 0.37 |
| 12-24 03:31 | +10 stop | XRP | DOWN | 0.67 | 0.80 | 1.02 |
| 12-24 03:31 | +20 | XRP | DOWN | 0.67 | 0.87 | 1.76 |
| 12-24 03:31 | +15 | XRP | DOWN | 0.67 | 0.82 | 1.23 |
| 12-24 03:31 | +10 | XRP | DOWN | 0.67 | 0.80 | 1.02 |
| 12-24 03:31 | +5 | XRP | DOWN | 0.67 | 0.80 | 1.02 |
| 12-24 03:31 | +10 stop | ETH | DOWN | 0.66 | 0.78 | 0.91 |
| 12-24 03:31 | +20 | ETH | DOWN | 0.66 | 0.90 | 2.19 |
| 12-24 03:31 | +15 | ETH | DOWN | 0.65 | 0.84 | 1.66 |
| 12-24 03:31 | +10 | ETH | DOWN | 0.65 | 0.78 | 1.03 |
| 12-24 03:31 | +5 | ETH | DOWN | 0.65 | 0.72 | 0.41 |

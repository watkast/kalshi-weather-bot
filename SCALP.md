# Range-Scalp Bot

*Updated Sun Dec 27 07:42 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 102828 | 89747 | 13081 (269) | 2 | $-27330.57 | -4.2% |
| **+10¢** | 76015 | 60676 | 15339 (328) | 3 | $-26115.67 | -5.5% |
| **+15¢** | 63581 | 47103 | 16478 (411) | 4 | $-23305.82 | -5.8% |
| **+20¢** | 56562 | 39218 | 17344 (511) | 4 | $-20992.99 | -5.9% |
| **+10¢ (15¢ stop)** | 123745 | 123379 | 366 (219) | 0 | $-44006.69 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-27 07:39 | +10 stop | BTC | UP | 0.68 | 0.78 | 0.71 |
| 12-27 07:38 | +10 stop | NEAR | UP | 0.62 | 0.72 | 0.68 |
| 12-27 07:38 | +15 | NEAR | UP | 0.62 | 0.80 | 1.51 |
| 12-27 07:38 | +10 | NEAR | UP | 0.62 | 0.72 | 0.68 |
| 12-27 07:38 | +5 | NEAR | UP | 0.62 | 0.72 | 0.68 |
| 12-27 07:36 | +10 stop | BTC | UP | 0.67 | 0.48 | -2.24 |
| 12-27 07:34 | +10 stop | HYPE | DOWN | 0.58 | 0.26 | -3.52 |
| 12-27 07:34 | +10 stop | ETH | DOWN | 0.71 | 0.43 | -3.13 |
| 12-27 07:34 | +20 | ETH | DOWN | 0.71 | open |  |
| 12-27 07:34 | +15 | ETH | DOWN | 0.71 | open |  |
| 12-27 07:34 | +10 | ETH | DOWN | 0.71 | open |  |
| 12-27 07:34 | +5 | ETH | DOWN | 0.71 | open |  |
| 12-27 07:34 | +10 stop | BTC | DOWN | 0.67 | 0.48 | -2.24 |
| 12-27 07:34 | +15 | BTC | DOWN | 0.67 | open |  |
| 12-27 07:34 | +10 | BTC | DOWN | 0.67 | open |  |
| 12-27 07:34 | +5 | BTC | DOWN | 0.67 | open |  |
| 12-27 07:33 | +10 stop | NEAR | DOWN | 0.58 | 0.38 | -2.35 |
| 12-27 07:33 | +10 stop | ZEC | DOWN | 0.56 | 0.28 | -3.13 |
| 12-27 07:33 | +5 | XRP | DOWN | 0.54 | 0.59 | 0.15 |
| 12-27 07:32 | +5 | BTC | DOWN | 0.61 | 0.69 | 0.48 |
| 12-27 07:32 | +10 stop | ETH | DOWN | 0.67 | 0.80 | 1.02 |
| 12-27 07:32 | +5 | ETH | DOWN | 0.68 | 0.76 | 0.51 |
| 12-27 07:32 | +10 stop | SOL | UP | 0.70 | 0.48 | -2.53 |
| 12-27 07:32 | +20 | SOL | UP | 0.70 | 0.90 | 1.80 |
| 12-27 07:32 | +15 | SOL | UP | 0.70 | 0.88 | 1.57 |
| 12-27 07:32 | +10 | SOL | UP | 0.70 | 0.88 | 1.57 |
| 12-27 07:32 | +5 | SOL | UP | 0.70 | 0.79 | 0.63 |
| 12-27 07:31 | +10 stop | HYPE | UP | 0.61 | 0.45 | -1.95 |
| 12-27 07:31 | +20 | HYPE | UP | 0.61 | 0.85 | 2.14 |
| 12-27 07:31 | +15 | HYPE | UP | 0.61 | 0.76 | 1.20 |
| 12-27 07:31 | +10 | HYPE | UP | 0.61 | 0.73 | 0.89 |
| 12-27 07:31 | +5 | HYPE | UP | 0.60 | 0.73 | 0.99 |
| 12-27 07:31 | +10 stop | NEAR | UP | 0.63 | 0.40 | -2.64 |
| 12-27 07:31 | +20 | NEAR | UP | 0.63 | 0.92 | 2.68 |
| 12-27 07:31 | +15 | NEAR | UP | 0.63 | 0.79 | 1.31 |
| 12-27 07:31 | +10 | NEAR | UP | 0.63 | 0.75 | 0.89 |
| 12-27 07:31 | +5 | NEAR | UP | 0.63 | 0.70 | 0.38 |
| 12-27 07:31 | +10 stop | ZEC | UP | 0.60 | 0.36 | -2.72 |
| 12-27 07:31 | +20 | ZEC | UP | 0.60 | 0.97 | 3.54 |
| 12-27 07:31 | +15 | ZEC | UP | 0.60 | 0.78 | 1.52 |

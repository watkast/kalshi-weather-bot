# Range-Scalp Bot

*Updated Sun Dec 27 20:58 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 103781 | 90598 | 13183 (270) | 0 | $-27490.41 | -4.2% |
| **+10¢** | 76697 | 61235 | 15462 (329) | 0 | $-26257.67 | -5.4% |
| **+15¢** | 64140 | 47529 | 16611 (413) | 0 | $-23404.38 | -5.8% |
| **+20¢** | 57064 | 39584 | 17480 (513) | 0 | $-21048.67 | -5.9% |
| **+10¢ (15¢ stop)** | 124815 | 124448 | 367 (219) | 0 | $-44272.40 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-27 20:54 | +10 stop | NEAR | DOWN | 0.47 | 0.61 | 1.05 |
| 12-27 20:54 | +20 | NEAR | DOWN | 0.47 | 0.77 | 2.69 |
| 12-27 20:54 | +15 | NEAR | DOWN | 0.49 | 0.77 | 2.49 |
| 12-27 20:54 | +10 | NEAR | DOWN | 0.49 | 0.61 | 0.85 |
| 12-27 20:54 | +5 | NEAR | DOWN | 0.49 | 0.55 | 0.24 |
| 12-27 20:49 | +10 stop | HYPE | DOWN | 0.58 | 0.74 | 1.28 |
| 12-27 20:49 | +20 | HYPE | DOWN | 0.58 | 0.82 | 2.11 |
| 12-27 20:49 | +15 | HYPE | DOWN | 0.58 | 0.74 | 1.28 |
| 12-27 20:49 | +10 | HYPE | DOWN | 0.58 | 0.74 | 1.28 |
| 12-27 20:49 | +5 | HYPE | DOWN | 0.59 | 0.74 | 1.19 |
| 12-27 20:49 | +10 stop | SOL | DOWN | 0.64 | 0.75 | 0.79 |
| 12-27 20:49 | +20 | SOL | DOWN | 0.64 | 0.85 | 1.84 |
| 12-27 20:49 | +15 | SOL | DOWN | 0.64 | 0.83 | 1.63 |
| 12-27 20:49 | +10 | SOL | DOWN | 0.64 | 0.75 | 0.79 |
| 12-27 20:49 | +5 | SOL | DOWN | 0.64 | 0.69 | 0.18 |
| 12-27 20:49 | +10 stop | NEAR | DOWN | 0.65 | 0.75 | 0.70 |
| 12-27 20:49 | +10 | NEAR | DOWN | 0.65 | 0.75 | 0.70 |
| 12-27 20:49 | +5 | NEAR | DOWN | 0.63 | 0.68 | 0.17 |
| 12-27 20:48 | +10 stop | BTC | DOWN | 0.64 | 0.80 | 1.31 |
| 12-27 20:48 | +20 | BTC | DOWN | 0.64 | 0.84 | 1.73 |
| 12-27 20:48 | +15 | BTC | DOWN | 0.64 | 0.80 | 1.31 |
| 12-27 20:48 | +10 | BTC | DOWN | 0.65 | 0.80 | 1.22 |
| 12-27 20:48 | +5 | BTC | DOWN | 0.65 | 0.80 | 1.22 |
| 12-27 20:48 | +10 stop | NEAR | DOWN | 0.59 | 0.69 | 0.68 |
| 12-27 20:48 | +20 | NEAR | DOWN | 0.59 | 0.81 | 1.92 |
| 12-27 20:48 | +15 | NEAR | DOWN | 0.59 | 0.75 | 1.29 |
| 12-27 20:48 | +10 | NEAR | DOWN | 0.59 | 0.69 | 0.68 |
| 12-27 20:48 | +5 | NEAR | DOWN | 0.59 | 0.69 | 0.68 |
| 12-27 20:48 | +10 stop | ZEC | DOWN | 0.56 | 0.75 | 1.58 |
| 12-27 20:48 | +20 | ZEC | DOWN | 0.56 | 0.80 | 2.10 |
| 12-27 20:48 | +15 | ZEC | DOWN | 0.56 | 0.75 | 1.58 |
| 12-27 20:48 | +10 | ZEC | DOWN | 0.56 | 0.75 | 1.58 |
| 12-27 20:48 | +5 | ZEC | DOWN | 0.56 | 0.75 | 1.58 |
| 12-27 20:36 | +10 stop | XRP | DOWN | 0.60 | 0.73 | 0.99 |
| 12-27 20:36 | +20 | XRP | DOWN | 0.60 | 0.81 | 1.82 |
| 12-27 20:36 | +15 | XRP | DOWN | 0.60 | 0.81 | 1.82 |
| 12-27 20:36 | +10 | XRP | DOWN | 0.60 | 0.73 | 0.99 |
| 12-27 20:36 | +5 | XRP | DOWN | 0.60 | 0.66 | 0.27 |
| 12-27 20:36 | +10 stop | ZEC | UP | 0.48 | 0.31 | -2.03 |
| 12-27 20:35 | +5 | DOGE | UP | 0.65 | no | -6.66 |

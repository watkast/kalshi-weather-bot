# Range-Scalp Bot

*Updated Mon Dec 28 00:43 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 103979 | 90745 | 13234 (270) | 0 | $-27739.22 | -4.2% |
| **+10¢** | 76857 | 61340 | 15517 (329) | 0 | $-26500.25 | -5.5% |
| **+15¢** | 64284 | 47615 | 16669 (413) | 0 | $-23639.28 | -5.9% |
| **+20¢** | 57200 | 39661 | 17539 (513) | 0 | $-21271.31 | -5.9% |
| **+10¢ (15¢ stop)** | 125090 | 124723 | 367 (219) | 0 | $-44395.13 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-28 00:38 | +5 | BTC | DOWN | 0.50 | 0.59 | 0.55 |
| 12-28 00:38 | +10 stop | SOL | DOWN | 0.55 | 0.72 | 1.37 |
| 12-28 00:38 | +10 stop | XRP | DOWN | 0.62 | 0.76 | 1.10 |
| 12-28 00:38 | +10 stop | BTC | DOWN | 0.57 | 0.72 | 1.17 |
| 12-28 00:38 | +5 | BTC | DOWN | 0.57 | 0.62 | 0.15 |
| 12-28 00:37 | +10 stop | BNB | DOWN | 0.61 | 0.72 | 0.78 |
| 12-28 00:37 | +20 | BNB | DOWN | 0.62 | 0.92 | 2.73 |
| 12-28 00:37 | +15 | BNB | DOWN | 0.61 | 0.79 | 1.51 |
| 12-28 00:37 | +10 | BNB | DOWN | 0.61 | 0.72 | 0.78 |
| 12-28 00:37 | +5 | BNB | DOWN | 0.60 | 0.67 | 0.37 |
| 12-28 00:37 | +10 stop | HYPE | DOWN | 0.62 | 0.75 | 0.99 |
| 12-28 00:37 | +15 | HYPE | DOWN | 0.62 | 0.81 | 1.62 |
| 12-28 00:37 | +10 | HYPE | DOWN | 0.62 | 0.75 | 0.99 |
| 12-28 00:37 | +5 | HYPE | DOWN | 0.63 | 0.69 | 0.28 |
| 12-28 00:37 | +10 stop | ZEC | DOWN | 0.56 | 0.70 | 1.07 |
| 12-28 00:37 | +20 | ZEC | DOWN | 0.56 | 0.82 | 2.31 |
| 12-28 00:37 | +15 | ZEC | DOWN | 0.56 | 0.72 | 1.27 |
| 12-28 00:37 | +10 | ZEC | DOWN | 0.56 | 0.70 | 1.07 |
| 12-28 00:37 | +5 | ZEC | DOWN | 0.57 | 0.70 | 0.97 |
| 12-28 00:37 | +10 stop | DOGE | DOWN | 0.58 | 0.71 | 0.97 |
| 12-28 00:37 | +20 | DOGE | DOWN | 0.57 | 0.86 | 2.63 |
| 12-28 00:37 | +15 | DOGE | DOWN | 0.60 | 0.86 | 2.34 |
| 12-28 00:37 | +10 | DOGE | DOWN | 0.61 | 0.71 | 0.68 |
| 12-28 00:37 | +5 | DOGE | DOWN | 0.61 | 0.71 | 0.68 |
| 12-28 00:36 | +10 stop | SOL | DOWN | 0.68 | 0.51 | -2.04 |
| 12-28 00:36 | +15 | SOL | DOWN | 0.69 | 0.87 | 1.57 |
| 12-28 00:36 | +10 | SOL | DOWN | 0.68 | 0.87 | 1.66 |
| 12-28 00:36 | +5 | SOL | DOWN | 0.68 | 0.87 | 1.64 |
| 12-28 00:36 | +10 stop | XRP | DOWN | 0.68 | 0.51 | -2.04 |
| 12-28 00:36 | +15 | XRP | DOWN | 0.68 | 0.89 | 1.87 |
| 12-28 00:36 | +10 | XRP | DOWN | 0.68 | 0.89 | 1.87 |
| 12-28 00:36 | +5 | XRP | DOWN | 0.68 | 0.76 | 0.51 |
| 12-28 00:35 | +5 | BTC | DOWN | 0.71 | 0.78 | 0.42 |
| 12-28 00:34 | +5 | BTC | DOWN | 0.70 | 0.77 | 0.42 |
| 12-28 00:33 | +10 stop | XRP | DOWN | 0.67 | 0.79 | 0.92 |
| 12-28 00:33 | +10 | XRP | DOWN | 0.67 | 0.79 | 0.92 |
| 12-28 00:33 | +5 | XRP | DOWN | 0.66 | 0.74 | 0.50 |
| 12-28 00:32 | +10 | DOGE | DOWN | 0.69 | 0.81 | 0.94 |
| 12-28 00:32 | +5 | DOGE | DOWN | 0.68 | 0.81 | 1.03 |
| 12-28 00:31 | +10 stop | BTC | DOWN | 0.70 | 0.52 | -2.13 |

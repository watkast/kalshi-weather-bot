# Range-Scalp Bot

*Updated Fri Jan 01 05:30 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 109246 | 95291 | 13955 (291) | 0 | $-29421.78 | -4.3% |
| **+10¢** | 80757 | 64403 | 16354 (362) | 0 | $-28052.02 | -5.5% |
| **+15¢** | 67509 | 49922 | 17587 (457) | 0 | $-25263.55 | -6.0% |
| **+20¢** | 60070 | 41585 | 18485 (560) | 0 | $-22654.60 | -6.0% |
| **+10¢ (15¢ stop)** | 131334 | 130938 | 396 (239) | 0 | $-46425.28 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 01-01 05:27 | +10 stop | ZEC | UP | 0.64 | 0.27 | -4.01 |
| 01-01 05:26 | +10 | ZEC | DOWN | 0.40 | 0.72 | 2.88 |
| 01-01 05:26 | +5 | ZEC | DOWN | 0.39 | 0.72 | 2.98 |
| 01-01 05:26 | +10 stop | ZEC | DOWN | 0.68 | 0.38 | -3.33 |
| 01-01 05:26 | +5 | ZEC | DOWN | 0.58 | 0.68 | 0.66 |
| 01-01 05:25 | +10 | ZEC | DOWN | 0.55 | 0.68 | 0.96 |
| 01-01 05:25 | +5 | ZEC | DOWN | 0.55 | 0.60 | 0.15 |
| 01-01 05:23 | +10 stop | ZEC | DOWN | 0.70 | 0.54 | -1.92 |
| 01-01 05:23 | +5 | XRP | DOWN | 0.65 | 0.72 | 0.39 |
| 01-01 05:22 | +10 stop | ZEC | DOWN | 0.58 | 0.71 | 0.97 |
| 01-01 05:21 | +10 stop | BNB | DOWN | 0.68 | 0.79 | 0.82 |
| 01-01 05:21 | +5 | BNB | DOWN | 0.63 | 0.79 | 1.31 |
| 01-01 05:20 | +10 stop | NEAR | UP | 0.58 | 0.75 | 1.38 |
| 01-01 05:20 | +10 stop | DOGE | DOWN | 0.68 | 0.79 | 0.83 |
| 01-01 05:20 | +10 | DOGE | DOWN | 0.67 | 0.79 | 0.92 |
| 01-01 05:20 | +5 | DOGE | DOWN | 0.67 | 0.79 | 0.92 |
| 01-01 05:20 | +10 stop | ZEC | DOWN | 0.67 | 0.52 | -1.84 |
| 01-01 05:20 | +20 | ZEC | DOWN | 0.67 | 0.99 | 3.02 |
| 01-01 05:20 | +15 | ZEC | DOWN | 0.67 | 0.99 | 3.02 |
| 01-01 05:20 | +10 | ZEC | DOWN | 0.67 | 0.78 | 0.81 |
| 01-01 05:20 | +5 | ZEC | DOWN | 0.67 | 0.78 | 0.81 |
| 01-01 05:20 | +10 stop | ETH | DOWN | 0.70 | 0.81 | 0.84 |
| 01-01 05:20 | +10 | ETH | DOWN | 0.70 | 0.81 | 0.84 |
| 01-01 05:20 | +5 | ETH | DOWN | 0.70 | 0.81 | 0.84 |
| 01-01 05:20 | +10 stop | XRP | DOWN | 0.60 | 0.72 | 0.88 |
| 01-01 05:20 | +20 | XRP | DOWN | 0.60 | 0.99 | 3.69 |
| 01-01 05:20 | +15 | XRP | DOWN | 0.60 | 0.75 | 1.19 |
| 01-01 05:20 | +10 | XRP | DOWN | 0.60 | 0.72 | 0.88 |
| 01-01 05:20 | +5 | XRP | DOWN | 0.60 | 0.68 | 0.47 |
| 01-01 05:19 | +5 | BNB | DOWN | 0.50 | 0.59 | 0.55 |
| 01-01 05:16 | +15 | DOGE | DOWN | 0.68 | 0.83 | 1.24 |
| 01-01 05:16 | +10 | DOGE | DOWN | 0.68 | 0.78 | 0.71 |
| 01-01 05:16 | +5 | DOGE | DOWN | 0.68 | 0.77 | 0.61 |
| 01-01 05:16 | +10 stop | BNB | DOWN | 0.70 | 0.48 | -2.53 |
| 01-01 05:16 | +20 | BNB | DOWN | 0.70 | 0.91 | 1.86 |
| 01-01 05:16 | +15 | BNB | DOWN | 0.69 | 0.85 | 1.36 |
| 01-01 05:16 | +10 | BNB | DOWN | 0.69 | 0.79 | 0.73 |
| 01-01 05:16 | +5 | BNB | DOWN | 0.69 | 0.74 | 0.21 |
| 01-01 05:16 | +10 stop | BTC | DOWN | 0.69 | 0.80 | 0.83 |
| 01-01 05:16 | +20 | BTC | DOWN | 0.69 | 0.92 | 2.13 |

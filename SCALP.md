# Range-Scalp Bot

*Updated Sun Dec 06 18:26 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 80877 | 70542 | 10335 (184) | 3 | $-21960.14 | -4.3% |
| **+10¢** | 60126 | 48027 | 12099 (229) | 3 | $-20818.00 | -5.5% |
| **+15¢** | 50376 | 37353 | 13023 (291) | 4 | $-18750.85 | -5.9% |
| **+20¢** | 44832 | 31132 | 13700 (365) | 4 | $-16960.19 | -6.0% |
| **+10¢ (15¢ stop)** | 98245 | 98000 | 245 (146) | 0 | $-36289.75 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-06 18:26 | +10 stop | DOGE | UP | 0.28 | 0.55 | 2.37 |
| 12-06 18:26 | +5 | ZEC | DOWN | 0.51 | 0.56 | 0.14 |
| 12-06 18:25 | +10 stop | DOGE | DOWN | 0.49 | 0.30 | -2.23 |
| 12-06 18:24 | +10 | HYPE | UP | 0.41 | 0.63 | 1.86 |
| 12-06 18:23 | +5 | HYPE | UP | 0.64 | 0.70 | 0.28 |
| 12-06 18:23 | +5 | ZEC | DOWN | 0.61 | 0.72 | 0.78 |
| 12-06 18:23 | +5 | XRP | UP | 0.70 | 0.75 | 0.21 |
| 12-06 18:23 | +5 | ZEC | DOWN | 0.66 | 0.71 | 0.19 |
| 12-06 18:22 | +10 stop | ZEC | DOWN | 0.71 | 0.56 | -1.83 |
| 12-06 18:22 | +15 | ZEC | DOWN | 0.70 | open |  |
| 12-06 18:22 | +10 | ZEC | DOWN | 0.71 | 0.81 | 0.74 |
| 12-06 18:22 | +10 stop | XRP | UP | 0.63 | 0.75 | 0.89 |
| 12-06 18:21 | +5 | NEAR | UP | 0.68 | 0.76 | 0.51 |
| 12-06 18:21 | +15 | HYPE | UP | 0.65 | 0.96 | 2.90 |
| 12-06 18:21 | +10 stop | HYPE | UP | 0.63 | 0.47 | -1.92 |
| 12-06 18:21 | +5 | HYPE | UP | 0.60 | 0.66 | 0.27 |
| 12-06 18:21 | +10 stop | DOGE | UP | 0.58 | 0.37 | -2.45 |
| 12-06 18:20 | +5 | NEAR | UP | 0.61 | 0.67 | 0.27 |
| 12-06 18:20 | +10 | HYPE | UP | 0.57 | 0.67 | 0.66 |
| 12-06 18:20 | +5 | HYPE | UP | 0.57 | 0.65 | 0.46 |
| 12-06 18:20 | +10 stop | XRP | UP | 0.53 | 0.37 | -1.95 |
| 12-06 18:19 | +10 stop | SOL | DOWN | 0.56 | 0.31 | -2.88 |
| 12-06 18:19 | +10 stop | BTC | DOWN | 0.70 | 0.85 | 1.26 |
| 12-06 18:19 | +10 stop | XRP | DOWN | 0.53 | 0.64 | 0.75 |
| 12-06 18:19 | +10 stop | DOGE | UP | 0.67 | 0.45 | -2.54 |
| 12-06 18:19 | +10 | DOGE | UP | 0.67 | open |  |
| 12-06 18:19 | +5 | DOGE | UP | 0.67 | open |  |
| 12-06 18:18 | +5 | BNB | DOWN | 0.64 | 0.74 | 0.70 |
| 12-06 18:18 | +5 | SOL | UP | 0.67 | 0.81 | 1.13 |
| 12-06 18:18 | +10 stop | ETH | DOWN | 0.56 | 0.67 | 0.76 |
| 12-06 18:17 | +10 stop | ZEC | DOWN | 0.71 | 0.81 | 0.74 |
| 12-06 18:17 | +5 | ZEC | DOWN | 0.71 | 0.76 | 0.22 |
| 12-06 18:17 | +10 stop | NEAR | UP | 0.62 | 0.76 | 1.14 |
| 12-06 18:17 | +20 | NEAR | UP | 0.61 | 0.82 | 1.82 |
| 12-06 18:17 | +15 | NEAR | UP | 0.61 | 0.76 | 1.20 |
| 12-06 18:17 | +10 | NEAR | UP | 0.61 | 0.76 | 1.20 |
| 12-06 18:17 | +5 | NEAR | UP | 0.61 | 0.69 | 0.48 |
| 12-06 18:17 | +10 stop | HYPE | UP | 0.50 | 0.65 | 1.14 |
| 12-06 18:17 | +20 | HYPE | UP | 0.50 | 0.96 | 4.36 |
| 12-06 18:17 | +15 | HYPE | UP | 0.50 | 0.66 | 1.24 |

# Range-Scalp Bot

*Updated Mon Dec 28 12:27 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 104801 | 91458 | 13343 (271) | 1 | $-27992.66 | -4.2% |
| **+10¢** | 77460 | 61821 | 15639 (331) | 2 | $-26728.60 | -5.5% |
| **+15¢** | 64781 | 47974 | 16807 (415) | 3 | $-23909.71 | -5.9% |
| **+20¢** | 57656 | 39972 | 17684 (515) | 4 | $-21512.19 | -6.0% |
| **+10¢ (15¢ stop)** | 126069 | 125702 | 367 (219) | 0 | $-44579.18 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-28 12:26 | +10 stop | BNB | UP | 0.60 | 0.73 | 0.99 |
| 12-28 12:24 | +10 stop | DOGE | DOWN | 0.69 | 0.80 | 0.83 |
| 12-28 12:24 | +5 | SOL | UP | 0.54 | 0.59 | 0.15 |
| 12-28 12:24 | +5 | XRP | DOWN | 0.48 | 0.65 | 1.36 |
| 12-28 12:24 | +10 stop | HYPE | DOWN | 0.70 | 0.85 | 1.26 |
| 12-28 12:23 | +10 stop | BTC | DOWN | 0.68 | 0.82 | 1.13 |
| 12-28 12:23 | +20 | BTC | DOWN | 0.68 | open |  |
| 12-28 12:23 | +15 | BTC | DOWN | 0.67 | 0.82 | 1.23 |
| 12-28 12:23 | +10 | BTC | DOWN | 0.67 | 0.77 | 0.71 |
| 12-28 12:23 | +5 | BTC | DOWN | 0.67 | 0.76 | 0.61 |
| 12-28 12:23 | +10 stop | SOL | UP | 0.69 | 0.49 | -2.33 |
| 12-28 12:23 | +5 | SOL | UP | 0.68 | 0.76 | 0.51 |
| 12-28 12:23 | +10 stop | XRP | DOWN | 0.55 | 0.65 | 0.66 |
| 12-28 12:23 | +20 | XRP | DOWN | 0.55 | 0.81 | 2.31 |
| 12-28 12:23 | +10 | XRP | DOWN | 0.55 | 0.65 | 0.66 |
| 12-28 12:23 | +5 | XRP | DOWN | 0.55 | 0.60 | 0.15 |
| 12-28 12:23 | +10 stop | NEAR | UP | 0.68 | 0.47 | -2.44 |
| 12-28 12:23 | +10 stop | ETH | DOWN | 0.68 | 0.78 | 0.71 |
| 12-28 12:23 | +20 | ETH | DOWN | 0.68 | 0.92 | 2.19 |
| 12-28 12:23 | +15 | ETH | DOWN | 0.68 | 0.85 | 1.45 |
| 12-28 12:23 | +10 | ETH | DOWN | 0.69 | 0.80 | 0.83 |
| 12-28 12:23 | +5 | ETH | DOWN | 0.69 | 0.78 | 0.62 |
| 12-28 12:22 | +10 stop | HYPE | DOWN | 0.71 | 0.53 | -2.13 |
| 12-28 12:22 | +10 | HYPE | DOWN | 0.70 | 0.85 | 1.26 |
| 12-28 12:22 | +5 | HYPE | DOWN | 0.70 | 0.75 | 0.21 |
| 12-28 12:22 | +10 | DOGE | DOWN | 0.64 | 0.80 | 1.31 |
| 12-28 12:22 | +5 | DOGE | DOWN | 0.64 | 0.73 | 0.59 |
| 12-28 12:21 | +10 stop | SOL | DOWN | 0.69 | 0.49 | -2.33 |
| 12-28 12:21 | +10 stop | DOGE | DOWN | 0.68 | 0.50 | -2.14 |
| 12-28 12:21 | +10 stop | BNB | UP | 0.53 | 0.75 | 1.84 |
| 12-28 12:21 | +20 | DOGE | DOWN | 0.55 | 0.80 | 2.20 |
| 12-28 12:21 | +15 | DOGE | DOWN | 0.55 | 0.73 | 1.48 |
| 12-28 12:21 | +10 | DOGE | DOWN | 0.55 | 0.66 | 0.76 |
| 12-28 12:21 | +5 | DOGE | DOWN | 0.55 | 0.66 | 0.76 |
| 12-28 12:21 | +10 stop | HYPE | DOWN | 0.65 | 0.77 | 0.91 |
| 12-28 12:21 | +15 | HYPE | DOWN | 0.65 | 0.85 | 1.75 |
| 12-28 12:21 | +10 | HYPE | DOWN | 0.65 | 0.77 | 0.91 |
| 12-28 12:21 | +5 | HYPE | DOWN | 0.65 | 0.74 | 0.60 |
| 12-28 12:21 | +15 | XRP | DOWN | 0.67 | 0.89 | 1.97 |
| 12-28 12:20 | +10 stop | ZEC | DOWN | 0.51 | 0.64 | 0.95 |

# Range-Scalp Bot

*Updated Thu Dec 31 06:25 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 107913 | 94147 | 13766 (283) | 2 | $-28988.80 | -4.3% |
| **+10¢** | 79776 | 63637 | 16139 (352) | 2 | $-27652.78 | -5.5% |
| **+15¢** | 66715 | 49367 | 17348 (443) | 2 | $-24796.55 | -5.9% |
| **+20¢** | 59367 | 41121 | 18246 (545) | 3 | $-22309.05 | -6.0% |
| **+10¢ (15¢ stop)** | 129734 | 129346 | 388 (233) | 0 | $-45828.22 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-31 06:23 | +10 stop | SOL | DOWN | 0.38 | 0.54 | 1.25 |
| 12-31 06:23 | +20 | SOL | DOWN | 0.38 | 0.64 | 2.26 |
| 12-31 06:23 | +15 | SOL | DOWN | 0.38 | 0.54 | 1.25 |
| 12-31 06:23 | +10 | SOL | DOWN | 0.38 | 0.54 | 1.25 |
| 12-31 06:23 | +5 | SOL | DOWN | 0.38 | 0.54 | 1.25 |
| 12-31 06:22 | +10 stop | NEAR | DOWN | 0.65 | 0.81 | 1.33 |
| 12-31 06:22 | +15 | NEAR | DOWN | 0.65 | 0.81 | 1.33 |
| 12-31 06:22 | +10 | NEAR | DOWN | 0.65 | 0.81 | 1.33 |
| 12-31 06:22 | +5 | NEAR | DOWN | 0.65 | 0.81 | 1.33 |
| 12-31 06:19 | +10 stop | HYPE | UP | 0.58 | 0.73 | 1.18 |
| 12-31 06:19 | +10 | HYPE | UP | 0.57 | 0.73 | 1.28 |
| 12-31 06:19 | +5 | HYPE | UP | 0.57 | 0.63 | 0.25 |
| 12-31 06:17 | +5 | NEAR | DOWN | 0.68 | 0.77 | 0.61 |
| 12-31 06:17 | +10 stop | SOL | DOWN | 0.53 | 0.71 | 1.47 |
| 12-31 06:17 | +20 | SOL | DOWN | 0.54 | 0.77 | 2.00 |
| 12-31 06:17 | +15 | SOL | DOWN | 0.54 | 0.71 | 1.38 |
| 12-31 06:17 | +10 | SOL | DOWN | 0.54 | 0.71 | 1.38 |
| 12-31 06:17 | +5 | SOL | DOWN | 0.52 | 0.59 | 0.32 |
| 12-31 06:17 | +10 stop | XRP | DOWN | 0.63 | 0.73 | 0.69 |
| 12-31 06:17 | +10 stop | ETH | DOWN | 0.58 | 0.71 | 0.97 |
| 12-31 06:17 | +20 | ETH | DOWN | 0.57 | 0.84 | 2.42 |
| 12-31 06:17 | +15 | ETH | DOWN | 0.57 | 0.84 | 2.42 |
| 12-31 06:17 | +10 | ETH | DOWN | 0.57 | 0.71 | 1.07 |
| 12-31 06:17 | +5 | ETH | DOWN | 0.57 | 0.71 | 1.07 |
| 12-31 06:16 | +5 | HYPE | UP | 0.64 | 0.70 | 0.28 |
| 12-31 06:16 | +5 | ZEC | DOWN | 0.71 | 0.78 | 0.42 |
| 12-31 06:16 | +10 stop | BNB | DOWN | 0.64 | 0.74 | 0.69 |
| 12-31 06:16 | +20 | BNB | DOWN | 0.64 | 0.94 | 2.75 |
| 12-31 06:16 | +15 | BNB | DOWN | 0.64 | 0.81 | 1.42 |
| 12-31 06:16 | +10 | BNB | DOWN | 0.64 | 0.74 | 0.69 |
| 12-31 06:16 | +5 | BNB | DOWN | 0.64 | 0.72 | 0.48 |
| 12-31 06:16 | +10 stop | NEAR | DOWN | 0.65 | 0.77 | 0.91 |
| 12-31 06:16 | +20 | NEAR | DOWN | 0.65 | open |  |
| 12-31 06:16 | +15 | NEAR | DOWN | 0.65 | 0.80 | 1.22 |
| 12-31 06:16 | +10 | NEAR | DOWN | 0.65 | 0.77 | 0.91 |
| 12-31 06:16 | +5 | NEAR | DOWN | 0.65 | 0.71 | 0.29 |
| 12-31 06:16 | +10 stop | ZEC | DOWN | 0.71 | 0.85 | 1.16 |
| 12-31 06:16 | +20 | ZEC | DOWN | 0.71 | 0.91 | 1.82 |
| 12-31 06:16 | +15 | ZEC | DOWN | 0.71 | 0.86 | 1.26 |
| 12-31 06:16 | +10 | ZEC | DOWN | 0.71 | 0.85 | 1.16 |

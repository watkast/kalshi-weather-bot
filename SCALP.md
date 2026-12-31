# Range-Scalp Bot

*Updated Thu Dec 31 03:00 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 107671 | 93933 | 13738 (283) | 0 | $-28931.90 | -4.3% |
| **+10¢** | 79596 | 63495 | 16101 (352) | 0 | $-27559.92 | -5.5% |
| **+15¢** | 66574 | 49265 | 17309 (443) | 0 | $-24706.94 | -5.9% |
| **+20¢** | 59245 | 41039 | 18206 (545) | 0 | $-22230.22 | -6.0% |
| **+10¢ (15¢ stop)** | 129469 | 129081 | 388 (233) | 0 | $-45777.28 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-31 02:58 | +20 | NEAR | DOWN | 0.70 | 0.97 | 2.48 |
| 12-31 02:58 | +15 | NEAR | DOWN | 0.70 | 0.97 | 2.48 |
| 12-31 02:58 | +10 | NEAR | DOWN | 0.71 | 0.82 | 0.84 |
| 12-31 02:58 | +5 | NEAR | DOWN | 0.70 | 0.82 | 0.94 |
| 12-31 02:50 | +10 stop | NEAR | UP | 0.58 | 0.30 | -3.13 |
| 12-31 02:50 | +10 stop | DOGE | UP | 0.64 | 0.74 | 0.69 |
| 12-31 02:49 | +10 stop | BTC | UP | 0.66 | 0.78 | 0.91 |
| 12-31 02:49 | +10 | BTC | UP | 0.66 | 0.78 | 0.91 |
| 12-31 02:49 | +5 | BTC | UP | 0.66 | 0.72 | 0.29 |
| 12-31 02:49 | +10 stop | DOGE | UP | 0.48 | 0.58 | 0.64 |
| 12-31 02:49 | +10 stop | ZEC | DOWN | 0.66 | 0.78 | 0.91 |
| 12-31 02:49 | +15 | ZEC | DOWN | 0.65 | 0.82 | 1.43 |
| 12-31 02:49 | +10 | ZEC | DOWN | 0.65 | 0.78 | 1.01 |
| 12-31 02:48 | +10 stop | HYPE | UP | 0.63 | 0.73 | 0.69 |
| 12-31 02:48 | +5 | HYPE | UP | 0.61 | 0.71 | 0.69 |
| 12-31 02:47 | +10 | BTC | UP | 0.65 | 0.75 | 0.70 |
| 12-31 02:47 | +5 | BTC | UP | 0.65 | 0.75 | 0.70 |
| 12-31 02:47 | +5 | ZEC | DOWN | 0.71 | 0.78 | 0.42 |
| 12-31 02:47 | +10 stop | DOGE | UP | 0.61 | 0.72 | 0.78 |
| 12-31 02:47 | +5 | HYPE | UP | 0.59 | 0.65 | 0.27 |
| 12-31 02:46 | +5 | HYPE | UP | 0.54 | 0.60 | 0.25 |
| 12-31 02:46 | +10 stop | NEAR | DOWN | 0.59 | 0.40 | -2.24 |
| 12-31 02:46 | +20 | NEAR | DOWN | 0.59 | 0.80 | 1.81 |
| 12-31 02:46 | +15 | NEAR | DOWN | 0.59 | 0.77 | 1.50 |
| 12-31 02:46 | +10 | NEAR | DOWN | 0.59 | 0.69 | 0.68 |
| 12-31 02:46 | +5 | NEAR | DOWN | 0.59 | 0.69 | 0.68 |
| 12-31 02:46 | +10 stop | DOGE | DOWN | 0.56 | 0.41 | -1.85 |
| 12-31 02:46 | +20 | DOGE | DOWN | 0.56 | yes | -5.78 |
| 12-31 02:46 | +15 | DOGE | DOWN | 0.56 | yes | -5.78 |
| 12-31 02:46 | +10 | DOGE | DOWN | 0.56 | yes | -5.78 |
| 12-31 02:46 | +5 | DOGE | DOWN | 0.56 | yes | -5.78 |
| 12-31 02:46 | +5 | ZEC | DOWN | 0.53 | 0.59 | 0.25 |
| 12-31 02:45 | +10 stop | BTC | UP | 0.62 | 0.75 | 0.99 |
| 12-31 02:45 | +20 | BTC | UP | 0.62 | 0.86 | 2.14 |
| 12-31 02:45 | +15 | BTC | UP | 0.61 | 0.78 | 1.40 |
| 12-31 02:45 | +10 | BTC | UP | 0.61 | 0.71 | 0.68 |
| 12-31 02:45 | +5 | BTC | UP | 0.61 | 0.70 | 0.58 |
| 12-31 02:45 | +10 stop | SOL | UP | 0.62 | 0.74 | 0.89 |
| 12-31 02:45 | +20 | SOL | UP | 0.62 | 0.87 | 2.25 |
| 12-31 02:45 | +15 | SOL | UP | 0.62 | 0.80 | 1.51 |

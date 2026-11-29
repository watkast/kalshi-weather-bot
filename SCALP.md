# Range-Scalp Bot

*Updated Sun Nov 29 17:23 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 75683 | 66015 | 9668 (172) | 0 | $-20458.65 | -4.3% |
| **+10¢** | 56373 | 45091 | 11282 (218) | 0 | $-19043.45 | -5.4% |
| **+15¢** | 47198 | 35051 | 12147 (277) | 0 | $-17058.23 | -5.8% |
| **+20¢** | 41999 | 29219 | 12780 (346) | 0 | $-15372.23 | -5.8% |
| **+10¢ (15¢ stop)** | 92129 | 91905 | 224 (136) | 0 | $-34094.77 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 11-29 17:18 | +15 | NEAR | DOWN | 0.65 | 0.82 | 1.43 |
| 11-29 17:18 | +10 stop | NEAR | DOWN | 0.62 | 0.76 | 1.10 |
| 11-29 17:18 | +10 | NEAR | DOWN | 0.63 | 0.76 | 1.00 |
| 11-29 17:18 | +5 | NEAR | DOWN | 0.68 | 0.76 | 0.51 |
| 11-29 17:17 | +10 stop | ZEC | DOWN | 0.62 | 0.72 | 0.68 |
| 11-29 17:17 | +20 | ZEC | DOWN | 0.62 | 0.82 | 1.72 |
| 11-29 17:17 | +15 | ZEC | DOWN | 0.62 | 0.80 | 1.51 |
| 11-29 17:17 | +10 | ZEC | DOWN | 0.62 | 0.72 | 0.68 |
| 11-29 17:17 | +5 | ZEC | DOWN | 0.62 | 0.72 | 0.68 |
| 11-29 17:16 | +10 stop | NEAR | DOWN | 0.52 | 0.62 | 0.65 |
| 11-29 17:16 | +20 | NEAR | DOWN | 0.52 | 0.76 | 2.09 |
| 11-29 17:16 | +15 | NEAR | DOWN | 0.52 | 0.67 | 1.16 |
| 11-29 17:16 | +10 | NEAR | DOWN | 0.52 | 0.62 | 0.65 |
| 11-29 17:16 | +5 | NEAR | DOWN | 0.53 | 0.59 | 0.25 |
| 11-29 17:16 | +10 stop | HYPE | DOWN | 0.60 | 0.72 | 0.92 |
| 11-29 17:16 | +20 | HYPE | DOWN | 0.61 | 0.82 | 1.82 |
| 11-29 17:16 | +15 | HYPE | DOWN | 0.66 | 0.82 | 1.33 |
| 11-29 17:16 | +10 | HYPE | DOWN | 0.66 | 0.82 | 1.33 |
| 11-29 17:16 | +5 | HYPE | DOWN | 0.66 | 0.72 | 0.29 |
| 11-29 13:31 | +10 stop | ZEC | UP | 0.63 | no | -6.47 |
| 11-29 13:31 | +20 | ZEC | UP | 0.61 | no | -6.27 |
| 11-29 13:31 | +15 | ZEC | UP | 0.61 | no | -6.27 |
| 11-29 13:31 | +10 | ZEC | UP | 0.60 | no | -6.17 |
| 11-29 13:31 | +5 | ZEC | UP | 0.61 | no | -6.27 |
| 11-29 13:31 | +10 stop | XRP | UP | 0.68 | no | -6.96 |
| 11-29 13:31 | +5 | XRP | UP | 0.69 | no | -7.05 |
| 11-29 13:31 | +20 | XRP | UP | 0.71 | no | -7.25 |
| 11-29 13:31 | +15 | XRP | UP | 0.71 | no | -7.25 |
| 11-29 13:31 | +10 | XRP | UP | 0.71 | no | -7.25 |
| 11-29 13:31 | +10 stop | SOL | UP | 0.62 | no | -6.37 |
| 11-29 13:31 | +20 | SOL | UP | 0.62 | no | -6.37 |
| 11-29 13:31 | +15 | SOL | UP | 0.62 | no | -6.37 |
| 11-29 13:31 | +10 | SOL | UP | 0.62 | no | -6.37 |
| 11-29 13:31 | +5 | SOL | UP | 0.62 | 0.67 | 0.17 |
| 11-29 13:31 | +10 stop | ETH | UP | 0.63 | no | -6.47 |
| 11-29 13:31 | +20 | ETH | UP | 0.63 | no | -6.47 |
| 11-29 13:31 | +15 | ETH | UP | 0.63 | no | -6.47 |
| 11-29 13:31 | +10 | ETH | UP | 0.63 | no | -6.47 |
| 11-29 13:31 | +5 | ETH | UP | 0.63 | 0.72 | 0.58 |
| 11-29 13:31 | +10 stop | NEAR | UP | 0.64 | 0.74 | 0.69 |

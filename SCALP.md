# Range-Scalp Bot

*Updated Thu Dec 24 09:49 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 98489 | 85936 | 12553 (253) | 0 | $-26379.87 | -4.3% |
| **+10¢** | 72887 | 58184 | 14703 (309) | 0 | $-25071.61 | -5.5% |
| **+15¢** | 61027 | 45217 | 15810 (393) | 0 | $-22402.38 | -5.9% |
| **+20¢** | 54262 | 37630 | 16632 (487) | 0 | $-20195.73 | -5.9% |
| **+10¢ (15¢ stop)** | 118767 | 118424 | 343 (203) | 0 | $-42684.14 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-24 06:27 | +5 | SOL | UP | 0.53 | 0.63 | 0.65 |
| 12-24 06:27 | +10 stop | NEAR | DOWN | 0.65 | 0.77 | 0.91 |
| 12-24 06:27 | +10 stop | BNB | UP | 0.65 | 0.78 | 1.01 |
| 12-24 06:27 | +15 | BNB | UP | 0.65 | 0.92 | 2.43 |
| 12-24 06:27 | +10 | BNB | UP | 0.65 | 0.78 | 1.01 |
| 12-24 06:27 | +5 | BNB | UP | 0.65 | 0.78 | 1.01 |
| 12-24 06:26 | +10 stop | SOL | UP | 0.60 | 0.70 | 0.68 |
| 12-24 06:26 | +20 | SOL | UP | 0.60 | 0.86 | 2.34 |
| 12-24 06:26 | +15 | SOL | UP | 0.60 | 0.86 | 2.34 |
| 12-24 06:26 | +10 | SOL | UP | 0.60 | 0.70 | 0.68 |
| 12-24 06:26 | +5 | SOL | UP | 0.60 | 0.65 | 0.17 |
| 12-24 06:22 | +10 stop | NEAR | UP | 0.63 | 0.46 | -2.05 |
| 12-24 06:22 | +10 stop | HYPE | DOWN | 0.50 | 0.69 | 1.53 |
| 12-24 06:22 | +20 | HYPE | DOWN | 0.50 | 0.72 | 1.83 |
| 12-24 06:22 | +15 | HYPE | DOWN | 0.49 | 0.69 | 1.67 |
| 12-24 06:22 | +10 | HYPE | DOWN | 0.48 | 0.59 | 0.75 |
| 12-24 06:22 | +5 | HYPE | DOWN | 0.49 | 0.59 | 0.65 |
| 12-24 06:21 | +10 stop | BNB | UP | 0.71 | 0.85 | 1.16 |
| 12-24 06:21 | +10 stop | NEAR | DOWN | 0.65 | 0.32 | -3.62 |
| 12-24 06:21 | +10 stop | DOGE | DOWN | 0.65 | 0.40 | -2.83 |
| 12-24 06:21 | +10 | DOGE | DOWN | 0.65 | yes | -6.66 |
| 12-24 06:20 | +10 stop | XRP | DOWN | 0.59 | 0.29 | -3.32 |
| 12-24 06:20 | +5 | DOGE | DOWN | 0.64 | yes | -6.57 |
| 12-24 06:19 | +5 | BTC | UP | 0.69 | 0.79 | 0.73 |
| 12-24 06:19 | +10 stop | BNB | UP | 0.57 | 0.42 | -1.86 |
| 12-24 06:19 | +10 stop | ZEC | DOWN | 0.54 | 0.35 | -2.24 |
| 12-24 06:19 | +5 | ZEC | DOWN | 0.54 | 0.90 | 3.36 |
| 12-24 06:19 | +10 stop | SOL | DOWN | 0.52 | 0.35 | -2.04 |
| 12-24 06:19 | +10 stop | ETH | UP | 0.64 | 0.74 | 0.69 |
| 12-24 06:19 | +10 stop | DOGE | DOWN | 0.57 | 0.67 | 0.66 |
| 12-24 06:18 | +5 | BTC | UP | 0.58 | 0.65 | 0.36 |
| 12-24 06:18 | +10 stop | ETH | UP | 0.71 | 0.56 | -1.83 |
| 12-24 06:18 | +10 | ETH | UP | 0.71 | 0.82 | 0.84 |
| 12-24 06:18 | +5 | ETH | UP | 0.71 | 0.78 | 0.42 |
| 12-24 06:18 | +5 | NEAR | UP | 0.64 | no | -6.57 |
| 12-24 06:17 | +10 stop | SOL | UP | 0.64 | 0.44 | -2.35 |
| 12-24 06:17 | +20 | SOL | UP | 0.64 | 0.84 | 1.73 |
| 12-24 06:17 | +15 | SOL | UP | 0.64 | 0.81 | 1.42 |
| 12-24 06:17 | +10 | SOL | UP | 0.64 | 0.81 | 1.42 |
| 12-24 06:17 | +5 | SOL | UP | 0.64 | 0.81 | 1.42 |

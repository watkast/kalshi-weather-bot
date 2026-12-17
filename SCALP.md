# Range-Scalp Bot

*Updated Thu Dec 17 23:14 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 89033 | 77652 | 11381 (229) | 0 | $-24003.77 | -4.3% |
| **+10¢** | 66052 | 52741 | 13311 (285) | 0 | $-22591.61 | -5.4% |
| **+15¢** | 55295 | 40972 | 14323 (362) | 0 | $-20298.70 | -5.9% |
| **+20¢** | 49206 | 34147 | 15059 (443) | 0 | $-18255.24 | -5.9% |
| **+10¢ (15¢ stop)** | 107755 | 107451 | 304 (185) | 0 | $-39172.74 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-17 23:04 | +5 | ZEC | DOWN | 0.63 | 0.68 | 0.17 |
| 12-17 23:02 | +5 | ZEC | DOWN | 0.62 | 0.67 | 0.17 |
| 12-17 23:01 | +10 stop | NEAR | DOWN | 0.71 | 0.84 | 1.05 |
| 12-17 23:01 | +20 | NEAR | DOWN | 0.71 | 0.92 | 1.90 |
| 12-17 23:01 | +15 | NEAR | DOWN | 0.71 | 0.86 | 1.26 |
| 12-17 23:01 | +10 | NEAR | DOWN | 0.71 | 0.84 | 1.05 |
| 12-17 23:01 | +5 | NEAR | DOWN | 0.71 | 0.80 | 0.63 |
| 12-17 23:01 | +10 stop | ZEC | DOWN | 0.60 | 0.71 | 0.78 |
| 12-17 23:01 | +20 | ZEC | DOWN | 0.61 | 0.82 | 1.82 |
| 12-17 23:01 | +15 | ZEC | DOWN | 0.61 | 0.82 | 1.78 |
| 12-17 23:01 | +10 | ZEC | DOWN | 0.59 | 0.71 | 0.88 |
| 12-17 23:01 | +5 | ZEC | DOWN | 0.59 | 0.65 | 0.27 |
| 12-17 22:58 | +10 stop | DOGE | DOWN | 0.61 | 0.87 | 2.35 |
| 12-17 22:58 | +20 | DOGE | DOWN | 0.61 | 0.87 | 2.35 |
| 12-17 22:58 | +15 | DOGE | DOWN | 0.61 | 0.87 | 2.35 |
| 12-17 22:58 | +10 | DOGE | DOWN | 0.61 | 0.87 | 2.35 |
| 12-17 22:58 | +5 | DOGE | DOWN | 0.61 | 0.87 | 2.35 |
| 12-17 22:57 | +10 stop | ETH | UP | 0.31 | 0.57 | 2.27 |
| 12-17 22:57 | +10 stop | BTC | DOWN | 0.51 | 0.76 | 2.19 |
| 12-17 22:57 | +10 | BTC | DOWN | 0.43 | 0.54 | 0.74 |
| 12-17 22:57 | +5 | BTC | DOWN | 0.42 | 0.54 | 0.84 |
| 12-17 22:57 | +10 stop | NEAR | UP | 0.71 | 0.52 | -2.23 |
| 12-17 22:56 | +10 stop | BTC | UP | 0.44 | 0.55 | 0.74 |
| 12-17 22:56 | +15 | BTC | UP | 0.45 | no | -4.68 |
| 12-17 22:56 | +10 | BTC | UP | 0.43 | 0.55 | 0.84 |
| 12-17 22:56 | +5 | BTC | UP | 0.43 | 0.55 | 0.84 |
| 12-17 22:55 | +10 stop | NEAR | DOWN | 0.58 | 0.42 | -1.96 |
| 12-17 22:55 | +20 | NEAR | DOWN | 0.58 | 0.80 | 1.90 |
| 12-17 22:55 | +15 | NEAR | DOWN | 0.58 | 0.80 | 1.90 |
| 12-17 22:55 | +10 | NEAR | DOWN | 0.58 | 0.80 | 1.90 |
| 12-17 22:55 | +5 | NEAR | DOWN | 0.58 | 0.80 | 1.90 |
| 12-17 22:55 | +10 stop | DOGE | UP | 0.58 | 0.74 | 1.26 |
| 12-17 22:55 | +20 | DOGE | UP | 0.58 | 0.79 | 1.78 |
| 12-17 22:55 | +15 | DOGE | UP | 0.58 | 0.74 | 1.26 |
| 12-17 22:55 | +10 | DOGE | UP | 0.58 | 0.74 | 1.26 |
| 12-17 22:55 | +5 | DOGE | UP | 0.58 | 0.64 | 0.21 |
| 12-17 22:55 | +10 stop | ETH | UP | 0.47 | 0.63 | 1.25 |
| 12-17 22:54 | +10 stop | HYPE | UP | 0.67 | 0.46 | -2.44 |
| 12-17 22:53 | +10 stop | HYPE | UP | 0.54 | 0.64 | 0.66 |
| 12-17 22:53 | +10 stop | BNB | DOWN | 0.66 | 0.81 | 1.23 |

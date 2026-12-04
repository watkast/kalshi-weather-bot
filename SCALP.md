# Range-Scalp Bot

*Updated Fri Dec 04 02:29 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 78400 | 68384 | 10016 (176) | 2 | $-21264.19 | -4.3% |
| **+10¢** | 58313 | 46600 | 11713 (223) | 6 | $-20012.83 | -5.5% |
| **+15¢** | 48844 | 36232 | 12612 (284) | 6 | $-17998.01 | -5.9% |
| **+20¢** | 43465 | 30188 | 13277 (355) | 6 | $-16352.45 | -6.0% |
| **+10¢ (15¢ stop)** | 95428 | 95195 | 233 (138) | 0 | $-35487.76 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-04 02:28 | +5 | HYPE | UP | 0.36 | 0.62 | 2.28 |
| 12-04 02:28 | +10 stop | SOL | UP | 0.40 | 0.69 | 2.58 |
| 12-04 02:28 | +5 | SOL | UP | 0.40 | 0.69 | 2.58 |
| 12-04 02:28 | +10 stop | HYPE | DOWN | 0.48 | 0.66 | 1.46 |
| 12-04 02:28 | +5 | HYPE | DOWN | 0.49 | 0.56 | 0.34 |
| 12-04 02:26 | +5 | DOGE | DOWN | 0.57 | 0.63 | 0.25 |
| 12-04 02:25 | +10 stop | SOL | UP | 0.68 | 0.43 | -2.84 |
| 12-04 02:25 | +10 | SOL | UP | 0.67 | open |  |
| 12-04 02:25 | +10 stop | BTC | DOWN | 0.64 | 0.86 | 1.94 |
| 12-04 02:25 | +5 | SOL | UP | 0.69 | 0.74 | 0.21 |
| 12-04 02:25 | +5 | DOGE | DOWN | 0.49 | 0.69 | 1.67 |
| 12-04 02:24 | +10 stop | XRP | DOWN | 0.55 | 0.84 | 2.62 |
| 12-04 02:24 | +5 | DOGE | DOWN | 0.58 | 0.65 | 0.36 |
| 12-04 02:24 | +10 stop | XRP | DOWN | 0.58 | 0.68 | 0.66 |
| 12-04 02:24 | +5 | ZEC | UP | 0.66 | 0.76 | 0.71 |
| 12-04 02:23 | +10 stop | DOGE | DOWN | 0.65 | 0.77 | 0.91 |
| 12-04 02:23 | +5 | XRP | DOWN | 0.65 | 0.84 | 1.64 |
| 12-04 02:23 | +5 | DOGE | DOWN | 0.68 | 0.73 | 0.21 |
| 12-04 02:23 | +5 | SOL | UP | 0.47 | 0.59 | 0.85 |
| 12-04 02:23 | +5 | ETH | UP | 0.69 | 0.77 | 0.52 |
| 12-04 02:23 | +10 stop | BTC | DOWN | 0.66 | 0.80 | 1.12 |
| 12-04 02:23 | +10 stop | XRP | UP | 0.52 | 0.34 | -2.14 |
| 12-04 02:23 | +5 | XRP | UP | 0.53 | 0.59 | 0.25 |
| 12-04 02:23 | +10 stop | SOL | UP | 0.58 | 0.69 | 0.79 |
| 12-04 02:23 | +10 | SOL | UP | 0.57 | 0.69 | 0.88 |
| 12-04 02:23 | +5 | SOL | UP | 0.55 | 0.60 | 0.15 |
| 12-04 02:23 | +5 | DOGE | UP | 0.42 | 0.56 | 1.04 |
| 12-04 02:23 | +10 stop | ZEC | UP | 0.67 | 0.85 | 1.55 |
| 12-04 02:23 | +10 | ZEC | UP | 0.66 | 0.76 | 0.71 |
| 12-04 02:23 | +5 | ZEC | UP | 0.66 | 0.72 | 0.29 |
| 12-04 02:22 | +10 stop | NEAR | UP | 0.67 | 0.87 | 1.76 |
| 12-04 02:22 | +10 | NEAR | UP | 0.67 | 0.87 | 1.76 |
| 12-04 02:22 | +5 | NEAR | UP | 0.67 | 0.87 | 1.76 |
| 12-04 02:22 | +10 stop | DOGE | UP | 0.61 | 0.45 | -1.95 |
| 12-04 02:22 | +15 | DOGE | UP | 0.60 | open |  |
| 12-04 02:22 | +10 | DOGE | UP | 0.60 | open |  |
| 12-04 02:22 | +5 | DOGE | UP | 0.60 | 0.69 | 0.58 |
| 12-04 02:22 | +10 stop | ETH | UP | 0.68 | 0.83 | 1.24 |
| 12-04 02:22 | +20 | ETH | UP | 0.68 | 0.88 | 1.76 |
| 12-04 02:22 | +15 | ETH | UP | 0.66 | 0.83 | 1.44 |

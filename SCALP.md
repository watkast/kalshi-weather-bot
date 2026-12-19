# Range-Scalp Bot

*Updated Sat Dec 19 00:44 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 90717 | 79138 | 11579 (234) | 0 | $-24337.99 | -4.3% |
| **+10¢** | 67268 | 53720 | 13548 (291) | 0 | $-22914.32 | -5.4% |
| **+15¢** | 56325 | 41746 | 14579 (370) | 0 | $-20557.25 | -5.8% |
| **+20¢** | 50116 | 34791 | 15325 (453) | 0 | $-18443.23 | -5.9% |
| **+10¢ (15¢ stop)** | 109718 | 109411 | 307 (187) | 0 | $-39804.64 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-19 00:26 | +10 stop | SOL | DOWN | 0.52 | 0.62 | 0.65 |
| 12-19 00:25 | +10 stop | SOL | DOWN | 0.58 | 0.71 | 0.97 |
| 12-19 00:23 | +10 stop | ZEC | DOWN | 0.66 | 0.80 | 1.12 |
| 12-19 00:23 | +10 | ZEC | DOWN | 0.67 | 0.80 | 1.02 |
| 12-19 00:23 | +5 | ZEC | DOWN | 0.67 | 0.74 | 0.40 |
| 12-19 00:22 | +10 | BNB | DOWN | 0.65 | 0.75 | 0.70 |
| 12-19 00:22 | +5 | XRP | DOWN | 0.58 | 0.64 | 0.25 |
| 12-19 00:22 | +10 stop | ZEC | UP | 0.60 | 0.72 | 0.88 |
| 12-19 00:22 | +10 | ZEC | UP | 0.60 | 0.72 | 0.88 |
| 12-19 00:22 | +5 | ZEC | UP | 0.60 | 0.72 | 0.88 |
| 12-19 00:21 | +5 | DOGE | DOWN | 0.64 | 0.70 | 0.30 |
| 12-19 00:21 | +10 stop | BTC | DOWN | 0.70 | 0.82 | 0.94 |
| 12-19 00:21 | +15 | BTC | DOWN | 0.70 | 0.89 | 1.68 |
| 12-19 00:21 | +10 | BTC | DOWN | 0.69 | 0.82 | 1.04 |
| 12-19 00:21 | +5 | BTC | DOWN | 0.69 | 0.76 | 0.42 |
| 12-19 00:20 | +10 stop | HYPE | UP | 0.54 | 0.39 | -1.85 |
| 12-19 00:20 | +5 | DOGE | DOWN | 0.57 | 0.62 | 0.15 |
| 12-19 00:19 | +5 | DOGE | DOWN | 0.54 | 0.61 | 0.35 |
| 12-19 00:19 | +10 stop | ETH | DOWN | 0.68 | 0.86 | 1.55 |
| 12-19 00:19 | +5 | BNB | DOWN | 0.65 | 0.70 | 0.19 |
| 12-19 00:19 | +10 stop | SOL | DOWN | 0.65 | 0.40 | -2.83 |
| 12-19 00:19 | +10 stop | HYPE | DOWN | 0.68 | 0.50 | -2.14 |
| 12-19 00:19 | +10 | HYPE | DOWN | 0.68 | 0.83 | 1.24 |
| 12-19 00:19 | +5 | HYPE | DOWN | 0.68 | 0.77 | 0.61 |
| 12-19 00:18 | +10 stop | DOGE | DOWN | 0.56 | 0.66 | 0.66 |
| 12-19 00:18 | +10 | DOGE | DOWN | 0.56 | 0.66 | 0.66 |
| 12-19 00:18 | +5 | DOGE | DOWN | 0.56 | 0.64 | 0.45 |
| 12-19 00:18 | +10 stop | NEAR | DOWN | 0.58 | 0.70 | 0.87 |
| 12-19 00:18 | +10 stop | BNB | DOWN | 0.59 | 0.70 | 0.78 |
| 12-19 00:17 | +5 | ZEC | UP | 0.63 | 0.71 | 0.48 |
| 12-19 00:17 | +10 stop | DOGE | UP | 0.49 | 0.59 | 0.65 |
| 12-19 00:17 | +20 | DOGE | UP | 0.49 | 0.78 | 2.59 |
| 12-19 00:17 | +15 | DOGE | UP | 0.49 | 0.78 | 2.59 |
| 12-19 00:17 | +10 | DOGE | UP | 0.49 | 0.59 | 0.65 |
| 12-19 00:17 | +5 | DOGE | UP | 0.49 | 0.59 | 0.65 |
| 12-19 00:17 | +10 stop | ETH | UP | 0.64 | 0.49 | -1.85 |
| 12-19 00:17 | +20 | ETH | UP | 0.64 | no | -6.57 |
| 12-19 00:17 | +15 | ETH | UP | 0.64 | no | -6.57 |
| 12-19 00:17 | +10 | ETH | UP | 0.64 | no | -6.57 |
| 12-19 00:17 | +5 | ETH | UP | 0.64 | no | -6.57 |

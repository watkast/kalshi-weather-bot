# Range-Scalp Bot

*Updated Wed Dec 23 06:43 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 97072 | 84668 | 12404 (251) | 0 | $-26204.80 | -4.3% |
| **+10¢** | 71856 | 57343 | 14513 (307) | 0 | $-24845.47 | -5.5% |
| **+15¢** | 60150 | 44538 | 15612 (391) | 0 | $-22298.57 | -5.9% |
| **+20¢** | 53483 | 37061 | 16422 (482) | 1 | $-20154.95 | -6.0% |
| **+10¢ (15¢ stop)** | 117122 | 116780 | 342 (203) | 0 | $-42234.87 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-23 06:42 | +10 stop | HYPE | DOWN | 0.63 | 0.73 | 0.69 |
| 12-23 06:42 | +5 | HYPE | DOWN | 0.63 | 0.69 | 0.28 |
| 12-23 06:41 | +10 stop | HYPE | UP | 0.60 | 0.34 | -2.93 |
| 12-23 06:39 | +10 stop | HYPE | DOWN | 0.60 | 0.39 | -2.44 |
| 12-23 06:39 | +5 | HYPE | DOWN | 0.60 | 0.65 | 0.17 |
| 12-23 06:38 | +10 stop | HYPE | DOWN | 0.60 | 0.75 | 1.19 |
| 12-23 06:38 | +5 | HYPE | DOWN | 0.60 | 0.75 | 1.19 |
| 12-23 06:31 | +10 stop | HYPE | DOWN | 0.67 | 0.50 | -2.04 |
| 12-23 06:31 | +20 | HYPE | DOWN | 0.67 | open |  |
| 12-23 06:31 | +15 | HYPE | DOWN | 0.67 | 0.86 | 1.65 |
| 12-23 06:31 | +10 | HYPE | DOWN | 0.67 | 0.86 | 1.65 |
| 12-23 06:31 | +5 | HYPE | DOWN | 0.67 | 0.74 | 0.40 |
| 12-23 06:26 | +10 stop | ZEC | DOWN | 0.68 | 0.52 | -1.94 |
| 12-23 06:26 | +20 | ZEC | DOWN | 0.68 | yes | -6.96 |
| 12-23 06:26 | +15 | ZEC | DOWN | 0.69 | yes | -7.05 |
| 12-23 06:26 | +10 | ZEC | DOWN | 0.69 | 0.79 | 0.73 |
| 12-23 06:26 | +5 | ZEC | DOWN | 0.69 | 0.79 | 0.73 |
| 12-23 06:24 | +10 stop | NEAR | UP | 0.65 | 0.76 | 0.81 |
| 12-23 06:22 | +10 stop | DOGE | UP | 0.56 | 0.66 | 0.66 |
| 12-23 06:22 | +5 | DOGE | UP | 0.58 | 0.66 | 0.46 |
| 12-23 06:22 | +10 stop | ZEC | UP | 0.50 | 0.66 | 1.26 |
| 12-23 06:21 | +5 | DOGE | UP | 0.56 | 0.63 | 0.35 |
| 12-23 06:20 | +10 stop | NEAR | UP | 0.56 | 0.68 | 0.86 |
| 12-23 06:19 | +10 stop | DOGE | UP | 0.51 | 0.63 | 0.85 |
| 12-23 06:19 | +5 | DOGE | UP | 0.51 | 0.59 | 0.45 |
| 12-23 06:19 | +10 stop | HYPE | UP | 0.68 | 0.78 | 0.71 |
| 12-23 06:19 | +5 | ZEC | DOWN | 0.58 | 0.85 | 2.43 |
| 12-23 06:18 | +5 | HYPE | DOWN | 0.53 | yes | -5.47 |
| 12-23 06:18 | +5 | DOGE | DOWN | 0.55 | 0.62 | 0.35 |
| 12-23 06:18 | +10 stop | XRP | UP | 0.64 | 0.80 | 1.31 |
| 12-23 06:18 | +10 stop | SOL | UP | 0.54 | 0.66 | 0.86 |
| 12-23 06:18 | +10 stop | ETH | UP | 0.56 | 0.67 | 0.76 |
| 12-23 06:17 | +10 stop | BNB | UP | 0.71 | 0.85 | 1.16 |
| 12-23 06:17 | +20 | BNB | UP | 0.71 | 0.92 | 1.87 |
| 12-23 06:17 | +15 | BNB | UP | 0.71 | 0.87 | 1.37 |
| 12-23 06:17 | +10 | BNB | UP | 0.71 | 0.85 | 1.16 |
| 12-23 06:17 | +5 | BNB | UP | 0.71 | 0.76 | 0.22 |
| 12-23 06:17 | +10 stop | BTC | UP | 0.67 | 0.77 | 0.71 |
| 12-23 06:17 | +5 | ZEC | DOWN | 0.67 | 0.72 | 0.19 |
| 12-23 06:17 | +5 | DOGE | DOWN | 0.55 | 0.60 | 0.15 |

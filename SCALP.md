# Range-Scalp Bot

*Updated Wed Dec 16 06:25 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 87040 | 75902 | 11138 (218) | 0 | $-23606.91 | -4.3% |
| **+10¢** | 64609 | 51582 | 13027 (272) | 1 | $-22241.74 | -5.5% |
| **+15¢** | 54084 | 40059 | 14025 (346) | 2 | $-20089.50 | -5.9% |
| **+20¢** | 48134 | 33382 | 14752 (426) | 3 | $-18143.68 | -6.0% |
| **+10¢ (15¢ stop)** | 105474 | 105182 | 292 (177) | 1 | $-38572.77 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-16 06:24 | +10 stop | HYPE | DOWN | 0.55 | open |  |
| 12-16 06:24 | +10 | HYPE | DOWN | 0.55 | open |  |
| 12-16 06:24 | +5 | HYPE | DOWN | 0.56 | 0.61 | 0.15 |
| 12-16 06:23 | +10 stop | ZEC | UP | 0.50 | 0.62 | 0.85 |
| 12-16 06:23 | +10 | ZEC | UP | 0.52 | 0.62 | 0.65 |
| 12-16 06:23 | +5 | ZEC | UP | 0.51 | 0.62 | 0.75 |
| 12-16 06:23 | +5 | HYPE | UP | 0.52 | 0.68 | 1.26 |
| 12-16 06:22 | +10 stop | HYPE | UP | 0.66 | 0.49 | -2.02 |
| 12-16 06:22 | +10 stop | HYPE | DOWN | 0.56 | 0.37 | -2.22 |
| 12-16 06:20 | +5 | HYPE | UP | 0.59 | 0.67 | 0.47 |
| 12-16 06:19 | +10 stop | HYPE | UP | 0.59 | 0.43 | -1.95 |
| 12-16 06:19 | +10 stop | ETH | DOWN | 0.63 | 0.73 | 0.69 |
| 12-16 06:19 | +10 | ETH | DOWN | 0.63 | 0.73 | 0.69 |
| 12-16 06:19 | +5 | ETH | DOWN | 0.63 | 0.68 | 0.17 |
| 12-16 06:18 | +10 stop | ZEC | DOWN | 0.51 | 0.31 | -2.37 |
| 12-16 06:17 | +10 stop | HYPE | DOWN | 0.57 | 0.79 | 1.90 |
| 12-16 06:17 | +5 | SOL | DOWN | 0.70 | 0.83 | 1.05 |
| 12-16 06:16 | +10 stop | NEAR | DOWN | 0.71 | 0.81 | 0.74 |
| 12-16 06:16 | +20 | NEAR | DOWN | 0.71 | open |  |
| 12-16 06:16 | +15 | NEAR | DOWN | 0.71 | 0.86 | 1.26 |
| 12-16 06:16 | +10 | NEAR | DOWN | 0.71 | 0.81 | 0.74 |
| 12-16 06:16 | +5 | NEAR | DOWN | 0.71 | 0.80 | 0.63 |
| 12-16 06:16 | +10 stop | ETH | DOWN | 0.64 | 0.76 | 0.90 |
| 12-16 06:16 | +20 | ETH | DOWN | 0.64 | 0.87 | 2.05 |
| 12-16 06:16 | +15 | ETH | DOWN | 0.64 | 0.81 | 1.42 |
| 12-16 06:16 | +10 | ETH | DOWN | 0.64 | 0.76 | 0.90 |
| 12-16 06:16 | +5 | ETH | DOWN | 0.64 | 0.69 | 0.18 |
| 12-16 06:16 | +10 stop | XRP | DOWN | 0.63 | 0.77 | 1.10 |
| 12-16 06:16 | +20 | XRP | DOWN | 0.63 | 0.83 | 1.73 |
| 12-16 06:16 | +15 | XRP | DOWN | 0.63 | 0.80 | 1.41 |
| 12-16 06:16 | +10 | XRP | DOWN | 0.63 | 0.77 | 1.10 |
| 12-16 06:16 | +5 | XRP | DOWN | 0.63 | 0.77 | 1.10 |
| 12-16 06:16 | +10 stop | BTC | DOWN | 0.63 | 0.73 | 0.69 |
| 12-16 06:16 | +20 | BTC | DOWN | 0.63 | 0.84 | 1.83 |
| 12-16 06:16 | +15 | BTC | DOWN | 0.64 | 0.80 | 1.31 |
| 12-16 06:16 | +10 | BTC | DOWN | 0.64 | 0.80 | 1.31 |
| 12-16 06:16 | +5 | BTC | DOWN | 0.63 | 0.73 | 0.69 |
| 12-16 06:16 | +10 stop | BNB | DOWN | 0.64 | 0.76 | 0.94 |
| 12-16 06:16 | +20 | BNB | DOWN | 0.64 | 0.87 | 2.09 |
| 12-16 06:16 | +15 | BNB | DOWN | 0.64 | 0.87 | 2.09 |

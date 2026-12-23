# Range-Scalp Bot

*Updated Wed Dec 23 14:40 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 97453 | 85013 | 12440 (251) | 0 | $-26234.91 | -4.3% |
| **+10¢** | 72133 | 57574 | 14559 (307) | 1 | $-24889.46 | -5.5% |
| **+15¢** | 60390 | 44732 | 15658 (391) | 1 | $-22277.22 | -5.9% |
| **+20¢** | 53697 | 37227 | 16470 (483) | 1 | $-20086.18 | -6.0% |
| **+10¢ (15¢ stop)** | 117545 | 117203 | 342 (203) | 0 | $-42322.33 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-23 14:33 | +10 stop | HYPE | DOWN | 0.62 | 0.75 | 0.99 |
| 12-23 14:33 | +10 stop | NEAR | DOWN | 0.61 | 0.75 | 1.09 |
| 12-23 14:33 | +5 | ZEC | UP | 0.46 | 0.63 | 1.35 |
| 12-23 14:32 | +10 stop | BTC | DOWN | 0.70 | 0.80 | 0.73 |
| 12-23 14:32 | +20 | BTC | DOWN | 0.70 | 0.91 | 1.86 |
| 12-23 14:32 | +15 | BTC | DOWN | 0.70 | 0.86 | 1.36 |
| 12-23 14:32 | +10 | BTC | DOWN | 0.71 | 0.82 | 0.84 |
| 12-23 14:32 | +5 | BTC | DOWN | 0.71 | 0.80 | 0.63 |
| 12-23 14:32 | +10 stop | ETH | DOWN | 0.64 | 0.80 | 1.31 |
| 12-23 14:32 | +20 | ETH | DOWN | 0.64 | 0.86 | 1.94 |
| 12-23 14:32 | +15 | ETH | DOWN | 0.64 | 0.80 | 1.31 |
| 12-23 14:32 | +10 | ETH | DOWN | 0.64 | 0.80 | 1.31 |
| 12-23 14:32 | +5 | ETH | DOWN | 0.64 | 0.70 | 0.28 |
| 12-23 14:32 | +10 stop | SOL | DOWN | 0.68 | 0.83 | 1.24 |
| 12-23 14:32 | +20 | SOL | DOWN | 0.68 | 0.88 | 1.76 |
| 12-23 14:32 | +15 | SOL | DOWN | 0.68 | 0.83 | 1.24 |
| 12-23 14:32 | +10 | SOL | DOWN | 0.68 | 0.83 | 1.24 |
| 12-23 14:32 | +5 | SOL | DOWN | 0.68 | 0.73 | 0.20 |
| 12-23 14:32 | +10 stop | ZEC | UP | 0.63 | 0.47 | -1.95 |
| 12-23 14:32 | +20 | ZEC | UP | 0.63 | open |  |
| 12-23 14:32 | +15 | ZEC | UP | 0.64 | open |  |
| 12-23 14:32 | +10 | ZEC | UP | 0.64 | open |  |
| 12-23 14:32 | +5 | ZEC | UP | 0.64 | 0.69 | 0.18 |
| 12-23 14:32 | +10 stop | BNB | DOWN | 0.65 | 0.80 | 1.22 |
| 12-23 14:32 | +20 | BNB | DOWN | 0.65 | 0.86 | 1.85 |
| 12-23 14:32 | +15 | BNB | DOWN | 0.65 | 0.80 | 1.22 |
| 12-23 14:32 | +10 | BNB | DOWN | 0.65 | 0.80 | 1.22 |
| 12-23 14:32 | +5 | BNB | DOWN | 0.65 | 0.70 | 0.19 |
| 12-23 14:31 | +10 stop | NEAR | DOWN | 0.67 | 0.52 | -1.84 |
| 12-23 14:31 | +20 | NEAR | DOWN | 0.67 | 0.93 | 2.39 |
| 12-23 14:31 | +15 | NEAR | DOWN | 0.67 | 0.83 | 1.34 |
| 12-23 14:31 | +10 | NEAR | DOWN | 0.67 | 0.83 | 1.34 |
| 12-23 14:31 | +5 | NEAR | DOWN | 0.68 | 0.75 | 0.41 |
| 12-23 14:31 | +10 stop | DOGE | DOWN | 0.68 | 0.78 | 0.71 |
| 12-23 14:31 | +20 | DOGE | DOWN | 0.67 | 0.92 | 2.32 |
| 12-23 14:31 | +15 | DOGE | DOWN | 0.68 | 0.85 | 1.46 |
| 12-23 14:31 | +10 | DOGE | DOWN | 0.67 | 0.78 | 0.81 |
| 12-23 14:31 | +5 | DOGE | DOWN | 0.67 | 0.78 | 0.81 |
| 12-23 14:31 | +10 stop | HYPE | DOWN | 0.62 | 0.44 | -2.15 |
| 12-23 14:31 | +20 | HYPE | DOWN | 0.62 | 0.82 | 1.72 |

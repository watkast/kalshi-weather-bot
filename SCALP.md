# Range-Scalp Bot

*Updated Sun Dec 27 10:44 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 103025 | 89917 | 13108 (270) | 3 | $-27390.56 | -4.2% |
| **+10¢** | 76146 | 60774 | 15372 (329) | 4 | $-26200.77 | -5.5% |
| **+15¢** | 63687 | 47172 | 16515 (413) | 5 | $-23403.90 | -5.9% |
| **+20¢** | 56657 | 39275 | 17382 (513) | 5 | $-21091.28 | -5.9% |
| **+10¢ (15¢ stop)** | 123968 | 123602 | 366 (219) | 0 | $-44093.73 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-27 10:43 | +10 stop | HYPE | DOWN | 0.32 | 0.61 | 2.57 |
| 12-27 10:43 | +20 | HYPE | DOWN | 0.32 | 0.61 | 2.57 |
| 12-27 10:43 | +15 | HYPE | DOWN | 0.31 | 0.61 | 2.68 |
| 12-27 10:43 | +10 | HYPE | DOWN | 0.31 | 0.61 | 2.68 |
| 12-27 10:43 | +5 | HYPE | DOWN | 0.32 | 0.61 | 2.59 |
| 12-27 10:41 | +10 stop | HYPE | UP | 0.56 | 0.15 | -4.37 |
| 12-27 10:41 | +10 stop | NEAR | UP | 0.69 | 0.48 | -2.43 |
| 12-27 10:40 | +10 stop | SOL | DOWN | 0.64 | 0.94 | 2.77 |
| 12-27 10:40 | +10 stop | ETH | DOWN | 0.64 | 0.92 | 2.63 |
| 12-27 10:40 | +10 stop | HYPE | DOWN | 0.62 | 0.45 | -2.03 |
| 12-27 10:40 | +20 | HYPE | DOWN | 0.62 | 0.84 | 1.95 |
| 12-27 10:40 | +15 | HYPE | DOWN | 0.62 | 0.84 | 1.95 |
| 12-27 10:40 | +10 | HYPE | DOWN | 0.62 | 0.84 | 1.95 |
| 12-27 10:40 | +5 | HYPE | DOWN | 0.62 | 0.84 | 1.95 |
| 12-27 10:39 | +10 stop | NEAR | DOWN | 0.56 | 0.41 | -1.85 |
| 12-27 10:38 | +10 stop | ETH | DOWN | 0.60 | 0.70 | 0.68 |
| 12-27 10:38 | +10 stop | SOL | DOWN | 0.63 | 0.73 | 0.69 |
| 12-27 10:38 | +10 stop | DOGE | UP | 0.50 | 0.61 | 0.75 |
| 12-27 10:38 | +10 stop | NEAR | UP | 0.46 | 0.31 | -1.83 |
| 12-27 10:37 | +10 stop | BNB | DOWN | 0.70 | 0.86 | 1.36 |
| 12-27 10:37 | +5 | BTC | DOWN | 0.67 | 0.75 | 0.50 |
| 12-27 10:37 | +10 stop | HYPE | DOWN | 0.64 | 0.74 | 0.69 |
| 12-27 10:37 | +15 | HYPE | DOWN | 0.64 | 0.79 | 1.21 |
| 12-27 10:37 | +10 | HYPE | DOWN | 0.64 | 0.74 | 0.69 |
| 12-27 10:37 | +5 | HYPE | DOWN | 0.64 | 0.72 | 0.48 |
| 12-27 10:37 | +10 stop | NEAR | DOWN | 0.60 | 0.43 | -2.05 |
| 12-27 10:36 | +10 stop | ETH | DOWN | 0.67 | 0.52 | -1.84 |
| 12-27 10:36 | +15 | ETH | DOWN | 0.67 | 0.92 | 2.32 |
| 12-27 10:36 | +10 | ETH | DOWN | 0.67 | 0.92 | 2.32 |
| 12-27 10:36 | +5 | ETH | DOWN | 0.67 | 0.92 | 2.32 |
| 12-27 10:36 | +10 stop | XRP | DOWN | 0.61 | 0.74 | 0.99 |
| 12-27 10:35 | +10 stop | SOL | DOWN | 0.68 | 0.53 | -1.84 |
| 12-27 10:35 | +10 stop | DOGE | DOWN | 0.61 | 0.43 | -2.15 |
| 12-27 10:35 | +10 | DOGE | DOWN | 0.61 | 0.84 | 2.03 |
| 12-27 10:35 | +5 | DOGE | DOWN | 0.61 | 0.84 | 2.03 |
| 12-27 10:35 | +5 | ETH | DOWN | 0.62 | 0.68 | 0.27 |
| 12-27 10:34 | +10 stop | BTC | DOWN | 0.64 | 0.75 | 0.79 |
| 12-27 10:34 | +5 | BTC | DOWN | 0.65 | 0.70 | 0.19 |
| 12-27 10:34 | +5 | SOL | UP | 0.61 | open |  |
| 12-27 10:34 | +5 | XRP | UP | 0.62 | open |  |

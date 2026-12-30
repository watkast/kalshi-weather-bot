# Range-Scalp Bot

*Updated Wed Dec 30 17:32 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 107173 | 93510 | 13663 (282) | 3 | $-28720.91 | -4.3% |
| **+10¢** | 79225 | 63206 | 16019 (351) | 3 | $-27369.72 | -5.5% |
| **+15¢** | 66255 | 49037 | 17218 (441) | 3 | $-24525.88 | -5.9% |
| **+20¢** | 58962 | 40857 | 18105 (543) | 3 | $-22009.48 | -6.0% |
| **+10¢ (15¢ stop)** | 128884 | 128497 | 387 (232) | 3 | $-45604.03 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-30 17:31 | +10 stop | BTC | DOWN | 0.58 | open |  |
| 12-30 17:31 | +20 | BTC | DOWN | 0.58 | open |  |
| 12-30 17:31 | +15 | BTC | DOWN | 0.58 | open |  |
| 12-30 17:31 | +10 | BTC | DOWN | 0.57 | open |  |
| 12-30 17:31 | +5 | BTC | DOWN | 0.57 | open |  |
| 12-30 17:31 | +5 | ETH | DOWN | 0.55 | open |  |
| 12-30 17:31 | +10 stop | ZEC | DOWN | 0.58 | open |  |
| 12-30 17:31 | +20 | ZEC | DOWN | 0.58 | open |  |
| 12-30 17:31 | +15 | ZEC | DOWN | 0.58 | open |  |
| 12-30 17:31 | +10 | ZEC | DOWN | 0.58 | open |  |
| 12-30 17:31 | +5 | ZEC | DOWN | 0.58 | open |  |
| 12-30 17:30 | +10 stop | ETH | UP | 0.50 | open |  |
| 12-30 17:30 | +20 | ETH | UP | 0.50 | open |  |
| 12-30 17:30 | +15 | ETH | UP | 0.50 | open |  |
| 12-30 17:30 | +10 | ETH | UP | 0.50 | open |  |
| 12-30 17:30 | +5 | ETH | UP | 0.50 | 0.59 | 0.55 |
| 12-30 17:28 | +10 stop | XRP | UP | 0.45 | 0.12 | -3.56 |
| 12-30 17:27 | +10 stop | NEAR | DOWN | 0.65 | 0.78 | 1.01 |
| 12-30 17:27 | +10 stop | NEAR | UP | 0.54 | 0.39 | -1.85 |
| 12-30 17:27 | +10 | NEAR | UP | 0.54 | no | -5.58 |
| 12-30 17:27 | +5 | NEAR | UP | 0.55 | no | -5.68 |
| 12-30 17:26 | +10 stop | DOGE | DOWN | 0.63 | 0.31 | -3.52 |
| 12-30 17:25 | +10 stop | NEAR | DOWN | 0.70 | 0.40 | -3.32 |
| 12-30 17:24 | +10 stop | ZEC | UP | 0.69 | 0.84 | 1.25 |
| 12-30 17:24 | +20 | ZEC | UP | 0.69 | 0.90 | 1.89 |
| 12-30 17:24 | +15 | ZEC | UP | 0.70 | 0.87 | 1.47 |
| 12-30 17:24 | +10 | ZEC | UP | 0.67 | 0.84 | 1.44 |
| 12-30 17:24 | +5 | ZEC | UP | 0.66 | 0.84 | 1.54 |
| 12-30 17:24 | +10 stop | DOGE | DOWN | 0.70 | 0.81 | 0.84 |
| 12-30 17:23 | +10 stop | NEAR | UP | 0.64 | 0.41 | -2.64 |
| 12-30 17:22 | +10 stop | ZEC | UP | 0.67 | 0.78 | 0.81 |
| 12-30 17:22 | +5 | ZEC | UP | 0.67 | 0.78 | 0.81 |
| 12-30 17:22 | +10 stop | NEAR | UP | 0.53 | 0.71 | 1.47 |
| 12-30 17:22 | +10 stop | SOL | DOWN | 0.66 | 0.77 | 0.81 |
| 12-30 17:21 | +5 | HYPE | UP | 0.63 | 0.68 | 0.17 |
| 12-30 17:18 | +10 stop | DOGE | DOWN | 0.70 | 0.53 | -2.03 |
| 12-30 17:18 | +5 | NEAR | DOWN | 0.59 | 0.65 | 0.27 |
| 12-30 17:18 | +10 stop | SOL | DOWN | 0.65 | 0.79 | 1.12 |
| 12-30 17:18 | +10 stop | XRP | DOWN | 0.65 | 0.79 | 1.12 |
| 12-30 17:18 | +10 stop | BTC | DOWN | 0.63 | 0.73 | 0.69 |

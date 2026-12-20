# Range-Scalp Bot

*Updated Sun Dec 20 22:50 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 93888 | 81898 | 11990 (246) | 2 | $-25191.34 | -4.3% |
| **+10¢** | 69584 | 55547 | 14037 (303) | 2 | $-23873.61 | -5.5% |
| **+15¢** | 58235 | 43140 | 15095 (385) | 2 | $-21378.23 | -5.9% |
| **+20¢** | 51792 | 35923 | 15869 (470) | 2 | $-19253.93 | -5.9% |
| **+10¢ (15¢ stop)** | 113461 | 113133 | 328 (198) | 1 | $-41099.96 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-20 22:49 | +10 stop | NEAR | DOWN | 0.63 | open |  |
| 12-20 22:49 | +20 | NEAR | DOWN | 0.63 | open |  |
| 12-20 22:49 | +15 | NEAR | DOWN | 0.63 | open |  |
| 12-20 22:49 | +10 | NEAR | DOWN | 0.62 | open |  |
| 12-20 22:49 | +5 | NEAR | DOWN | 0.64 | open |  |
| 12-20 22:47 | +10 stop | ZEC | UP | 0.34 | 0.56 | 1.86 |
| 12-20 22:47 | +20 | ZEC | UP | 0.34 | 0.56 | 1.86 |
| 12-20 22:47 | +15 | ZEC | UP | 0.36 | 0.56 | 1.65 |
| 12-20 22:47 | +10 | ZEC | UP | 0.37 | 0.56 | 1.55 |
| 12-20 22:47 | +5 | ZEC | UP | 0.41 | 0.56 | 1.15 |
| 12-20 22:47 | +10 stop | SOL | UP | 0.37 | 0.57 | 1.65 |
| 12-20 22:47 | +20 | SOL | UP | 0.37 | 0.57 | 1.65 |
| 12-20 22:47 | +15 | SOL | UP | 0.37 | 0.57 | 1.65 |
| 12-20 22:47 | +10 | SOL | UP | 0.37 | 0.57 | 1.65 |
| 12-20 22:47 | +5 | SOL | UP | 0.37 | 0.57 | 1.65 |
| 12-20 22:46 | +10 stop | BTC | UP | 0.59 | 0.34 | -2.83 |
| 12-20 22:46 | +20 | BTC | UP | 0.59 | open |  |
| 12-20 22:46 | +15 | BTC | UP | 0.59 | open |  |
| 12-20 22:46 | +10 | BTC | UP | 0.59 | open |  |
| 12-20 22:46 | +5 | BTC | UP | 0.59 | open |  |
| 12-20 22:46 | +10 stop | DOGE | DOWN | 0.63 | 0.73 | 0.69 |
| 12-20 22:46 | +20 | DOGE | DOWN | 0.63 | 0.90 | 2.46 |
| 12-20 22:46 | +15 | DOGE | DOWN | 0.63 | 0.90 | 2.46 |
| 12-20 22:46 | +10 | DOGE | DOWN | 0.63 | 0.73 | 0.69 |
| 12-20 22:46 | +5 | DOGE | DOWN | 0.63 | 0.73 | 0.69 |
| 12-20 22:46 | +10 stop | NEAR | DOWN | 0.60 | 0.80 | 1.71 |
| 12-20 22:46 | +20 | NEAR | DOWN | 0.60 | 0.80 | 1.71 |
| 12-20 22:46 | +15 | NEAR | DOWN | 0.60 | 0.80 | 1.71 |
| 12-20 22:46 | +10 | NEAR | DOWN | 0.60 | 0.80 | 1.71 |
| 12-20 22:46 | +5 | NEAR | DOWN | 0.60 | 0.69 | 0.58 |
| 12-20 22:31 | +10 stop | HYPE | DOWN | 0.69 | 0.82 | 1.04 |
| 12-20 22:31 | +20 | HYPE | DOWN | 0.69 | 0.89 | 1.78 |
| 12-20 22:31 | +15 | HYPE | DOWN | 0.69 | 0.88 | 1.67 |
| 12-20 22:31 | +10 | HYPE | DOWN | 0.69 | 0.82 | 1.04 |
| 12-20 22:31 | +5 | HYPE | DOWN | 0.69 | 0.78 | 0.62 |
| 12-20 22:31 | +10 stop | ETH | DOWN | 0.67 | 0.83 | 1.34 |
| 12-20 22:31 | +20 | ETH | DOWN | 0.67 | 0.92 | 2.29 |
| 12-20 22:31 | +15 | ETH | DOWN | 0.67 | 0.83 | 1.34 |
| 12-20 22:31 | +10 | ETH | DOWN | 0.67 | 0.83 | 1.34 |
| 12-20 22:31 | +5 | ETH | DOWN | 0.67 | 0.83 | 1.34 |

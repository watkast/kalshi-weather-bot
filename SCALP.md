# Range-Scalp Bot

*Updated Thu Dec 31 02:50 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 107667 | 93930 | 13737 (283) | 3 | $-28928.16 | -4.3% |
| **+10¢** | 79591 | 63491 | 16100 (352) | 4 | $-27557.93 | -5.5% |
| **+15¢** | 66569 | 49261 | 17308 (443) | 4 | $-24707.83 | -5.9% |
| **+20¢** | 59239 | 41034 | 18205 (545) | 5 | $-22237.50 | -6.0% |
| **+10¢ (15¢ stop)** | 129466 | 129078 | 388 (233) | 3 | $-45775.75 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-31 02:50 | +10 stop | NEAR | UP | 0.58 | open |  |
| 12-31 02:50 | +10 stop | DOGE | UP | 0.64 | open |  |
| 12-31 02:49 | +10 stop | BTC | UP | 0.66 | 0.78 | 0.91 |
| 12-31 02:49 | +10 | BTC | UP | 0.66 | 0.78 | 0.91 |
| 12-31 02:49 | +5 | BTC | UP | 0.66 | 0.72 | 0.29 |
| 12-31 02:49 | +10 stop | DOGE | UP | 0.48 | 0.58 | 0.64 |
| 12-31 02:49 | +10 stop | ZEC | DOWN | 0.66 | open |  |
| 12-31 02:49 | +15 | ZEC | DOWN | 0.65 | open |  |
| 12-31 02:49 | +10 | ZEC | DOWN | 0.65 | open |  |
| 12-31 02:48 | +10 stop | HYPE | UP | 0.63 | 0.73 | 0.69 |
| 12-31 02:48 | +5 | HYPE | UP | 0.61 | 0.71 | 0.69 |
| 12-31 02:47 | +10 | BTC | UP | 0.65 | 0.75 | 0.70 |
| 12-31 02:47 | +5 | BTC | UP | 0.65 | 0.75 | 0.70 |
| 12-31 02:47 | +5 | ZEC | DOWN | 0.71 | open |  |
| 12-31 02:47 | +10 stop | DOGE | UP | 0.61 | 0.72 | 0.78 |
| 12-31 02:47 | +5 | HYPE | UP | 0.59 | 0.65 | 0.27 |
| 12-31 02:46 | +5 | HYPE | UP | 0.54 | 0.60 | 0.25 |
| 12-31 02:46 | +10 stop | NEAR | DOWN | 0.59 | 0.40 | -2.24 |
| 12-31 02:46 | +20 | NEAR | DOWN | 0.59 | open |  |
| 12-31 02:46 | +15 | NEAR | DOWN | 0.59 | open |  |
| 12-31 02:46 | +10 | NEAR | DOWN | 0.59 | open |  |
| 12-31 02:46 | +5 | NEAR | DOWN | 0.59 | open |  |
| 12-31 02:46 | +10 stop | DOGE | DOWN | 0.56 | 0.41 | -1.85 |
| 12-31 02:46 | +20 | DOGE | DOWN | 0.56 | open |  |
| 12-31 02:46 | +15 | DOGE | DOWN | 0.56 | open |  |
| 12-31 02:46 | +10 | DOGE | DOWN | 0.56 | open |  |
| 12-31 02:46 | +5 | DOGE | DOWN | 0.56 | open |  |
| 12-31 02:46 | +5 | ZEC | DOWN | 0.53 | 0.59 | 0.25 |
| 12-31 02:45 | +10 stop | BTC | UP | 0.62 | 0.75 | 0.99 |
| 12-31 02:45 | +20 | BTC | UP | 0.62 | open |  |
| 12-31 02:45 | +15 | BTC | UP | 0.61 | 0.78 | 1.40 |
| 12-31 02:45 | +10 | BTC | UP | 0.61 | 0.71 | 0.68 |
| 12-31 02:45 | +5 | BTC | UP | 0.61 | 0.70 | 0.58 |
| 12-31 02:45 | +10 stop | SOL | UP | 0.62 | 0.74 | 0.89 |
| 12-31 02:45 | +20 | SOL | UP | 0.62 | 0.87 | 2.25 |
| 12-31 02:45 | +15 | SOL | UP | 0.62 | 0.80 | 1.51 |
| 12-31 02:45 | +10 | SOL | UP | 0.62 | 0.74 | 0.89 |
| 12-31 02:45 | +5 | SOL | UP | 0.62 | 0.68 | 0.27 |
| 12-31 02:45 | +10 stop | ETH | UP | 0.63 | 0.79 | 1.31 |
| 12-31 02:45 | +20 | ETH | UP | 0.63 | 0.83 | 1.73 |

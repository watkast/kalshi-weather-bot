# Range-Scalp Bot

*Updated Thu Dec 31 02:40 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 107639 | 93906 | 13733 (283) | 7 | $-28921.01 | -4.3% |
| **+10¢** | 79574 | 63479 | 16095 (352) | 9 | $-27542.95 | -5.5% |
| **+15¢** | 66554 | 49251 | 17303 (443) | 9 | $-24693.30 | -5.9% |
| **+20¢** | 59227 | 41028 | 18199 (545) | 9 | $-22213.83 | -6.0% |
| **+10¢ (15¢ stop)** | 129442 | 129054 | 388 (233) | 2 | $-45773.74 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-31 02:39 | +10 stop | BNB | UP | 0.68 | open |  |
| 12-31 02:39 | +10 stop | SOL | DOWN | 0.53 | open |  |
| 12-31 02:38 | +5 | NEAR | DOWN | 0.51 | 0.61 | 0.66 |
| 12-31 02:38 | +10 stop | BNB | DOWN | 0.63 | 0.46 | -2.05 |
| 12-31 02:37 | +5 | NEAR | DOWN | 0.57 | 0.62 | 0.15 |
| 12-31 02:36 | +10 stop | NEAR | DOWN | 0.69 | 0.53 | -1.93 |
| 12-31 02:35 | +10 stop | BNB | DOWN | 0.63 | 0.76 | 1.00 |
| 12-31 02:35 | +10 stop | XRP | DOWN | 0.70 | 0.81 | 0.84 |
| 12-31 02:35 | +10 stop | HYPE | DOWN | 0.70 | 0.46 | -2.72 |
| 12-31 02:35 | +10 stop | NEAR | DOWN | 0.62 | 0.41 | -2.44 |
| 12-31 02:35 | +20 | NEAR | DOWN | 0.62 | open |  |
| 12-31 02:35 | +15 | NEAR | DOWN | 0.62 | open |  |
| 12-31 02:35 | +10 | NEAR | DOWN | 0.62 | open |  |
| 12-31 02:35 | +5 | NEAR | DOWN | 0.62 | 0.67 | 0.17 |
| 12-31 02:34 | +10 stop | DOGE | DOWN | 0.59 | 0.73 | 1.09 |
| 12-31 02:34 | +5 | DOGE | DOWN | 0.58 | 0.68 | 0.66 |
| 12-31 02:33 | +10 stop | BNB | UP | 0.59 | 0.41 | -2.14 |
| 12-31 02:33 | +10 | BNB | UP | 0.59 | open |  |
| 12-31 02:33 | +5 | BNB | UP | 0.59 | open |  |
| 12-31 02:33 | +5 | DOGE | UP | 0.55 | 0.61 | 0.25 |
| 12-31 02:33 | +5 | SOL | UP | 0.53 | open |  |
| 12-31 02:33 | +5 | ETH | UP | 0.64 | open |  |
| 12-31 02:32 | +10 stop | ZEC | UP | 0.63 | 0.48 | -1.85 |
| 12-31 02:32 | +20 | ZEC | UP | 0.63 | open |  |
| 12-31 02:32 | +15 | ZEC | UP | 0.63 | open |  |
| 12-31 02:32 | +10 | ZEC | UP | 0.63 | open |  |
| 12-31 02:32 | +5 | ZEC | UP | 0.63 | open |  |
| 12-31 02:32 | +5 | BNB | UP | 0.58 | 0.66 | 0.46 |
| 12-31 02:32 | +5 | XRP | UP | 0.68 | open |  |
| 12-31 02:31 | +10 stop | BTC | UP | 0.54 | 0.33 | -2.44 |
| 12-31 02:31 | +20 | BTC | UP | 0.54 | open |  |
| 12-31 02:31 | +15 | BTC | UP | 0.55 | open |  |
| 12-31 02:31 | +10 | BTC | UP | 0.55 | open |  |
| 12-31 02:31 | +5 | BTC | UP | 0.55 | open |  |
| 12-31 02:31 | +10 stop | ETH | UP | 0.56 | 0.36 | -2.35 |
| 12-31 02:31 | +20 | ETH | UP | 0.56 | open |  |
| 12-31 02:31 | +15 | ETH | UP | 0.56 | open |  |
| 12-31 02:31 | +10 | ETH | UP | 0.56 | open |  |
| 12-31 02:31 | +5 | ETH | UP | 0.56 | 0.62 | 0.25 |
| 12-31 02:31 | +10 stop | HYPE | UP | 0.58 | 0.34 | -2.74 |

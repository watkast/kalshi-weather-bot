# Range-Scalp Bot

*Updated Fri Dec 11 09:40 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 84436 | 73647 | 10789 (208) | 7 | $-22843.54 | -4.3% |
| **+10¢** | 62692 | 50059 | 12633 (261) | 7 | $-21612.86 | -5.5% |
| **+15¢** | 52477 | 38869 | 13608 (327) | 7 | $-19618.53 | -6.0% |
| **+20¢** | 46700 | 32390 | 14310 (404) | 8 | $-17713.82 | -6.0% |
| **+10¢ (15¢ stop)** | 102451 | 102174 | 277 (168) | 5 | $-37754.54 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-11 09:40 | +10 stop | BTC | UP | 0.63 | open |  |
| 12-11 09:40 | +10 | BTC | UP | 0.62 | open |  |
| 12-11 09:40 | +5 | BTC | UP | 0.62 | open |  |
| 12-11 09:39 | +10 stop | DOGE | DOWN | 0.62 | open |  |
| 12-11 09:39 | +10 stop | ETH | DOWN | 0.59 | open |  |
| 12-11 09:39 | +5 | SOL | DOWN | 0.70 | open |  |
| 12-11 09:39 | +10 stop | SOL | DOWN | 0.69 | open |  |
| 12-11 09:39 | +10 | BTC | UP | 0.64 | 0.75 | 0.79 |
| 12-11 09:39 | +5 | BTC | UP | 0.63 | 0.75 | 0.89 |
| 12-11 09:39 | +10 stop | DOGE | DOWN | 0.51 | 0.65 | 1.06 |
| 12-11 09:38 | +10 stop | XRP | UP | 0.68 | open |  |
| 12-11 09:38 | +10 stop | BTC | UP | 0.69 | 0.52 | -2.03 |
| 12-11 09:38 | +15 | BTC | UP | 0.71 | open |  |
| 12-11 09:38 | +10 stop | ETH | UP | 0.47 | 0.60 | 0.96 |
| 12-11 09:38 | +10 | ETH | UP | 0.67 | open |  |
| 12-11 09:37 | +10 stop | SOL | UP | 0.67 | 0.49 | -2.14 |
| 12-11 09:37 | +10 stop | DOGE | UP | 0.58 | 0.42 | -1.96 |
| 12-11 09:37 | +15 | DOGE | UP | 0.58 | open |  |
| 12-11 09:37 | +10 | DOGE | UP | 0.58 | open |  |
| 12-11 09:37 | +5 | ETH | UP | 0.68 | open |  |
| 12-11 09:36 | +5 | ETH | UP | 0.55 | 0.60 | 0.15 |
| 12-11 09:36 | +10 stop | HYPE | UP | 0.67 | 0.78 | 0.81 |
| 12-11 09:36 | +5 | BTC | UP | 0.56 | 0.63 | 0.35 |
| 12-11 09:36 | +10 stop | SOL | UP | 0.51 | 0.67 | 1.26 |
| 12-11 09:36 | +10 stop | NEAR | DOWN | 0.68 | 0.53 | -1.84 |
| 12-11 09:36 | +15 | NEAR | DOWN | 0.68 | 0.84 | 1.34 |
| 12-11 09:36 | +10 | NEAR | DOWN | 0.68 | 0.81 | 1.03 |
| 12-11 09:36 | +5 | NEAR | DOWN | 0.68 | 0.81 | 1.03 |
| 12-11 09:36 | +10 stop | ETH | UP | 0.59 | 0.69 | 0.68 |
| 12-11 09:36 | +10 stop | BTC | UP | 0.60 | 0.72 | 0.88 |
| 12-11 09:35 | +10 stop | XRP | DOWN | 0.54 | 0.25 | -3.22 |
| 12-11 09:35 | +10 | XRP | DOWN | 0.54 | open |  |
| 12-11 09:34 | +5 | SOL | DOWN | 0.53 | 0.58 | 0.14 |
| 12-11 09:34 | +5 | DOGE | DOWN | 0.69 | open |  |
| 12-11 09:34 | +10 stop | ZEC | UP | 0.61 | 0.72 | 0.78 |
| 12-11 09:34 | +5 | HYPE | DOWN | 0.67 | open |  |
| 12-11 09:34 | +10 stop | BTC | DOWN | 0.58 | 0.42 | -1.96 |
| 12-11 09:33 | +10 stop | ZEC | DOWN | 0.41 | 0.56 | 1.15 |
| 12-11 09:32 | +10 stop | ETH | DOWN | 0.65 | 0.44 | -2.44 |
| 12-11 09:32 | +5 | SOL | DOWN | 0.64 | 0.70 | 0.28 |

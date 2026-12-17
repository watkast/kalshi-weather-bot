# Range-Scalp Bot

*Updated Thu Dec 17 18:09 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 88672 | 77332 | 11340 (229) | 6 | $-23935.71 | -4.3% |
| **+10¢** | 65784 | 52529 | 13255 (284) | 7 | $-22498.88 | -5.4% |
| **+15¢** | 55068 | 40804 | 14264 (361) | 7 | $-20213.03 | -5.9% |
| **+20¢** | 49010 | 34009 | 15001 (442) | 7 | $-18203.63 | -5.9% |
| **+10¢ (15¢ stop)** | 107350 | 107046 | 304 (185) | 4 | $-39081.44 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-17 18:09 | +10 stop | NEAR | DOWN | 0.65 | open |  |
| 12-17 18:08 | +10 stop | BNB | UP | 0.57 | open |  |
| 12-17 18:08 | +10 stop | XRP | DOWN | 0.56 | 0.68 | 0.86 |
| 12-17 18:07 | +10 stop | ZEC | UP | 0.55 | open |  |
| 12-17 18:07 | +20 | ZEC | UP | 0.55 | open |  |
| 12-17 18:07 | +5 | ZEC | UP | 0.53 | open |  |
| 12-17 18:07 | +10 stop | BTC | UP | 0.65 | open |  |
| 12-17 18:07 | +5 | BTC | UP | 0.65 | 0.70 | 0.19 |
| 12-17 18:06 | +10 stop | BTC | DOWN | 0.56 | 0.40 | -1.95 |
| 12-17 18:06 | +10 stop | SOL | DOWN | 0.60 | 0.73 | 0.99 |
| 12-17 18:05 | +10 stop | DOGE | DOWN | 0.61 | 0.77 | 1.30 |
| 12-17 18:05 | +10 stop | XRP | UP | 0.65 | 0.48 | -2.04 |
| 12-17 18:05 | +20 | XRP | UP | 0.65 | open |  |
| 12-17 18:05 | +15 | XRP | UP | 0.65 | open |  |
| 12-17 18:05 | +10 | XRP | UP | 0.65 | open |  |
| 12-17 18:05 | +5 | XRP | UP | 0.65 | open |  |
| 12-17 18:05 | +10 stop | BNB | DOWN | 0.70 | 0.52 | -2.13 |
| 12-17 18:05 | +10 stop | HYPE | DOWN | 0.68 | 0.79 | 0.82 |
| 12-17 18:05 | +5 | ETH | DOWN | 0.62 | 0.73 | 0.79 |
| 12-17 18:04 | +10 stop | NEAR | DOWN | 0.68 | 0.86 | 1.55 |
| 12-17 18:04 | +5 | SOL | UP | 0.70 | open |  |
| 12-17 18:03 | +15 | ZEC | UP | 0.65 | open |  |
| 12-17 18:03 | +10 stop | HYPE | UP | 0.52 | 0.36 | -1.95 |
| 12-17 18:03 | +10 stop | ZEC | UP | 0.70 | 0.52 | -2.13 |
| 12-17 18:03 | +10 | ZEC | UP | 0.70 | open |  |
| 12-17 18:02 | +10 stop | BTC | UP | 0.53 | 0.36 | -2.05 |
| 12-17 18:02 | +20 | BTC | UP | 0.53 | 0.73 | 1.68 |
| 12-17 18:02 | +15 | BTC | UP | 0.53 | 0.70 | 1.37 |
| 12-17 18:02 | +10 | BTC | UP | 0.54 | 0.70 | 1.27 |
| 12-17 18:02 | +5 | BTC | UP | 0.54 | 0.59 | 0.15 |
| 12-17 18:02 | +5 | ZEC | UP | 0.68 | 0.73 | 0.24 |
| 12-17 18:02 | +5 | DOGE | UP | 0.61 | open |  |
| 12-17 18:02 | +5 | ETH | UP | 0.50 | 0.55 | 0.14 |
| 12-17 18:01 | +10 stop | ZEC | UP | 0.53 | 0.67 | 1.06 |
| 12-17 18:01 | +20 | ZEC | UP | 0.53 | 0.73 | 1.68 |
| 12-17 18:01 | +15 | ZEC | UP | 0.54 | 0.69 | 1.17 |
| 12-17 18:01 | +10 | ZEC | UP | 0.54 | 0.67 | 0.96 |
| 12-17 18:01 | +5 | ZEC | UP | 0.54 | 0.61 | 0.35 |
| 12-17 18:01 | +10 stop | HYPE | DOWN | 0.65 | 0.48 | -2.04 |
| 12-17 18:01 | +20 | HYPE | DOWN | 0.65 | 0.89 | 2.17 |

# Range-Scalp Bot

*Updated Sat Dec 05 00:10 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 79081 | 68990 | 10091 (177) | 5 | $-21387.08 | -4.3% |
| **+10¢** | 58812 | 47003 | 11809 (223) | 5 | $-20189.77 | -5.5% |
| **+15¢** | 49260 | 36547 | 12713 (284) | 6 | $-18141.19 | -5.9% |
| **+20¢** | 43839 | 30458 | 13381 (357) | 6 | $-16437.29 | -6.0% |
| **+10¢ (15¢ stop)** | 96183 | 95947 | 236 (139) | 0 | $-35664.72 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-05 00:07 | +10 stop | BNB | DOWN | 0.61 | 0.72 | 0.78 |
| 12-05 00:06 | +10 stop | ETH | DOWN | 0.63 | 0.76 | 1.00 |
| 12-05 00:06 | +10 stop | ZEC | DOWN | 0.61 | 0.71 | 0.70 |
| 12-05 00:05 | +10 stop | HYPE | UP | 0.41 | 0.22 | -2.20 |
| 12-05 00:05 | +10 stop | ZEC | DOWN | 0.51 | 0.64 | 0.95 |
| 12-05 00:04 | +10 stop | HYPE | UP | 0.70 | 0.53 | -2.03 |
| 12-05 00:04 | +10 | HYPE | UP | 0.70 | open |  |
| 12-05 00:04 | +5 | HYPE | UP | 0.70 | open |  |
| 12-05 00:04 | +5 | SOL | DOWN | 0.71 | 0.79 | 0.53 |
| 12-05 00:03 | +10 stop | ZEC | UP | 0.59 | 0.41 | -2.14 |
| 12-05 00:02 | +10 stop | ZEC | DOWN | 0.62 | 0.44 | -2.15 |
| 12-05 00:02 | +5 | BNB | UP | 0.55 | open |  |
| 12-05 00:02 | +10 stop | XRP | DOWN | 0.64 | 0.81 | 1.42 |
| 12-05 00:02 | +10 | XRP | DOWN | 0.64 | 0.81 | 1.42 |
| 12-05 00:02 | +5 | XRP | DOWN | 0.64 | 0.73 | 0.59 |
| 12-05 00:02 | +10 stop | HYPE | UP | 0.58 | 0.71 | 0.97 |
| 12-05 00:02 | +20 | HYPE | UP | 0.58 | open |  |
| 12-05 00:02 | +15 | HYPE | UP | 0.58 | open |  |
| 12-05 00:02 | +10 | HYPE | UP | 0.59 | 0.71 | 0.88 |
| 12-05 00:02 | +5 | HYPE | UP | 0.59 | 0.71 | 0.88 |
| 12-05 00:02 | +10 stop | BTC | UP | 0.59 | 0.38 | -2.44 |
| 12-05 00:02 | +20 | BTC | UP | 0.59 | open |  |
| 12-05 00:02 | +15 | BTC | UP | 0.59 | open |  |
| 12-05 00:02 | +10 | BTC | UP | 0.59 | open |  |
| 12-05 00:02 | +5 | BTC | UP | 0.59 | open |  |
| 12-05 00:02 | +5 | BNB | UP | 0.59 | 0.66 | 0.39 |
| 12-05 00:02 | +10 stop | NEAR | DOWN | 0.60 | 0.72 | 0.88 |
| 12-05 00:02 | +20 | NEAR | DOWN | 0.60 | 0.81 | 1.82 |
| 12-05 00:02 | +15 | NEAR | DOWN | 0.61 | 0.78 | 1.42 |
| 12-05 00:02 | +10 | NEAR | DOWN | 0.61 | 0.72 | 0.82 |
| 12-05 00:02 | +5 | NEAR | DOWN | 0.61 | 0.72 | 0.80 |
| 12-05 00:02 | +10 stop | DOGE | DOWN | 0.69 | 0.80 | 0.83 |
| 12-05 00:02 | +20 | DOGE | DOWN | 0.69 | 0.90 | 1.88 |
| 12-05 00:02 | +15 | DOGE | DOWN | 0.69 | 0.84 | 1.25 |
| 12-05 00:02 | +10 | DOGE | DOWN | 0.69 | 0.80 | 0.83 |
| 12-05 00:02 | +5 | DOGE | DOWN | 0.69 | 0.76 | 0.42 |
| 12-05 00:02 | +10 stop | ETH | UP | 0.63 | 0.45 | -2.15 |
| 12-05 00:02 | +20 | ETH | UP | 0.63 | open |  |
| 12-05 00:02 | +15 | ETH | UP | 0.64 | open |  |
| 12-05 00:02 | +10 | ETH | UP | 0.64 | open |  |

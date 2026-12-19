# Range-Scalp Bot

*Updated Sat Dec 19 05:08 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 91088 | 79471 | 11617 (235) | 4 | $-24370.15 | -4.3% |
| **+10¢** | 67536 | 53948 | 13588 (292) | 6 | $-22906.71 | -5.4% |
| **+15¢** | 56535 | 41907 | 14628 (373) | 7 | $-20570.97 | -5.8% |
| **+20¢** | 50302 | 34926 | 15376 (457) | 7 | $-18430.42 | -5.8% |
| **+10¢ (15¢ stop)** | 110134 | 109825 | 309 (188) | 6 | $-39894.73 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-19 05:07 | +10 stop | BTC | UP | 0.64 | open |  |
| 12-19 05:07 | +10 stop | SOL | DOWN | 0.68 | open |  |
| 12-19 05:07 | +5 | SOL | DOWN | 0.68 | 0.73 | 0.20 |
| 12-19 05:07 | +5 | DOGE | UP | 0.68 | open |  |
| 12-19 05:07 | +5 | ETH | UP | 0.69 | 0.74 | 0.21 |
| 12-19 05:07 | +10 stop | XRP | UP | 0.70 | open |  |
| 12-19 05:07 | +15 | XRP | UP | 0.70 | open |  |
| 12-19 05:07 | +10 | XRP | UP | 0.70 | open |  |
| 12-19 05:07 | +5 | XRP | UP | 0.70 | open |  |
| 12-19 05:06 | +10 stop | DOGE | UP | 0.63 | open |  |
| 12-19 05:06 | +5 | BNB | DOWN | 0.63 | 0.73 | 0.67 |
| 12-19 05:04 | +5 | XRP | UP | 0.63 | 0.73 | 0.69 |
| 12-19 05:04 | +10 stop | NEAR | DOWN | 0.63 | open |  |
| 12-19 05:04 | +10 stop | SOL | DOWN | 0.65 | 0.75 | 0.72 |
| 12-19 05:04 | +5 | SOL | DOWN | 0.62 | 0.69 | 0.38 |
| 12-19 05:04 | +10 stop | ETH | UP | 0.63 | 0.74 | 0.79 |
| 12-19 05:04 | +10 | ETH | UP | 0.63 | 0.74 | 0.79 |
| 12-19 05:04 | +5 | ETH | UP | 0.63 | 0.70 | 0.38 |
| 12-19 05:03 | +10 stop | HYPE | UP | 0.62 | 0.72 | 0.68 |
| 12-19 05:03 | +10 | HYPE | UP | 0.68 | 0.78 | 0.71 |
| 12-19 05:03 | +5 | HYPE | UP | 0.68 | 0.74 | 0.30 |
| 12-19 05:03 | +10 stop | BTC | DOWN | 0.63 | 0.45 | -2.15 |
| 12-19 05:03 | +5 | XRP | UP | 0.58 | 0.64 | 0.25 |
| 12-19 05:03 | +5 | SOL | UP | 0.52 | 0.60 | 0.44 |
| 12-19 05:03 | +5 | XRP | UP | 0.55 | 0.64 | 0.55 |
| 12-19 05:02 | +10 stop | ZEC | UP | 0.64 | 0.74 | 0.70 |
| 12-19 05:02 | +20 | ZEC | UP | 0.64 | 0.84 | 1.74 |
| 12-19 05:02 | +15 | ZEC | UP | 0.64 | 0.82 | 1.53 |
| 12-19 05:02 | +10 | ZEC | UP | 0.64 | 0.74 | 0.70 |
| 12-19 05:02 | +5 | ZEC | UP | 0.64 | 0.74 | 0.70 |
| 12-19 05:02 | +10 stop | DOGE | UP | 0.59 | 0.44 | -1.85 |
| 12-19 05:02 | +20 | DOGE | UP | 0.59 | open |  |
| 12-19 05:02 | +15 | DOGE | UP | 0.59 | open |  |
| 12-19 05:02 | +10 | DOGE | UP | 0.59 | open |  |
| 12-19 05:02 | +5 | DOGE | UP | 0.59 | 0.64 | 0.16 |
| 12-19 05:02 | +5 | BNB | DOWN | 0.64 | 0.71 | 0.38 |
| 12-19 05:02 | +10 stop | ETH | UP | 0.59 | 0.72 | 0.96 |
| 12-19 05:02 | +20 | ETH | UP | 0.59 | open |  |
| 12-19 05:02 | +15 | ETH | UP | 0.59 | open |  |
| 12-19 05:02 | +10 | ETH | UP | 0.59 | 0.72 | 0.96 |

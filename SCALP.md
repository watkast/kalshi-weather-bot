# Range-Scalp Bot

*Updated Sat Dec 19 03:35 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 90953 | 79353 | 11600 (235) | 5 | $-24329.34 | -4.3% |
| **+10¢** | 67442 | 53873 | 13569 (292) | 6 | $-22872.73 | -5.4% |
| **+15¢** | 56460 | 41853 | 14607 (373) | 7 | $-20529.24 | -5.8% |
| **+20¢** | 50237 | 34882 | 15355 (457) | 7 | $-18391.70 | -5.8% |
| **+10¢ (15¢ stop)** | 109978 | 109669 | 309 (188) | 6 | $-39843.73 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-19 03:34 | +10 stop | HYPE | UP | 0.55 | 0.71 | 1.32 |
| 12-19 03:34 | +10 | HYPE | UP | 0.54 | 0.71 | 1.37 |
| 12-19 03:34 | +5 | HYPE | UP | 0.54 | 0.62 | 0.45 |
| 12-19 03:34 | +10 stop | SOL | UP | 0.63 | open |  |
| 12-19 03:34 | +10 stop | HYPE | DOWN | 0.44 | 0.56 | 0.84 |
| 12-19 03:34 | +20 | HYPE | DOWN | 0.44 | open |  |
| 12-19 03:34 | +15 | HYPE | DOWN | 0.44 | open |  |
| 12-19 03:34 | +10 | HYPE | DOWN | 0.44 | 0.56 | 0.84 |
| 12-19 03:34 | +5 | HYPE | DOWN | 0.44 | 0.56 | 0.84 |
| 12-19 03:34 | +5 | DOGE | UP | 0.65 | open |  |
| 12-19 03:33 | +5 | BTC | UP | 0.57 | open |  |
| 12-19 03:33 | +10 stop | BNB | UP | 0.65 | open |  |
| 12-19 03:33 | +10 | BNB | UP | 0.65 | open |  |
| 12-19 03:33 | +5 | BNB | UP | 0.65 | 0.70 | 0.19 |
| 12-19 03:32 | +5 | SOL | UP | 0.65 | open |  |
| 12-19 03:32 | +10 stop | ZEC | UP | 0.62 | open |  |
| 12-19 03:31 | +10 stop | BTC | DOWN | 0.52 | open |  |
| 12-19 03:31 | +20 | BTC | DOWN | 0.52 | open |  |
| 12-19 03:31 | +15 | BTC | DOWN | 0.52 | open |  |
| 12-19 03:31 | +10 | BTC | DOWN | 0.52 | open |  |
| 12-19 03:31 | +5 | BTC | DOWN | 0.52 | 0.60 | 0.45 |
| 12-19 03:31 | +10 stop | DOGE | UP | 0.61 | open |  |
| 12-19 03:31 | +20 | DOGE | UP | 0.61 | open |  |
| 12-19 03:31 | +15 | DOGE | UP | 0.61 | open |  |
| 12-19 03:31 | +10 | DOGE | UP | 0.61 | open |  |
| 12-19 03:31 | +5 | DOGE | UP | 0.61 | 0.68 | 0.39 |
| 12-19 03:31 | +10 stop | XRP | UP | 0.68 | 0.78 | 0.71 |
| 12-19 03:31 | +20 | XRP | UP | 0.68 | 0.88 | 1.76 |
| 12-19 03:31 | +15 | XRP | UP | 0.68 | 0.88 | 1.76 |
| 12-19 03:31 | +10 | XRP | UP | 0.68 | 0.78 | 0.71 |
| 12-19 03:31 | +5 | XRP | UP | 0.68 | 0.77 | 0.61 |
| 12-19 03:31 | +10 stop | SOL | UP | 0.53 | 0.63 | 0.65 |
| 12-19 03:31 | +20 | SOL | UP | 0.54 | open |  |
| 12-19 03:31 | +15 | SOL | UP | 0.54 | open |  |
| 12-19 03:31 | +10 | SOL | UP | 0.54 | open |  |
| 12-19 03:31 | +5 | SOL | UP | 0.54 | 0.60 | 0.25 |
| 12-19 03:31 | +10 stop | BNB | UP | 0.59 | 0.70 | 0.78 |
| 12-19 03:31 | +20 | BNB | UP | 0.59 | open |  |
| 12-19 03:31 | +15 | BNB | UP | 0.59 | open |  |
| 12-19 03:31 | +10 | BNB | UP | 0.59 | 0.70 | 0.78 |

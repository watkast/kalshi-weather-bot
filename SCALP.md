# Range-Scalp Bot

*Updated Mon Dec 21 11:12 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 94751 | 82650 | 12101 (247) | 3 | $-25438.92 | -4.3% |
| **+10¢** | 70199 | 56043 | 14156 (304) | 3 | $-24067.75 | -5.5% |
| **+15¢** | 58738 | 43512 | 15226 (385) | 3 | $-21591.50 | -5.9% |
| **+20¢** | 52245 | 36237 | 16008 (472) | 6 | $-19423.75 | -5.9% |
| **+10¢ (15¢ stop)** | 114466 | 114138 | 328 (198) | 0 | $-41377.96 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-21 11:12 | +10 stop | DOGE | UP | 0.63 | 0.43 | -2.33 |
| 12-21 11:12 | +10 | DOGE | UP | 0.63 | open |  |
| 12-21 11:12 | +5 | DOGE | UP | 0.63 | open |  |
| 12-21 11:10 | +10 stop | BTC | UP | 0.52 | 0.35 | -2.04 |
| 12-21 11:10 | +10 stop | HYPE | DOWN | 0.70 | 0.82 | 0.94 |
| 12-21 11:10 | +15 | HYPE | DOWN | 0.70 | 0.88 | 1.57 |
| 12-21 11:10 | +10 | HYPE | DOWN | 0.70 | 0.82 | 0.94 |
| 12-21 11:10 | +5 | HYPE | DOWN | 0.70 | 0.79 | 0.63 |
| 12-21 11:09 | +10 stop | DOGE | UP | 0.58 | 0.74 | 1.30 |
| 12-21 11:09 | +10 | DOGE | UP | 0.58 | 0.74 | 1.30 |
| 12-21 11:09 | +5 | DOGE | UP | 0.58 | 0.74 | 1.30 |
| 12-21 11:09 | +10 stop | XRP | DOWN | 0.66 | 0.76 | 0.71 |
| 12-21 11:09 | +10 | XRP | DOWN | 0.66 | 0.76 | 0.71 |
| 12-21 11:09 | +10 stop | BTC | UP | 0.62 | 0.74 | 0.89 |
| 12-21 11:09 | +10 stop | DOGE | UP | 0.49 | 0.61 | 0.85 |
| 12-21 11:09 | +10 | DOGE | UP | 0.49 | 0.61 | 0.85 |
| 12-21 11:09 | +5 | DOGE | UP | 0.49 | 0.61 | 0.85 |
| 12-21 11:08 | +5 | ZEC | UP | 0.69 | 0.85 | 1.36 |
| 12-21 11:08 | +10 stop | SOL | UP | 0.61 | 0.72 | 0.78 |
| 12-21 11:07 | +10 stop | XRP | DOWN | 0.55 | 0.75 | 1.68 |
| 12-21 11:07 | +10 | XRP | DOWN | 0.55 | 0.75 | 1.68 |
| 12-21 11:07 | +10 stop | ZEC | UP | 0.71 | 0.85 | 1.16 |
| 12-21 11:07 | +10 stop | DOGE | DOWN | 0.55 | 0.65 | 0.66 |
| 12-21 11:07 | +20 | DOGE | DOWN | 0.55 | open |  |
| 12-21 11:07 | +15 | DOGE | DOWN | 0.55 | 0.70 | 1.17 |
| 12-21 11:07 | +10 | DOGE | DOWN | 0.55 | 0.65 | 0.66 |
| 12-21 11:07 | +5 | DOGE | DOWN | 0.55 | 0.65 | 0.66 |
| 12-21 11:06 | +10 stop | SOL | DOWN | 0.60 | 0.37 | -2.63 |
| 12-21 11:06 | +10 | SOL | DOWN | 0.61 | open |  |
| 12-21 11:06 | +10 stop | ZEC | DOWN | 0.44 | 0.56 | 0.84 |
| 12-21 11:06 | +5 | SOL | DOWN | 0.61 | open |  |
| 12-21 11:06 | +10 stop | BTC | DOWN | 0.67 | 0.46 | -2.44 |
| 12-21 11:06 | +15 | BTC | DOWN | 0.67 | 0.85 | 1.55 |
| 12-21 11:06 | +10 | BTC | DOWN | 0.67 | 0.85 | 1.55 |
| 12-21 11:06 | +5 | BTC | DOWN | 0.67 | 0.85 | 1.55 |
| 12-21 11:06 | +10 stop | NEAR | UP | 0.48 | 0.59 | 0.75 |
| 12-21 11:06 | +10 stop | HYPE | DOWN | 0.63 | 0.79 | 1.31 |
| 12-21 11:06 | +20 | HYPE | DOWN | 0.63 | 0.83 | 1.73 |
| 12-21 11:06 | +15 | HYPE | DOWN | 0.64 | 0.79 | 1.21 |
| 12-21 11:06 | +10 | HYPE | DOWN | 0.64 | 0.79 | 1.21 |

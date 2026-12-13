# Range-Scalp Bot

*Updated Sun Dec 13 11:28 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 85728 | 74756 | 10972 (214) | 2 | $-23276.66 | -4.3% |
| **+10¢** | 63655 | 50820 | 12835 (267) | 2 | $-21969.92 | -5.5% |
| **+15¢** | 53276 | 39456 | 13820 (336) | 2 | $-19897.91 | -6.0% |
| **+20¢** | 47405 | 32869 | 14536 (411) | 2 | $-18029.19 | -6.1% |
| **+10¢ (15¢ stop)** | 104006 | 103720 | 286 (174) | 0 | $-38256.56 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-13 11:23 | +10 stop | HYPE | DOWN | 0.51 | 0.27 | -2.69 |
| 12-13 11:21 | +10 stop | HYPE | DOWN | 0.60 | 0.70 | 0.70 |
| 12-13 11:21 | +10 stop | ZEC | DOWN | 0.69 | 0.85 | 1.36 |
| 12-13 11:19 | +10 stop | NEAR | DOWN | 0.64 | 0.74 | 0.69 |
| 12-13 11:18 | +10 stop | HYPE | UP | 0.60 | 0.43 | -2.04 |
| 12-13 11:18 | +10 stop | ZEC | UP | 0.55 | 0.39 | -1.95 |
| 12-13 11:17 | +10 stop | ZEC | DOWN | 0.42 | 0.55 | 0.95 |
| 12-13 11:17 | +5 | NEAR | UP | 0.67 | open |  |
| 12-13 11:17 | +5 | SOL | UP | 0.71 | 0.80 | 0.63 |
| 12-13 11:17 | +10 stop | NEAR | UP | 0.62 | 0.40 | -2.52 |
| 12-13 11:17 | +20 | NEAR | UP | 0.62 | open |  |
| 12-13 11:17 | +15 | NEAR | UP | 0.61 | open |  |
| 12-13 11:17 | +10 | NEAR | UP | 0.61 | open |  |
| 12-13 11:17 | +5 | NEAR | UP | 0.61 | 0.67 | 0.27 |
| 12-13 11:16 | +10 stop | SOL | UP | 0.63 | 0.73 | 0.69 |
| 12-13 11:16 | +20 | SOL | UP | 0.63 | 0.83 | 1.73 |
| 12-13 11:16 | +15 | SOL | UP | 0.63 | 0.80 | 1.41 |
| 12-13 11:16 | +10 | SOL | UP | 0.63 | 0.73 | 0.69 |
| 12-13 11:16 | +5 | SOL | UP | 0.63 | 0.69 | 0.28 |
| 12-13 11:16 | +10 stop | HYPE | UP | 0.61 | 0.45 | -1.95 |
| 12-13 11:16 | +20 | HYPE | UP | 0.61 | 0.86 | 2.24 |
| 12-13 11:16 | +15 | HYPE | UP | 0.61 | 0.86 | 2.24 |
| 12-13 11:16 | +10 | HYPE | UP | 0.61 | 0.72 | 0.78 |
| 12-13 11:16 | +5 | HYPE | UP | 0.61 | 0.72 | 0.78 |
| 12-13 11:16 | +10 stop | DOGE | UP | 0.69 | 0.80 | 0.83 |
| 12-13 11:16 | +20 | DOGE | UP | 0.69 | 0.92 | 2.05 |
| 12-13 11:16 | +15 | DOGE | UP | 0.69 | 0.84 | 1.25 |
| 12-13 11:16 | +10 | DOGE | UP | 0.69 | 0.80 | 0.83 |
| 12-13 11:16 | +5 | DOGE | UP | 0.69 | 0.78 | 0.62 |
| 12-13 11:16 | +10 stop | ZEC | UP | 0.62 | 0.45 | -2.05 |
| 12-13 11:16 | +20 | ZEC | UP | 0.62 | open |  |
| 12-13 11:16 | +15 | ZEC | UP | 0.62 | open |  |
| 12-13 11:16 | +10 | ZEC | UP | 0.62 | open |  |
| 12-13 11:16 | +5 | ZEC | UP | 0.62 | open |  |
| 12-13 11:13 | +10 stop | XRP | DOWN | 0.62 | 0.87 | 2.25 |
| 12-13 11:13 | +10 | XRP | DOWN | 0.71 | 0.87 | 1.37 |
| 12-13 11:13 | +5 | XRP | DOWN | 0.70 | 0.87 | 1.47 |
| 12-13 11:13 | +10 stop | BTC | DOWN | 0.62 | 0.91 | 2.66 |
| 12-13 11:13 | +10 | BTC | DOWN | 0.63 | 0.91 | 2.56 |
| 12-13 11:13 | +5 | BTC | DOWN | 0.64 | 0.91 | 2.46 |

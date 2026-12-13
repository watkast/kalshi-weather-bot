# Range-Scalp Bot

*Updated Sun Dec 13 08:45 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 85558 | 74623 | 10935 (214) | 2 | $-23121.47 | -4.3% |
| **+10¢** | 63531 | 50735 | 12796 (267) | 3 | $-21823.35 | -5.5% |
| **+15¢** | 53167 | 39389 | 13778 (336) | 3 | $-19743.84 | -5.9% |
| **+20¢** | 47307 | 32813 | 14494 (411) | 2 | $-17883.26 | -6.0% |
| **+10¢ (15¢ stop)** | 103760 | 103474 | 286 (174) | 0 | $-38108.60 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-13 08:42 | +10 stop | ETH | UP | 0.57 | 0.71 | 1.07 |
| 12-13 08:41 | +5 | SOL | DOWN | 0.69 | 0.79 | 0.73 |
| 12-13 08:41 | +10 stop | SOL | DOWN | 0.71 | 0.52 | -2.23 |
| 12-13 08:41 | +20 | SOL | DOWN | 0.71 | 0.97 | 2.42 |
| 12-13 08:41 | +10 stop | XRP | DOWN | 0.63 | 0.82 | 1.62 |
| 12-13 08:39 | +10 stop | ZEC | DOWN | 0.61 | 0.46 | -1.85 |
| 12-13 08:39 | +20 | ZEC | DOWN | 0.61 | 0.83 | 1.93 |
| 12-13 08:39 | +15 | ZEC | DOWN | 0.63 | 0.83 | 1.73 |
| 12-13 08:39 | +10 | ZEC | DOWN | 0.63 | 0.77 | 1.10 |
| 12-13 08:38 | +10 stop | SOL | UP | 0.53 | 0.76 | 1.99 |
| 12-13 08:38 | +10 stop | BTC | UP | 0.71 | 0.84 | 1.05 |
| 12-13 08:38 | +10 stop | ZEC | DOWN | 0.58 | 0.71 | 0.97 |
| 12-13 08:37 | +5 | ZEC | UP | 0.58 | 0.76 | 1.49 |
| 12-13 08:37 | +10 stop | DOGE | UP | 0.65 | 0.78 | 1.05 |
| 12-13 08:37 | +10 | DOGE | UP | 0.63 | 0.73 | 0.69 |
| 12-13 08:37 | +5 | DOGE | UP | 0.63 | 0.73 | 0.69 |
| 12-13 08:36 | +10 stop | NEAR | UP | 0.37 | 0.54 | 1.35 |
| 12-13 08:35 | +10 stop | SOL | UP | 0.71 | 0.53 | -2.13 |
| 12-13 08:35 | +15 | SOL | UP | 0.71 | open |  |
| 12-13 08:35 | +10 | SOL | UP | 0.71 | open |  |
| 12-13 08:35 | +5 | SOL | UP | 0.71 | 0.76 | 0.22 |
| 12-13 08:35 | +10 stop | ETH | UP | 0.70 | 0.50 | -2.31 |
| 12-13 08:35 | +10 stop | ZEC | UP | 0.66 | 0.45 | -2.44 |
| 12-13 08:35 | +5 | ZEC | UP | 0.67 | 0.74 | 0.40 |
| 12-13 08:34 | +10 stop | XRP | DOWN | 0.55 | 0.68 | 0.96 |
| 12-13 08:34 | +10 stop | NEAR | DOWN | 0.61 | 0.45 | -1.95 |
| 12-13 08:34 | +10 | NEAR | DOWN | 0.61 | 0.76 | 1.20 |
| 12-13 08:34 | +5 | NEAR | DOWN | 0.61 | 0.76 | 1.20 |
| 12-13 08:34 | +10 stop | ZEC | DOWN | 0.49 | 0.33 | -1.94 |
| 12-13 08:34 | +20 | ZEC | DOWN | 0.49 | 0.71 | 1.87 |
| 12-13 08:34 | +15 | ZEC | DOWN | 0.49 | 0.71 | 1.87 |
| 12-13 08:34 | +10 | ZEC | DOWN | 0.49 | 0.71 | 1.87 |
| 12-13 08:34 | +5 | ZEC | DOWN | 0.49 | 0.58 | 0.54 |
| 12-13 08:33 | +5 | SOL | UP | 0.57 | 0.73 | 1.28 |
| 12-13 08:33 | +10 stop | DOGE | UP | 0.57 | 0.72 | 1.17 |
| 12-13 08:33 | +5 | BTC | DOWN | 0.52 | open |  |
| 12-13 08:33 | +10 stop | SOL | UP | 0.57 | 0.73 | 1.28 |
| 12-13 08:33 | +20 | SOL | UP | 0.57 | 0.78 | 1.79 |
| 12-13 08:33 | +15 | SOL | UP | 0.57 | 0.73 | 1.28 |
| 12-13 08:33 | +10 | SOL | UP | 0.57 | 0.73 | 1.28 |

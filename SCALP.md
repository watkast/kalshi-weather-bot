# Range-Scalp Bot

*Updated Wed Dec 30 00:44 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 106228 | 92677 | 13551 (281) | 1 | $-28490.08 | -4.3% |
| **+10¢** | 78524 | 62638 | 15886 (350) | 1 | $-27177.46 | -5.5% |
| **+15¢** | 65663 | 48586 | 17077 (438) | 1 | $-24395.63 | -5.9% |
| **+20¢** | 58447 | 40486 | 17961 (539) | 1 | $-21932.44 | -6.0% |
| **+10¢ (15¢ stop)** | 127829 | 127448 | 381 (229) | 0 | $-45295.89 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-30 00:41 | +10 stop | HYPE | UP | 0.63 | 0.79 | 1.31 |
| 12-30 00:41 | +15 | HYPE | UP | 0.63 | 0.79 | 1.31 |
| 12-30 00:41 | +10 | HYPE | UP | 0.63 | 0.79 | 1.31 |
| 12-30 00:41 | +5 | HYPE | UP | 0.63 | 0.79 | 1.31 |
| 12-30 00:39 | +10 stop | BNB | UP | 0.68 | 0.82 | 1.13 |
| 12-30 00:39 | +10 | BNB | UP | 0.68 | 0.82 | 1.13 |
| 12-30 00:39 | +5 | BNB | UP | 0.68 | 0.82 | 1.13 |
| 12-30 00:38 | +10 stop | HYPE | UP | 0.41 | 0.55 | 1.06 |
| 12-30 00:37 | +10 stop | BTC | UP | 0.65 | 0.84 | 1.64 |
| 12-30 00:37 | +10 stop | SOL | UP | 0.70 | 0.85 | 1.26 |
| 12-30 00:37 | +10 stop | XRP | DOWN | 0.50 | 0.23 | -3.01 |
| 12-30 00:36 | +5 | HYPE | UP | 0.64 | 0.74 | 0.69 |
| 12-30 00:36 | +10 stop | XRP | UP | 0.42 | 0.54 | 0.80 |
| 12-30 00:36 | +10 stop | HYPE | UP | 0.67 | 0.52 | -1.84 |
| 12-30 00:35 | +10 stop | BNB | UP | 0.68 | 0.47 | -2.40 |
| 12-30 00:35 | +10 | SOL | UP | 0.71 | 0.85 | 1.16 |
| 12-30 00:35 | +5 | SOL | UP | 0.70 | 0.85 | 1.26 |
| 12-30 00:35 | +10 stop | DOGE | UP | 0.63 | 0.87 | 2.15 |
| 12-30 00:35 | +10 stop | SOL | UP | 0.61 | 0.72 | 0.78 |
| 12-30 00:35 | +10 stop | BTC | DOWN | 0.54 | 0.38 | -1.95 |
| 12-30 00:35 | +15 | BTC | DOWN | 0.54 | open |  |
| 12-30 00:35 | +10 | BTC | DOWN | 0.54 | open |  |
| 12-30 00:35 | +5 | BTC | DOWN | 0.54 | open |  |
| 12-30 00:34 | +10 stop | XRP | DOWN | 0.57 | 0.40 | -2.05 |
| 12-30 00:34 | +10 stop | BNB | DOWN | 0.63 | 0.44 | -2.25 |
| 12-30 00:34 | +10 stop | HYPE | DOWN | 0.60 | 0.42 | -2.15 |
| 12-30 00:34 | +10 stop | SOL | DOWN | 0.57 | 0.41 | -1.95 |
| 12-30 00:34 | +10 stop | DOGE | DOWN | 0.61 | 0.45 | -1.95 |
| 12-30 00:34 | +10 stop | ETH | DOWN | 0.66 | 0.48 | -2.14 |
| 12-30 00:34 | +10 stop | ZEC | UP | 0.66 | 0.78 | 0.91 |
| 12-30 00:34 | +10 | ZEC | UP | 0.66 | 0.78 | 0.91 |
| 12-30 00:34 | +5 | ZEC | UP | 0.66 | 0.74 | 0.50 |
| 12-30 00:33 | +10 stop | BTC | DOWN | 0.57 | 0.70 | 0.97 |
| 12-30 00:33 | +20 | BTC | DOWN | 0.57 | open |  |
| 12-30 00:33 | +15 | BTC | DOWN | 0.57 | 0.72 | 1.17 |
| 12-30 00:33 | +10 | BTC | DOWN | 0.57 | 0.70 | 0.97 |
| 12-30 00:33 | +5 | BTC | DOWN | 0.57 | 0.66 | 0.56 |
| 12-30 00:32 | +5 | SOL | UP | 0.57 | 0.69 | 0.87 |
| 12-30 00:32 | +5 | XRP | UP | 0.60 | 0.76 | 1.30 |
| 12-30 00:32 | +10 stop | HYPE | UP | 0.58 | 0.43 | -1.86 |

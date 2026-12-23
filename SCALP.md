# Range-Scalp Bot

*Updated Wed Dec 23 08:59 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 97243 | 84826 | 12417 (251) | 5 | $-26190.06 | -4.3% |
| **+10¢** | 71977 | 57445 | 14532 (307) | 5 | $-24854.01 | -5.5% |
| **+15¢** | 60252 | 44620 | 15632 (391) | 5 | $-22288.81 | -5.9% |
| **+20¢** | 53577 | 37135 | 16442 (483) | 5 | $-20108.74 | -6.0% |
| **+10¢ (15¢ stop)** | 117331 | 116989 | 342 (203) | 0 | $-42307.48 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-23 08:58 | +10 stop | DOGE | UP | 0.38 | 0.59 | 1.76 |
| 12-23 08:58 | +5 | DOGE | UP | 0.38 | 0.59 | 1.76 |
| 12-23 08:57 | +5 | DOGE | UP | 0.42 | 0.59 | 1.35 |
| 12-23 08:56 | +10 stop | DOGE | UP | 0.56 | 0.41 | -1.85 |
| 12-23 08:56 | +5 | DOGE | UP | 0.57 | 0.62 | 0.15 |
| 12-23 08:55 | +5 | DOGE | UP | 0.48 | 0.61 | 0.95 |
| 12-23 08:55 | +10 stop | SOL | UP | 0.67 | 0.78 | 0.81 |
| 12-23 08:55 | +10 stop | BNB | UP | 0.71 | 0.91 | 1.78 |
| 12-23 08:55 | +10 stop | HYPE | UP | 0.71 | 0.83 | 0.95 |
| 12-23 08:55 | +20 | HYPE | UP | 0.71 | 0.92 | 1.87 |
| 12-23 08:55 | +15 | HYPE | UP | 0.71 | 0.87 | 1.37 |
| 12-23 08:55 | +10 | HYPE | UP | 0.71 | 0.83 | 0.95 |
| 12-23 08:55 | +5 | HYPE | UP | 0.71 | 0.83 | 0.95 |
| 12-23 08:55 | +10 stop | ZEC | UP | 0.53 | 0.37 | -1.94 |
| 12-23 08:55 | +5 | DOGE | UP | 0.55 | 0.60 | 0.15 |
| 12-23 08:54 | +10 stop | ETH | UP | 0.61 | 0.78 | 1.40 |
| 12-23 08:53 | +10 stop | DOGE | DOWN | 0.53 | 0.38 | -1.85 |
| 12-23 08:53 | +15 | DOGE | DOWN | 0.53 | 0.96 | 4.06 |
| 12-23 08:53 | +10 | DOGE | DOWN | 0.53 | 0.63 | 0.65 |
| 12-23 08:53 | +5 | DOGE | DOWN | 0.53 | 0.62 | 0.55 |
| 12-23 08:53 | +10 stop | BTC | UP | 0.68 | 0.79 | 0.82 |
| 12-23 08:52 | +10 stop | SOL | DOWN | 0.68 | 0.53 | -1.85 |
| 12-23 08:52 | +20 | SOL | DOWN | 0.68 | open |  |
| 12-23 08:52 | +15 | SOL | DOWN | 0.68 | open |  |
| 12-23 08:52 | +5 | SOL | DOWN | 0.68 | open |  |
| 12-23 08:52 | +10 stop | BNB | DOWN | 0.64 | 0.46 | -2.15 |
| 12-23 08:52 | +10 stop | ETH | DOWN | 0.59 | 0.42 | -2.04 |
| 12-23 08:52 | +10 stop | NEAR | UP | 0.60 | 0.73 | 1.00 |
| 12-23 08:50 | +10 stop | BNB | UP | 0.64 | 0.37 | -3.04 |
| 12-23 08:50 | +10 stop | DOGE | UP | 0.61 | 0.71 | 0.68 |
| 12-23 08:50 | +10 stop | SOL | UP | 0.59 | 0.72 | 0.98 |
| 12-23 08:49 | +10 stop | BTC | UP | 0.66 | 0.81 | 1.23 |
| 12-23 08:48 | +10 stop | ETH | UP | 0.54 | 0.71 | 1.37 |
| 12-23 08:48 | +10 stop | XRP | DOWN | 0.71 | 0.50 | -2.43 |
| 12-23 08:48 | +15 | XRP | DOWN | 0.71 | 0.91 | 1.75 |
| 12-23 08:48 | +10 | XRP | DOWN | 0.71 | 0.91 | 1.75 |
| 12-23 08:48 | +5 | XRP | DOWN | 0.71 | 0.91 | 1.75 |
| 12-23 08:48 | +10 stop | BTC | UP | 0.51 | 0.64 | 0.95 |
| 12-23 08:48 | +5 | ZEC | DOWN | 0.60 | 0.76 | 1.31 |
| 12-23 08:47 | +5 | ZEC | DOWN | 0.54 | 0.60 | 0.25 |

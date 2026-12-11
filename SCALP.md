# Range-Scalp Bot

*Updated Fri Dec 11 09:50 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 84452 | 73658 | 10794 (208) | 2 | $-22873.53 | -4.3% |
| **+10¢** | 62707 | 50070 | 12637 (261) | 2 | $-21626.59 | -5.5% |
| **+15¢** | 52491 | 38879 | 13612 (327) | 2 | $-19629.98 | -6.0% |
| **+20¢** | 46713 | 32398 | 14315 (404) | 3 | $-17728.34 | -6.0% |
| **+10¢ (15¢ stop)** | 102469 | 102192 | 277 (168) | 1 | $-37751.40 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-11 09:49 | +10 stop | HYPE | DOWN | 0.62 | 0.43 | -2.25 |
| 12-11 09:49 | +10 | HYPE | DOWN | 0.62 | open |  |
| 12-11 09:49 | +10 stop | NEAR | UP | 0.60 | 0.70 | 0.69 |
| 12-11 09:49 | +20 | NEAR | UP | 0.60 | open |  |
| 12-11 09:49 | +15 | NEAR | UP | 0.60 | 0.77 | 1.45 |
| 12-11 09:49 | +10 | NEAR | UP | 0.60 | 0.70 | 0.73 |
| 12-11 09:49 | +5 | NEAR | UP | 0.60 | 0.66 | 0.28 |
| 12-11 09:48 | +5 | HYPE | DOWN | 0.66 | open |  |
| 12-11 09:48 | +5 | ZEC | UP | 0.69 | open |  |
| 12-11 09:48 | +10 stop | XRP | UP | 0.59 | 0.81 | 1.92 |
| 12-11 09:48 | +15 | XRP | UP | 0.60 | 0.81 | 1.82 |
| 12-11 09:48 | +10 | XRP | UP | 0.60 | 0.81 | 1.82 |
| 12-11 09:48 | +5 | XRP | UP | 0.61 | 0.81 | 1.72 |
| 12-11 09:47 | +10 stop | HYPE | DOWN | 0.57 | 0.69 | 0.87 |
| 12-11 09:47 | +20 | HYPE | DOWN | 0.57 | open |  |
| 12-11 09:47 | +15 | HYPE | DOWN | 0.57 | open |  |
| 12-11 09:47 | +10 | HYPE | DOWN | 0.57 | 0.69 | 0.87 |
| 12-11 09:47 | +5 | HYPE | DOWN | 0.57 | 0.63 | 0.25 |
| 12-11 09:47 | +10 stop | ZEC | UP | 0.70 | open |  |
| 12-11 09:47 | +20 | ZEC | UP | 0.70 | open |  |
| 12-11 09:47 | +15 | ZEC | UP | 0.70 | open |  |
| 12-11 09:47 | +10 | ZEC | UP | 0.70 | open |  |
| 12-11 09:47 | +5 | ZEC | UP | 0.70 | 0.75 | 0.21 |
| 12-11 09:46 | +10 stop | XRP | UP | 0.53 | 0.64 | 0.75 |
| 12-11 09:46 | +20 | XRP | UP | 0.53 | 0.81 | 2.51 |
| 12-11 09:46 | +15 | XRP | UP | 0.55 | 0.70 | 1.17 |
| 12-11 09:46 | +10 | XRP | UP | 0.55 | 0.70 | 1.17 |
| 12-11 09:46 | +5 | XRP | UP | 0.55 | 0.64 | 0.55 |
| 12-11 09:46 | +10 stop | NEAR | UP | 0.53 | 0.72 | 1.57 |
| 12-11 09:46 | +20 | NEAR | UP | 0.53 | 0.74 | 1.78 |
| 12-11 09:46 | +15 | NEAR | UP | 0.53 | 0.72 | 1.57 |
| 12-11 09:46 | +10 | NEAR | UP | 0.53 | 0.72 | 1.57 |
| 12-11 09:46 | +5 | NEAR | UP | 0.53 | 0.61 | 0.45 |
| 12-11 09:46 | +10 stop | BTC | UP | 0.63 | 0.78 | 1.20 |
| 12-11 09:46 | +20 | BTC | UP | 0.63 | 0.85 | 1.94 |
| 12-11 09:46 | +15 | BTC | UP | 0.63 | 0.78 | 1.20 |
| 12-11 09:46 | +10 | BTC | UP | 0.63 | 0.78 | 1.20 |
| 12-11 09:46 | +5 | BTC | UP | 0.63 | 0.69 | 0.28 |
| 12-11 09:45 | +10 stop | BNB | UP | 0.69 | 0.83 | 1.15 |
| 12-11 09:45 | +20 | BNB | UP | 0.69 | 0.91 | 1.96 |

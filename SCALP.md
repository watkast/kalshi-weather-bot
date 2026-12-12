# Range-Scalp Bot

*Updated Sat Dec 12 17:53 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 85192 | 74303 | 10889 (213) | 3 | $-23045.67 | -4.3% |
| **+10¢** | 63263 | 50519 | 12744 (266) | 4 | $-21754.20 | -5.5% |
| **+15¢** | 52947 | 39227 | 13720 (332) | 6 | $-19684.86 | -5.9% |
| **+20¢** | 47116 | 32689 | 14427 (408) | 5 | $-17765.61 | -6.0% |
| **+10¢ (15¢ stop)** | 103298 | 103015 | 283 (172) | 2 | $-37885.66 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-12 17:52 | +5 | ZEC | UP | 0.65 | open |  |
| 12-12 17:51 | +10 stop | SOL | UP | 0.59 | open |  |
| 12-12 17:50 | +10 stop | NEAR | DOWN | 0.52 | 0.62 | 0.65 |
| 12-12 17:49 | +10 stop | HYPE | UP | 0.70 | 0.81 | 0.84 |
| 12-12 17:49 | +20 | HYPE | UP | 0.70 | open |  |
| 12-12 17:49 | +15 | HYPE | UP | 0.70 | open |  |
| 12-12 17:49 | +10 | HYPE | UP | 0.70 | 0.81 | 0.84 |
| 12-12 17:49 | +5 | HYPE | UP | 0.70 | 0.76 | 0.32 |
| 12-12 17:49 | +5 | DOGE | UP | 0.67 | 0.77 | 0.71 |
| 12-12 17:48 | +15 | SOL | UP | 0.61 | open |  |
| 12-12 17:48 | +10 stop | DOGE | UP | 0.66 | 0.77 | 0.81 |
| 12-12 17:48 | +15 | DOGE | UP | 0.66 | open |  |
| 12-12 17:48 | +10 | DOGE | UP | 0.66 | 0.77 | 0.81 |
| 12-12 17:48 | +5 | DOGE | UP | 0.66 | 0.71 | 0.19 |
| 12-12 17:47 | +10 stop | ZEC | UP | 0.67 | 0.50 | -2.04 |
| 12-12 17:47 | +10 | ZEC | UP | 0.67 | open |  |
| 12-12 17:47 | +5 | ZEC | UP | 0.67 | 0.72 | 0.19 |
| 12-12 17:47 | +5 | NEAR | UP | 0.69 | open |  |
| 12-12 17:47 | +10 stop | BTC | UP | 0.68 | open |  |
| 12-12 17:47 | +20 | BTC | UP | 0.66 | open |  |
| 12-12 17:47 | +15 | BTC | UP | 0.65 | open |  |
| 12-12 17:47 | +10 | BTC | UP | 0.65 | open |  |
| 12-12 17:47 | +5 | BTC | UP | 0.66 | 0.73 | 0.40 |
| 12-12 17:47 | +10 stop | SOL | UP | 0.69 | 0.52 | -2.03 |
| 12-12 17:47 | +10 | SOL | UP | 0.69 | open |  |
| 12-12 17:47 | +5 | SOL | UP | 0.69 | open |  |
| 12-12 17:46 | +10 stop | NEAR | UP | 0.64 | 0.43 | -2.45 |
| 12-12 17:46 | +20 | NEAR | UP | 0.64 | open |  |
| 12-12 17:46 | +15 | NEAR | UP | 0.64 | open |  |
| 12-12 17:46 | +10 | NEAR | UP | 0.64 | open |  |
| 12-12 17:46 | +5 | NEAR | UP | 0.64 | 0.70 | 0.28 |
| 12-12 17:46 | +10 stop | SOL | UP | 0.55 | 0.69 | 1.07 |
| 12-12 17:46 | +20 | SOL | UP | 0.55 | open |  |
| 12-12 17:46 | +15 | SOL | UP | 0.55 | 0.70 | 1.17 |
| 12-12 17:46 | +10 | SOL | UP | 0.55 | 0.69 | 1.07 |
| 12-12 17:46 | +5 | SOL | UP | 0.55 | 0.69 | 1.07 |
| 12-12 17:46 | +10 stop | XRP | UP | 0.62 | 0.74 | 0.89 |
| 12-12 17:46 | +20 | XRP | UP | 0.62 | 0.85 | 2.04 |
| 12-12 17:46 | +15 | XRP | UP | 0.62 | 0.77 | 1.20 |
| 12-12 17:46 | +10 | XRP | UP | 0.62 | 0.74 | 0.89 |

# Range-Scalp Bot

*Updated Sat Dec 19 15:45 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 91777 | 80062 | 11715 (236) | 4 | $-24637.78 | -4.3% |
| **+10¢** | 68044 | 54338 | 13706 (293) | 3 | $-23217.70 | -5.4% |
| **+15¢** | 56959 | 42207 | 14752 (374) | 3 | $-20861.53 | -5.8% |
| **+20¢** | 50678 | 35171 | 15507 (458) | 4 | $-18724.15 | -5.9% |
| **+10¢ (15¢ stop)** | 110971 | 110658 | 313 (189) | 0 | $-40255.91 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-19 15:43 | +10 stop | DOGE | DOWN | 0.66 | 0.04 | -6.42 |
| 12-19 15:43 | +20 | DOGE | DOWN | 0.66 | open |  |
| 12-19 15:43 | +15 | DOGE | DOWN | 0.66 | open |  |
| 12-19 15:43 | +10 | DOGE | DOWN | 0.66 | open |  |
| 12-19 15:43 | +5 | DOGE | DOWN | 0.68 | open |  |
| 12-19 15:40 | +10 stop | BTC | UP | 0.55 | 0.31 | -2.73 |
| 12-19 15:39 | +10 stop | BTC | UP | 0.70 | 0.55 | -1.83 |
| 12-19 15:39 | +5 | DOGE | DOWN | 0.57 | 0.82 | 2.21 |
| 12-19 15:38 | +10 stop | BNB | DOWN | 0.64 | 0.77 | 1.00 |
| 12-19 15:38 | +10 stop | ETH | DOWN | 0.62 | 0.74 | 0.89 |
| 12-19 15:38 | +5 | ETH | DOWN | 0.62 | 0.68 | 0.27 |
| 12-19 15:37 | +10 | BNB | DOWN | 0.60 | 0.73 | 0.99 |
| 12-19 15:37 | +5 | DOGE | DOWN | 0.55 | 0.60 | 0.15 |
| 12-19 15:37 | +5 | DOGE | DOWN | 0.59 | 0.65 | 0.27 |
| 12-19 15:36 | +10 stop | NEAR | UP | 0.71 | 0.89 | 1.58 |
| 12-19 15:36 | +20 | NEAR | UP | 0.71 | 0.91 | 1.81 |
| 12-19 15:36 | +15 | NEAR | UP | 0.71 | 0.89 | 1.58 |
| 12-19 15:36 | +10 | NEAR | UP | 0.71 | 0.89 | 1.58 |
| 12-19 15:36 | +5 | NEAR | UP | 0.71 | 0.78 | 0.42 |
| 12-19 15:36 | +10 stop | SOL | DOWN | 0.61 | 0.72 | 0.78 |
| 12-19 15:36 | +10 stop | BTC | DOWN | 0.55 | 0.35 | -2.34 |
| 12-19 15:36 | +10 stop | BNB | DOWN | 0.71 | 0.54 | -2.03 |
| 12-19 15:36 | +10 stop | DOGE | DOWN | 0.56 | 0.82 | 2.31 |
| 12-19 15:35 | +10 stop | ZEC | DOWN | 0.66 | 0.82 | 1.33 |
| 12-19 15:35 | +10 stop | HYPE | UP | 0.63 | 0.76 | 1.00 |
| 12-19 15:35 | +5 | XRP | UP | 0.58 | open |  |
| 12-19 15:35 | +10 stop | BTC | UP | 0.63 | 0.38 | -2.84 |
| 12-19 15:35 | +10 stop | BNB | UP | 0.60 | 0.34 | -2.93 |
| 12-19 15:34 | +10 stop | SOL | UP | 0.61 | 0.76 | 1.20 |
| 12-19 15:33 | +10 stop | ETH | UP | 0.58 | 0.40 | -2.15 |
| 12-19 15:33 | +10 stop | DOGE | UP | 0.70 | 0.81 | 0.84 |
| 12-19 15:33 | +10 stop | BNB | UP | 0.68 | 0.53 | -1.84 |
| 12-19 15:33 | +5 | BNB | UP | 0.69 | open |  |
| 12-19 15:32 | +5 | ZEC | DOWN | 0.62 | 0.71 | 0.58 |
| 12-19 15:32 | +15 | NEAR | UP | 0.67 | 0.83 | 1.34 |
| 12-19 15:32 | +5 | ZEC | DOWN | 0.56 | 0.65 | 0.56 |
| 12-19 15:32 | +5 | BNB | DOWN | 0.50 | 0.56 | 0.24 |
| 12-19 15:32 | +10 stop | NEAR | UP | 0.65 | 0.78 | 1.02 |
| 12-19 15:32 | +10 | NEAR | UP | 0.64 | 0.78 | 1.07 |
| 12-19 15:32 | +10 stop | DOGE | DOWN | 0.56 | 0.36 | -2.35 |

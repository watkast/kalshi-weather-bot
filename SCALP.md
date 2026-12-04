# Range-Scalp Bot

*Updated Fri Dec 04 22:38 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 78992 | 68912 | 10080 (177) | 7 | $-21359.59 | -4.3% |
| **+10¢** | 58748 | 46951 | 11797 (223) | 8 | $-20169.72 | -5.5% |
| **+15¢** | 49203 | 36504 | 12699 (284) | 9 | $-18120.08 | -5.9% |
| **+20¢** | 43786 | 30419 | 13367 (357) | 9 | $-16428.11 | -6.0% |
| **+10¢ (15¢ stop)** | 96081 | 95845 | 236 (139) | 6 | $-35655.18 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-04 22:38 | +10 stop | NEAR | UP | 0.50 | open |  |
| 12-04 22:38 | +10 | NEAR | UP | 0.50 | open |  |
| 12-04 22:38 | +5 | NEAR | UP | 0.50 | open |  |
| 12-04 22:38 | +10 stop | ZEC | UP | 0.57 | open |  |
| 12-04 22:38 | +10 stop | ETH | DOWN | 0.60 | open |  |
| 12-04 22:37 | +10 stop | SOL | UP | 0.62 | open |  |
| 12-04 22:37 | +10 stop | DOGE | DOWN | 0.57 | 0.72 | 1.17 |
| 12-04 22:37 | +10 | DOGE | DOWN | 0.57 | 0.72 | 1.17 |
| 12-04 22:37 | +5 | DOGE | DOWN | 0.57 | 0.72 | 1.17 |
| 12-04 22:37 | +10 stop | BNB | DOWN | 0.63 | open |  |
| 12-04 22:37 | +10 | BNB | DOWN | 0.62 | open |  |
| 12-04 22:37 | +5 | BNB | DOWN | 0.62 | 0.71 | 0.58 |
| 12-04 22:36 | +10 stop | ZEC | UP | 0.56 | 0.69 | 0.97 |
| 12-04 22:36 | +10 stop | DOGE | DOWN | 0.55 | 0.65 | 0.66 |
| 12-04 22:36 | +10 | DOGE | DOWN | 0.55 | 0.65 | 0.66 |
| 12-04 22:36 | +5 | DOGE | DOWN | 0.55 | 0.65 | 0.66 |
| 12-04 22:36 | +10 stop | HYPE | UP | 0.68 | open |  |
| 12-04 22:36 | +20 | HYPE | UP | 0.68 | open |  |
| 12-04 22:36 | +15 | HYPE | UP | 0.68 | open |  |
| 12-04 22:36 | +10 | HYPE | UP | 0.68 | open |  |
| 12-04 22:36 | +5 | HYPE | UP | 0.68 | open |  |
| 12-04 22:36 | +10 stop | BTC | DOWN | 0.64 | 0.79 | 1.21 |
| 12-04 22:36 | +10 stop | SOL | UP | 0.62 | 0.45 | -2.05 |
| 12-04 22:36 | +15 | SOL | UP | 0.63 | open |  |
| 12-04 22:36 | +10 | SOL | UP | 0.63 | open |  |
| 12-04 22:36 | +5 | SOL | UP | 0.63 | open |  |
| 12-04 22:36 | +10 stop | DOGE | UP | 0.44 | 0.58 | 1.04 |
| 12-04 22:36 | +10 | DOGE | UP | 0.44 | 0.58 | 1.04 |
| 12-04 22:36 | +5 | DOGE | UP | 0.44 | 0.58 | 1.04 |
| 12-04 22:36 | +10 stop | BTC | UP | 0.38 | 0.60 | 1.86 |
| 12-04 22:36 | +10 stop | BNB | UP | 0.48 | 0.63 | 1.15 |
| 12-04 22:36 | +10 | BNB | UP | 0.49 | 0.63 | 1.05 |
| 12-04 22:36 | +5 | BNB | UP | 0.49 | 0.63 | 1.05 |
| 12-04 22:35 | +10 stop | ZEC | UP | 0.70 | 0.54 | -1.91 |
| 12-04 22:35 | +10 | ZEC | UP | 0.69 | open |  |
| 12-04 22:35 | +5 | ZEC | UP | 0.68 | open |  |
| 12-04 22:35 | +10 stop | ETH | UP | 0.61 | 0.44 | -2.05 |
| 12-04 22:35 | +10 | ETH | UP | 0.61 | open |  |
| 12-04 22:35 | +5 | ETH | UP | 0.62 | open |  |
| 12-04 22:35 | +10 stop | BNB | UP | 0.51 | 0.61 | 0.65 |

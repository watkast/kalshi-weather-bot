# Range-Scalp Bot

*Updated Sun Dec 20 17:54 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 93543 | 81587 | 11956 (246) | 4 | $-25166.53 | -4.3% |
| **+10¢** | 69346 | 55353 | 13993 (303) | 4 | $-23819.43 | -5.5% |
| **+15¢** | 58041 | 42987 | 15054 (385) | 4 | $-21373.76 | -5.9% |
| **+20¢** | 51624 | 35804 | 15820 (470) | 4 | $-19214.07 | -5.9% |
| **+10¢ (15¢ stop)** | 113070 | 112743 | 327 (197) | 4 | $-40890.09 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-20 17:53 | +10 stop | NEAR | UP | 0.71 | open |  |
| 12-20 17:53 | +10 stop | NEAR | DOWN | 0.66 | 0.44 | -2.54 |
| 12-20 17:52 | +10 stop | DOGE | DOWN | 0.60 | open |  |
| 12-20 17:52 | +5 | DOGE | DOWN | 0.61 | open |  |
| 12-20 17:51 | +10 stop | ZEC | DOWN | 0.53 | open |  |
| 12-20 17:51 | +15 | ZEC | DOWN | 0.53 | open |  |
| 12-20 17:51 | +10 | ZEC | DOWN | 0.53 | open |  |
| 12-20 17:51 | +10 stop | ETH | DOWN | 0.71 | open |  |
| 12-20 17:51 | +20 | ETH | DOWN | 0.71 | open |  |
| 12-20 17:51 | +15 | ETH | DOWN | 0.71 | open |  |
| 12-20 17:51 | +10 | ETH | DOWN | 0.71 | open |  |
| 12-20 17:51 | +5 | ETH | DOWN | 0.71 | open |  |
| 12-20 17:50 | +5 | NEAR | DOWN | 0.70 | open |  |
| 12-20 17:50 | +5 | ZEC | DOWN | 0.71 | open |  |
| 12-20 17:49 | +5 | DOGE | DOWN | 0.67 | 0.74 | 0.40 |
| 12-20 17:49 | +5 | HYPE | UP | 0.70 | 0.81 | 0.84 |
| 12-20 17:48 | +5 | ZEC | DOWN | 0.69 | 0.76 | 0.42 |
| 12-20 17:48 | +10 stop | DOGE | DOWN | 0.61 | 0.74 | 0.99 |
| 12-20 17:48 | +5 | DOGE | DOWN | 0.61 | 0.67 | 0.27 |
| 12-20 17:48 | +5 | ETH | DOWN | 0.70 | 0.75 | 0.21 |
| 12-20 17:48 | +10 stop | SOL | DOWN | 0.68 | 0.80 | 0.92 |
| 12-20 17:48 | +20 | SOL | DOWN | 0.68 | 0.92 | 2.15 |
| 12-20 17:48 | +15 | SOL | DOWN | 0.68 | 0.92 | 2.15 |
| 12-20 17:48 | +10 | SOL | DOWN | 0.68 | 0.80 | 0.92 |
| 12-20 17:48 | +5 | SOL | DOWN | 0.68 | 0.73 | 0.20 |
| 12-20 17:48 | +10 stop | NEAR | DOWN | 0.68 | 0.47 | -2.44 |
| 12-20 17:48 | +20 | NEAR | DOWN | 0.68 | open |  |
| 12-20 17:48 | +15 | NEAR | DOWN | 0.68 | open |  |
| 12-20 17:48 | +10 | NEAR | DOWN | 0.68 | open |  |
| 12-20 17:48 | +5 | NEAR | DOWN | 0.68 | 0.73 | 0.20 |
| 12-20 17:47 | +10 stop | BNB | DOWN | 0.65 | 0.79 | 1.12 |
| 12-20 17:47 | +20 | BNB | DOWN | 0.65 | 0.89 | 2.17 |
| 12-20 17:47 | +15 | BNB | DOWN | 0.65 | 0.83 | 1.54 |
| 12-20 17:47 | +10 | BNB | DOWN | 0.65 | 0.79 | 1.12 |
| 12-20 17:47 | +5 | BNB | DOWN | 0.65 | 0.70 | 0.19 |
| 12-20 17:46 | +10 stop | DOGE | UP | 0.54 | 0.38 | -1.95 |
| 12-20 17:46 | +20 | DOGE | UP | 0.54 | open |  |
| 12-20 17:46 | +15 | DOGE | UP | 0.54 | open |  |
| 12-20 17:46 | +10 | DOGE | UP | 0.54 | open |  |
| 12-20 17:46 | +5 | DOGE | UP | 0.54 | 0.59 | 0.15 |

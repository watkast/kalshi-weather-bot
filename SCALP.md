# Range-Scalp Bot

*Updated Thu Dec 03 23:36 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 78182 | 68185 | 9997 (176) | 6 | $-21260.13 | -4.3% |
| **+10¢** | 58160 | 46467 | 11693 (223) | 6 | $-20028.49 | -5.5% |
| **+15¢** | 48717 | 36123 | 12594 (284) | 7 | $-18050.46 | -5.9% |
| **+20¢** | 43353 | 30098 | 13255 (355) | 7 | $-16390.20 | -6.0% |
| **+10¢ (15¢ stop)** | 95186 | 94953 | 233 (138) | 2 | $-35421.49 | -6.0% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-03 23:35 | +10 stop | DOGE | UP | 0.71 | open |  |
| 12-03 23:35 | +5 | SOL | UP | 0.56 | 0.63 | 0.35 |
| 12-03 23:34 | +15 | ETH | UP | 0.66 | 0.85 | 1.65 |
| 12-03 23:34 | +5 | ETH | UP | 0.66 | 0.74 | 0.50 |
| 12-03 23:34 | +10 stop | SOL | UP | 0.51 | 0.63 | 0.85 |
| 12-03 23:34 | +20 | SOL | UP | 0.51 | open |  |
| 12-03 23:34 | +15 | SOL | UP | 0.51 | open |  |
| 12-03 23:34 | +10 | SOL | UP | 0.51 | 0.63 | 0.85 |
| 12-03 23:34 | +5 | SOL | UP | 0.51 | 0.56 | 0.14 |
| 12-03 23:34 | +10 stop | ETH | UP | 0.71 | 0.85 | 1.16 |
| 12-03 23:34 | +10 | ETH | UP | 0.71 | 0.85 | 1.16 |
| 12-03 23:33 | +10 stop | BNB | UP | 0.57 | 0.69 | 0.87 |
| 12-03 23:33 | +5 | ETH | UP | 0.66 | 0.71 | 0.19 |
| 12-03 23:33 | +10 stop | XRP | UP | 0.64 | 0.75 | 0.79 |
| 12-03 23:33 | +10 stop | BTC | UP | 0.61 | 0.73 | 0.89 |
| 12-03 23:33 | +10 stop | ZEC | UP | 0.57 | open |  |
| 12-03 23:33 | +10 stop | DOGE | UP | 0.54 | 0.65 | 0.76 |
| 12-03 23:31 | +10 stop | HYPE | UP | 0.60 | 0.73 | 0.99 |
| 12-03 23:31 | +10 stop | ETH | UP | 0.55 | 0.67 | 0.86 |
| 12-03 23:31 | +20 | ETH | UP | 0.55 | 0.75 | 1.68 |
| 12-03 23:31 | +15 | ETH | UP | 0.55 | 0.71 | 1.27 |
| 12-03 23:31 | +10 | ETH | UP | 0.55 | 0.67 | 0.86 |
| 12-03 23:31 | +5 | ETH | UP | 0.55 | 0.62 | 0.35 |
| 12-03 23:31 | +10 stop | NEAR | UP | 0.60 | 0.73 | 0.99 |
| 12-03 23:31 | +20 | NEAR | UP | 0.60 | 0.83 | 2.03 |
| 12-03 23:31 | +15 | NEAR | UP | 0.61 | 0.76 | 1.20 |
| 12-03 23:31 | +10 | NEAR | UP | 0.61 | 0.73 | 0.89 |
| 12-03 23:31 | +5 | NEAR | UP | 0.61 | 0.68 | 0.37 |
| 12-03 23:31 | +10 stop | BTC | DOWN | 0.58 | 0.39 | -2.25 |
| 12-03 23:31 | +20 | BTC | DOWN | 0.58 | open |  |
| 12-03 23:31 | +15 | BTC | DOWN | 0.58 | open |  |
| 12-03 23:31 | +10 | BTC | DOWN | 0.58 | open |  |
| 12-03 23:31 | +5 | BTC | DOWN | 0.58 | open |  |
| 12-03 23:31 | +10 stop | XRP | DOWN | 0.56 | 0.37 | -2.25 |
| 12-03 23:31 | +20 | XRP | DOWN | 0.56 | open |  |
| 12-03 23:31 | +15 | XRP | DOWN | 0.56 | open |  |
| 12-03 23:31 | +10 | XRP | DOWN | 0.56 | open |  |
| 12-03 23:31 | +5 | XRP | DOWN | 0.56 | open |  |
| 12-03 23:31 | +10 stop | DOGE | DOWN | 0.67 | 0.51 | -1.94 |
| 12-03 23:31 | +20 | DOGE | DOWN | 0.67 | open |  |

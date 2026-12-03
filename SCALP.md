# Range-Scalp Bot

*Updated Thu Dec 03 23:56 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 78208 | 68205 | 10003 (176) | 6 | $-21289.13 | -4.3% |
| **+10¢** | 58176 | 46477 | 11699 (223) | 7 | $-20055.08 | -5.5% |
| **+15¢** | 48731 | 36131 | 12600 (284) | 7 | $-18076.20 | -5.9% |
| **+20¢** | 43366 | 30105 | 13261 (355) | 7 | $-16414.13 | -6.0% |
| **+10¢ (15¢ stop)** | 95216 | 94983 | 233 (138) | 6 | $-35448.29 | -6.0% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-03 23:55 | +10 stop | HYPE | DOWN | 0.61 | open |  |
| 12-03 23:55 | +20 | HYPE | DOWN | 0.62 | open |  |
| 12-03 23:55 | +15 | HYPE | DOWN | 0.62 | open |  |
| 12-03 23:55 | +10 | HYPE | DOWN | 0.62 | open |  |
| 12-03 23:55 | +5 | HYPE | DOWN | 0.62 | open |  |
| 12-03 23:55 | +10 stop | SOL | DOWN | 0.67 | open |  |
| 12-03 23:55 | +20 | SOL | DOWN | 0.68 | open |  |
| 12-03 23:55 | +15 | SOL | DOWN | 0.68 | open |  |
| 12-03 23:55 | +10 | SOL | DOWN | 0.68 | open |  |
| 12-03 23:55 | +5 | SOL | DOWN | 0.68 | open |  |
| 12-03 23:55 | +10 stop | ETH | DOWN | 0.67 | open |  |
| 12-03 23:55 | +20 | ETH | DOWN | 0.69 | open |  |
| 12-03 23:55 | +15 | ETH | DOWN | 0.69 | open |  |
| 12-03 23:55 | +10 | ETH | DOWN | 0.68 | open |  |
| 12-03 23:55 | +5 | ETH | DOWN | 0.68 | open |  |
| 12-03 23:55 | +10 stop | DOGE | UP | 0.65 | open |  |
| 12-03 23:55 | +5 | DOGE | UP | 0.65 | 0.73 | 0.50 |
| 12-03 23:55 | +10 | BNB | DOWN | 0.55 | open |  |
| 12-03 23:54 | +10 stop | BNB | DOWN | 0.59 | open |  |
| 12-03 23:54 | +5 | DOGE | UP | 0.51 | 0.59 | 0.45 |
| 12-03 23:53 | +10 stop | ZEC | UP | 0.58 | open |  |
| 12-03 23:53 | +10 stop | BNB | UP | 0.60 | 0.41 | -2.24 |
| 12-03 23:53 | +10 stop | ETH | UP | 0.64 | 0.30 | -3.72 |
| 12-03 23:51 | +10 stop | HYPE | DOWN | 0.62 | 0.77 | 1.20 |
| 12-03 23:51 | +5 | HYPE | DOWN | 0.68 | 0.77 | 0.61 |
| 12-03 23:50 | +10 stop | ZEC | UP | 0.70 | 0.53 | -2.03 |
| 12-03 23:50 | +10 stop | DOGE | UP | 0.70 | 0.50 | -2.33 |
| 12-03 23:50 | +10 stop | BTC | UP | 0.71 | 0.82 | 0.84 |
| 12-03 23:50 | +5 | BNB | UP | 0.68 | open |  |
| 12-03 23:50 | +5 | DOGE | UP | 0.69 | 0.79 | 0.73 |
| 12-03 23:49 | +10 stop | HYPE | DOWN | 0.57 | 0.67 | 0.66 |
| 12-03 23:49 | +20 | HYPE | DOWN | 0.56 | 0.77 | 1.74 |
| 12-03 23:49 | +15 | HYPE | DOWN | 0.57 | 0.77 | 1.69 |
| 12-03 23:49 | +10 | HYPE | DOWN | 0.58 | 0.77 | 1.59 |
| 12-03 23:49 | +5 | HYPE | DOWN | 0.58 | 0.65 | 0.36 |
| 12-03 23:49 | +10 stop | SOL | UP | 0.61 | 0.34 | -3.03 |
| 12-03 23:49 | +10 stop | XRP | DOWN | 0.69 | 0.85 | 1.36 |
| 12-03 23:49 | +15 | XRP | DOWN | 0.69 | 0.85 | 1.36 |
| 12-03 23:49 | +10 | XRP | DOWN | 0.69 | 0.85 | 1.36 |
| 12-03 23:49 | +5 | XRP | DOWN | 0.69 | 0.85 | 1.36 |

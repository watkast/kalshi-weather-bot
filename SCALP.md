# Range-Scalp Bot

*Updated Thu Dec 31 19:09 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 108501 | 94667 | 13834 (284) | 3 | $-29094.74 | -4.3% |
| **+10¢** | 80195 | 63976 | 16219 (355) | 5 | $-27739.17 | -5.5% |
| **+15¢** | 67055 | 49620 | 17435 (447) | 5 | $-24897.98 | -5.9% |
| **+20¢** | 59656 | 41323 | 18333 (550) | 6 | $-22359.77 | -6.0% |
| **+10¢ (15¢ stop)** | 130408 | 130018 | 390 (235) | 4 | $-46073.71 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-31 19:09 | +5 | HYPE | UP | 0.53 | 0.66 | 0.97 |
| 12-31 19:09 | +10 stop | XRP | UP | 0.59 | open |  |
| 12-31 19:09 | +5 | BNB | DOWN | 0.62 | 0.67 | 0.17 |
| 12-31 19:08 | +10 stop | HYPE | UP | 0.63 | open |  |
| 12-31 19:08 | +5 | HYPE | UP | 0.63 | 0.68 | 0.17 |
| 12-31 19:08 | +10 stop | BNB | DOWN | 0.67 | open |  |
| 12-31 19:08 | +20 | BNB | DOWN | 0.67 | open |  |
| 12-31 19:08 | +15 | BNB | DOWN | 0.66 | open |  |
| 12-31 19:08 | +10 | BNB | DOWN | 0.66 | open |  |
| 12-31 19:08 | +5 | BNB | DOWN | 0.66 | 0.72 | 0.29 |
| 12-31 19:08 | +10 stop | XRP | UP | 0.49 | 0.63 | 1.05 |
| 12-31 19:07 | +10 stop | DOGE | UP | 0.71 | open |  |
| 12-31 19:07 | +10 stop | SOL | UP | 0.69 | 0.79 | 0.73 |
| 12-31 19:07 | +10 | SOL | UP | 0.69 | 0.79 | 0.73 |
| 12-31 19:07 | +10 stop | NEAR | DOWN | 0.68 | 0.53 | -1.84 |
| 12-31 19:07 | +20 | NEAR | DOWN | 0.68 | open |  |
| 12-31 19:07 | +15 | NEAR | DOWN | 0.68 | open |  |
| 12-31 19:07 | +10 | NEAR | DOWN | 0.68 | open |  |
| 12-31 19:07 | +5 | NEAR | DOWN | 0.67 | open |  |
| 12-31 19:07 | +5 | SOL | UP | 0.66 | 0.72 | 0.29 |
| 12-31 19:06 | +5 | XRP | DOWN | 0.57 | open |  |
| 12-31 19:06 | +10 stop | HYPE | DOWN | 0.55 | 0.68 | 0.96 |
| 12-31 19:06 | +5 | HYPE | DOWN | 0.55 | 0.68 | 0.96 |
| 12-31 19:06 | +20 | XRP | DOWN | 0.57 | open |  |
| 12-31 19:06 | +5 | XRP | DOWN | 0.57 | 0.62 | 0.15 |
| 12-31 19:06 | +10 stop | DOGE | DOWN | 0.65 | 0.46 | -2.24 |
| 12-31 19:06 | +15 | DOGE | DOWN | 0.65 | open |  |
| 12-31 19:06 | +10 | DOGE | DOWN | 0.65 | open |  |
| 12-31 19:06 | +5 | DOGE | DOWN | 0.65 | open |  |
| 12-31 19:05 | +10 stop | BTC | UP | 0.67 | 0.81 | 1.13 |
| 12-31 19:05 | +10 | BTC | UP | 0.67 | 0.81 | 1.13 |
| 12-31 19:05 | +5 | BTC | UP | 0.68 | 0.76 | 0.51 |
| 12-31 19:05 | +5 | HYPE | UP | 0.36 | 0.57 | 1.76 |
| 12-31 19:05 | +10 stop | ZEC | DOWN | 0.69 | 0.79 | 0.73 |
| 12-31 19:04 | +10 stop | XRP | DOWN | 0.69 | 0.50 | -2.23 |
| 12-31 19:04 | +15 | XRP | DOWN | 0.69 | open |  |
| 12-31 19:04 | +10 | XRP | DOWN | 0.69 | open |  |
| 12-31 19:04 | +5 | XRP | DOWN | 0.69 | 0.75 | 0.31 |
| 12-31 19:04 | +5 | SOL | UP | 0.52 | 0.62 | 0.65 |
| 12-31 19:04 | +10 stop | SOL | UP | 0.53 | 0.65 | 0.90 |

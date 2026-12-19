# Range-Scalp Bot

*Updated Sat Dec 19 04:16 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 91009 | 79403 | 11606 (235) | 0 | $-24337.06 | -4.3% |
| **+10¢** | 67485 | 53909 | 13576 (292) | 2 | $-22871.25 | -5.4% |
| **+15¢** | 56495 | 41879 | 14616 (373) | 2 | $-20536.78 | -5.8% |
| **+20¢** | 50270 | 34907 | 15363 (457) | 2 | $-18383.72 | -5.8% |
| **+10¢ (15¢ stop)** | 110046 | 109737 | 309 (188) | 2 | $-39864.13 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-19 04:16 | +10 stop | ZEC | UP | 0.62 | open |  |
| 12-19 04:16 | +20 | ZEC | UP | 0.62 | open |  |
| 12-19 04:16 | +15 | ZEC | UP | 0.62 | open |  |
| 12-19 04:16 | +10 | ZEC | UP | 0.62 | open |  |
| 12-19 04:16 | +5 | ZEC | UP | 0.62 | 0.67 | 0.17 |
| 12-19 04:15 | +10 stop | ETH | UP | 0.47 | open |  |
| 12-19 04:15 | +20 | ETH | UP | 0.47 | open |  |
| 12-19 04:15 | +15 | ETH | UP | 0.47 | open |  |
| 12-19 04:15 | +10 | ETH | UP | 0.47 | open |  |
| 12-19 04:15 | +5 | ETH | UP | 0.48 | 0.56 | 0.44 |
| 12-19 04:13 | +10 stop | DOGE | UP | 0.28 | 0.60 | 2.90 |
| 12-19 04:13 | +10 stop | NEAR | UP | 0.65 | 0.49 | -1.94 |
| 12-19 04:13 | +10 | NEAR | UP | 0.65 | no | -6.66 |
| 12-19 04:13 | +5 | NEAR | UP | 0.65 | no | -6.66 |
| 12-19 04:13 | +10 stop | SOL | DOWN | 0.59 | 0.97 | 3.63 |
| 12-19 04:12 | +10 stop | DOGE | UP | 0.66 | 0.46 | -2.34 |
| 12-19 04:11 | +10 stop | DOGE | UP | 0.54 | 0.67 | 0.96 |
| 12-19 04:10 | +10 stop | SOL | UP | 0.69 | 0.49 | -2.33 |
| 12-19 04:10 | +10 stop | NEAR | DOWN | 0.56 | 0.35 | -2.44 |
| 12-19 04:10 | +5 | NEAR | DOWN | 0.56 | 0.62 | 0.25 |
| 12-19 04:09 | +10 stop | DOGE | DOWN | 0.61 | 0.37 | -2.74 |
| 12-19 04:09 | +20 | DOGE | DOWN | 0.61 | 0.89 | 2.56 |
| 12-19 04:09 | +15 | DOGE | DOWN | 0.61 | 0.89 | 2.56 |
| 12-19 04:09 | +10 | DOGE | DOWN | 0.61 | 0.75 | 1.09 |
| 12-19 04:09 | +5 | DOGE | DOWN | 0.61 | 0.75 | 1.09 |
| 12-19 04:08 | +5 | ZEC | DOWN | 0.63 | yes | -6.47 |
| 12-19 04:08 | +10 stop | SOL | DOWN | 0.64 | 0.49 | -1.85 |
| 12-19 04:07 | +10 stop | XRP | DOWN | 0.54 | 0.34 | -2.34 |
| 12-19 04:07 | +10 stop | BNB | UP | 0.68 | 0.83 | 1.24 |
| 12-19 04:07 | +20 | BNB | UP | 0.68 | 0.95 | 2.54 |
| 12-19 04:07 | +15 | BNB | UP | 0.67 | 0.83 | 1.34 |
| 12-19 04:07 | +10 | BNB | UP | 0.67 | 0.83 | 1.34 |
| 12-19 04:07 | +5 | BNB | UP | 0.67 | 0.75 | 0.50 |
| 12-19 04:07 | +10 stop | ZEC | DOWN | 0.63 | 0.37 | -2.92 |
| 12-19 04:07 | +5 | ZEC | DOWN | 0.63 | 0.68 | 0.19 |
| 12-19 04:06 | +10 | BTC | UP | 0.69 | 0.84 | 1.25 |
| 12-19 04:06 | +10 stop | SOL | DOWN | 0.58 | 0.69 | 0.77 |
| 12-19 04:06 | +20 | XRP | UP | 0.67 | 0.89 | 1.97 |
| 12-19 04:06 | +15 | XRP | UP | 0.67 | 0.84 | 1.44 |
| 12-19 04:06 | +5 | XRP | UP | 0.68 | 0.75 | 0.40 |

# Range-Scalp Bot

*Updated Wed Dec 30 23:55 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 107477 | 93767 | 13710 (283) | 0 | $-28844.18 | -4.3% |
| **+10¢** | 79455 | 63384 | 16071 (352) | 1 | $-27485.67 | -5.5% |
| **+15¢** | 66451 | 49175 | 17276 (443) | 1 | $-24637.37 | -5.9% |
| **+20¢** | 59137 | 40970 | 18167 (545) | 2 | $-22129.70 | -6.0% |
| **+10¢ (15¢ stop)** | 129268 | 128880 | 388 (233) | 0 | $-45722.39 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-30 23:53 | +10 stop | XRP | UP | 0.68 | 0.85 | 1.45 |
| 12-30 23:53 | +20 | XRP | UP | 0.68 | open |  |
| 12-30 23:53 | +15 | XRP | UP | 0.68 | 0.85 | 1.45 |
| 12-30 23:53 | +10 | XRP | UP | 0.68 | 0.85 | 1.45 |
| 12-30 23:53 | +5 | XRP | UP | 0.68 | 0.73 | 0.20 |
| 12-30 23:53 | +10 stop | NEAR | UP | 0.23 | 0.55 | 2.89 |
| 12-30 23:53 | +20 | NEAR | UP | 0.23 | 0.55 | 2.89 |
| 12-30 23:53 | +15 | NEAR | UP | 0.23 | 0.55 | 2.89 |
| 12-30 23:53 | +10 | NEAR | UP | 0.23 | 0.55 | 2.89 |
| 12-30 23:53 | +5 | NEAR | UP | 0.23 | 0.55 | 2.89 |
| 12-30 23:51 | +5 | ZEC | DOWN | 0.53 | 0.62 | 0.55 |
| 12-30 23:49 | +10 stop | ZEC | DOWN | 0.54 | 0.64 | 0.65 |
| 12-30 23:49 | +5 | ZEC | DOWN | 0.53 | 0.58 | 0.14 |
| 12-30 23:48 | +10 stop | ZEC | UP | 0.60 | 0.37 | -2.64 |
| 12-30 23:48 | +20 | ZEC | UP | 0.60 | open |  |
| 12-30 23:48 | +15 | ZEC | UP | 0.60 | open |  |
| 12-30 23:48 | +10 | ZEC | UP | 0.60 | open |  |
| 12-30 23:48 | +5 | ZEC | UP | 0.60 | 0.65 | 0.17 |
| 12-30 23:46 | +10 stop | HYPE | UP | 0.66 | 0.77 | 0.81 |
| 12-30 23:46 | +20 | HYPE | UP | 0.66 | 0.90 | 2.18 |
| 12-30 23:46 | +15 | HYPE | UP | 0.66 | 0.84 | 1.54 |
| 12-30 23:46 | +10 | HYPE | UP | 0.66 | 0.77 | 0.81 |
| 12-30 23:46 | +5 | HYPE | UP | 0.67 | 0.77 | 0.72 |
| 12-30 23:45 | +10 stop | NEAR | UP | 0.66 | 0.79 | 1.02 |
| 12-30 23:45 | +20 | NEAR | UP | 0.66 | 0.86 | 1.75 |
| 12-30 23:45 | +15 | NEAR | UP | 0.66 | 0.86 | 1.75 |
| 12-30 23:45 | +10 | NEAR | UP | 0.67 | 0.79 | 0.93 |
| 12-30 23:45 | +5 | NEAR | UP | 0.67 | 0.79 | 0.93 |
| 12-30 23:44 | +10 stop | BNB | DOWN | 0.56 | 0.68 | 0.86 |
| 12-30 23:43 | +10 stop | BNB | DOWN | 0.25 | 0.40 | 1.19 |
| 12-30 23:42 | +10 stop | BNB | DOWN | 0.54 | 0.68 | 1.06 |
| 12-30 23:42 | +20 | BNB | DOWN | 0.52 | yes | -5.38 |
| 12-30 23:42 | +15 | BNB | DOWN | 0.68 | yes | -6.96 |
| 12-30 23:42 | +10 | BNB | DOWN | 0.67 | yes | -6.86 |
| 12-30 23:42 | +5 | BNB | DOWN | 0.67 | yes | -6.86 |
| 12-30 23:40 | +10 stop | NEAR | UP | 0.66 | 0.50 | -1.94 |
| 12-30 23:40 | +20 | NEAR | UP | 0.66 | no | -6.76 |
| 12-30 23:40 | +15 | NEAR | UP | 0.67 | no | -6.86 |
| 12-30 23:40 | +10 | NEAR | UP | 0.68 | no | -6.96 |
| 12-30 23:40 | +5 | NEAR | UP | 0.67 | no | -6.86 |

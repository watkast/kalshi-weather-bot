# Range-Scalp Bot

*Updated Mon Dec 28 05:18 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 104262 | 90995 | 13267 (270) | 3 | $-27797.34 | -4.2% |
| **+10¢** | 77059 | 61504 | 15555 (329) | 4 | $-26558.46 | -5.5% |
| **+15¢** | 64454 | 47745 | 16709 (413) | 6 | $-23684.64 | -5.9% |
| **+20¢** | 57361 | 39778 | 17583 (513) | 6 | $-21302.49 | -5.9% |
| **+10¢ (15¢ stop)** | 125458 | 125091 | 367 (219) | 2 | $-44465.76 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-28 05:18 | +10 stop | BNB | UP | 0.46 | 0.56 | 0.64 |
| 12-28 05:17 | +10 stop | NEAR | DOWN | 0.61 | 0.71 | 0.68 |
| 12-28 05:17 | +20 | NEAR | DOWN | 0.61 | open |  |
| 12-28 05:17 | +15 | NEAR | DOWN | 0.61 | open |  |
| 12-28 05:17 | +10 | NEAR | DOWN | 0.61 | 0.71 | 0.68 |
| 12-28 05:17 | +5 | NEAR | DOWN | 0.61 | 0.71 | 0.68 |
| 12-28 05:16 | +10 stop | XRP | DOWN | 0.53 | open |  |
| 12-28 05:16 | +20 | XRP | DOWN | 0.53 | open |  |
| 12-28 05:16 | +15 | XRP | DOWN | 0.54 | open |  |
| 12-28 05:16 | +10 | XRP | DOWN | 0.54 | open |  |
| 12-28 05:16 | +5 | XRP | DOWN | 0.54 | 0.62 | 0.45 |
| 12-28 05:16 | +10 stop | BNB | DOWN | 0.59 | 0.44 | -1.85 |
| 12-28 05:16 | +20 | BNB | DOWN | 0.59 | open |  |
| 12-28 05:16 | +15 | BNB | DOWN | 0.59 | open |  |
| 12-28 05:16 | +10 | BNB | DOWN | 0.60 | open |  |
| 12-28 05:16 | +5 | BNB | DOWN | 0.61 | open |  |
| 12-28 05:16 | +10 stop | DOGE | DOWN | 0.62 | open |  |
| 12-28 05:16 | +20 | DOGE | DOWN | 0.62 | open |  |
| 12-28 05:16 | +15 | DOGE | DOWN | 0.62 | open |  |
| 12-28 05:16 | +10 | DOGE | DOWN | 0.62 | open |  |
| 12-28 05:16 | +5 | DOGE | DOWN | 0.62 | open |  |
| 12-28 05:16 | +10 stop | SOL | DOWN | 0.61 | 0.74 | 0.99 |
| 12-28 05:16 | +20 | SOL | DOWN | 0.61 | open |  |
| 12-28 05:16 | +15 | SOL | DOWN | 0.62 | open |  |
| 12-28 05:16 | +10 | SOL | DOWN | 0.62 | 0.74 | 0.89 |
| 12-28 05:16 | +5 | SOL | DOWN | 0.62 | 0.74 | 0.89 |
| 12-28 05:16 | +10 stop | ZEC | UP | 0.52 | 0.34 | -2.18 |
| 12-28 05:16 | +20 | ZEC | UP | 0.52 | open |  |
| 12-28 05:16 | +15 | ZEC | UP | 0.52 | open |  |
| 12-28 05:16 | +10 | ZEC | UP | 0.52 | open |  |
| 12-28 05:16 | +5 | ZEC | UP | 0.52 | open |  |
| 12-28 05:13 | +10 stop | SOL | DOWN | 0.47 | 0.62 | 1.15 |
| 12-28 05:13 | +10 stop | BTC | UP | 0.40 | 0.57 | 1.35 |
| 12-28 05:13 | +20 | BTC | UP | 0.40 | no | -4.17 |
| 12-28 05:13 | +15 | BTC | UP | 0.40 | 0.57 | 1.35 |
| 12-28 05:13 | +10 | BTC | UP | 0.44 | 0.57 | 0.94 |
| 12-28 05:13 | +5 | BTC | UP | 0.44 | 0.57 | 0.94 |
| 12-28 05:12 | +5 | SOL | UP | 0.41 | no | -4.27 |
| 12-28 05:12 | +5 | SOL | UP | 0.59 | 0.64 | 0.16 |
| 12-28 05:11 | +5 | DOGE | UP | 0.69 | 0.77 | 0.52 |

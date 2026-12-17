# Range-Scalp Bot

*Updated Thu Dec 17 01:12 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 87856 | 76605 | 11251 (224) | 2 | $-23841.83 | -4.3% |
| **+10¢** | 65209 | 52063 | 13146 (279) | 2 | $-22374.36 | -5.5% |
| **+15¢** | 54582 | 40432 | 14150 (353) | 3 | $-20175.38 | -5.9% |
| **+20¢** | 48575 | 33689 | 14886 (433) | 3 | $-18243.13 | -6.0% |
| **+10¢ (15¢ stop)** | 106382 | 106082 | 300 (182) | 0 | $-38777.47 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-17 01:10 | +5 | HYPE | DOWN | 0.59 | 0.71 | 0.88 |
| 12-17 01:09 | +10 stop | NEAR | DOWN | 0.59 | 0.74 | 1.19 |
| 12-17 01:09 | +10 stop | HYPE | DOWN | 0.60 | 0.71 | 0.78 |
| 12-17 01:09 | +15 | HYPE | DOWN | 0.60 | open |  |
| 12-17 01:09 | +10 | HYPE | DOWN | 0.60 | 0.71 | 0.78 |
| 12-17 01:09 | +5 | HYPE | DOWN | 0.60 | 0.66 | 0.27 |
| 12-17 01:09 | +10 stop | HYPE | UP | 0.44 | 0.59 | 1.15 |
| 12-17 01:09 | +15 | HYPE | UP | 0.43 | 0.59 | 1.25 |
| 12-17 01:09 | +10 | HYPE | UP | 0.42 | 0.59 | 1.35 |
| 12-17 01:09 | +5 | HYPE | UP | 0.43 | 0.59 | 1.25 |
| 12-17 01:08 | +10 stop | NEAR | UP | 0.63 | 0.38 | -2.84 |
| 12-17 01:08 | +20 | NEAR | UP | 0.63 | open |  |
| 12-17 01:08 | +15 | NEAR | UP | 0.63 | open |  |
| 12-17 01:08 | +10 | NEAR | UP | 0.63 | open |  |
| 12-17 01:08 | +5 | NEAR | UP | 0.63 | open |  |
| 12-17 01:08 | +10 stop | ZEC | UP | 0.57 | 0.40 | -2.05 |
| 12-17 01:08 | +20 | ZEC | UP | 0.57 | open |  |
| 12-17 01:08 | +15 | ZEC | UP | 0.57 | open |  |
| 12-17 01:08 | +10 | ZEC | UP | 0.59 | open |  |
| 12-17 01:08 | +5 | ZEC | UP | 0.59 | open |  |
| 12-17 01:02 | +5 | HYPE | UP | 0.66 | 0.74 | 0.50 |
| 12-17 01:02 | +10 stop | HYPE | UP | 0.63 | 0.74 | 0.79 |
| 12-17 01:02 | +20 | HYPE | UP | 0.63 | open |  |
| 12-17 01:02 | +15 | HYPE | UP | 0.63 | 0.79 | 1.31 |
| 12-17 01:02 | +10 | HYPE | UP | 0.63 | 0.74 | 0.79 |
| 12-17 01:02 | +5 | HYPE | UP | 0.63 | 0.68 | 0.17 |
| 12-17 00:56 | +10 stop | ZEC | DOWN | 0.63 | 0.78 | 1.20 |
| 12-17 00:55 | +10 stop | SOL | DOWN | 0.69 | 0.87 | 1.57 |
| 12-17 00:55 | +20 | SOL | DOWN | 0.69 | 0.93 | 2.22 |
| 12-17 00:55 | +15 | SOL | DOWN | 0.69 | 0.87 | 1.57 |
| 12-17 00:55 | +10 | SOL | DOWN | 0.69 | 0.87 | 1.57 |
| 12-17 00:55 | +5 | SOL | DOWN | 0.69 | 0.76 | 0.42 |
| 12-17 00:53 | +10 stop | ZEC | UP | 0.59 | 0.44 | -1.85 |
| 12-17 00:53 | +5 | ZEC | UP | 0.59 | no | -6.07 |
| 12-17 00:52 | +20 | ZEC | DOWN | 0.53 | 0.78 | 2.19 |
| 12-17 00:52 | +5 | ZEC | DOWN | 0.53 | 0.58 | 0.14 |
| 12-17 00:50 | +5 | ZEC | DOWN | 0.66 | 0.72 | 0.29 |
| 12-17 00:50 | +5 | SOL | DOWN | 0.65 | 0.74 | 0.60 |
| 12-17 00:50 | +10 stop | BNB | DOWN | 0.69 | 0.86 | 1.48 |
| 12-17 00:49 | +15 | ZEC | DOWN | 0.69 | 0.97 | 2.67 |

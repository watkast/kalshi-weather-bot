# Range-Scalp Bot

*Updated Thu Dec 03 01:10 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 77872 | 67914 | 9958 (173) | 6 | $-21211.12 | -4.3% |
| **+10¢** | 57937 | 46289 | 11648 (220) | 6 | $-19975.48 | -5.5% |
| **+15¢** | 48521 | 35979 | 12542 (280) | 7 | $-18001.66 | -5.9% |
| **+20¢** | 43170 | 29973 | 13197 (350) | 7 | $-16337.26 | -6.0% |
| **+10¢ (15¢ stop)** | 94817 | 94588 | 229 (138) | 2 | $-35262.58 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-03 01:10 | +10 stop | BTC | UP | 0.50 | 0.64 | 1.05 |
| 12-03 01:09 | +10 stop | DOGE | DOWN | 0.57 | open |  |
| 12-03 01:09 | +10 stop | BNB | UP | 0.62 | 0.73 | 0.79 |
| 12-03 01:09 | +20 | BNB | UP | 0.61 | open |  |
| 12-03 01:09 | +15 | BNB | UP | 0.61 | open |  |
| 12-03 01:09 | +10 | BNB | UP | 0.61 | 0.73 | 0.89 |
| 12-03 01:09 | +5 | BNB | UP | 0.61 | 0.68 | 0.37 |
| 12-03 01:08 | +10 stop | XRP | UP | 0.58 | open |  |
| 12-03 01:08 | +10 stop | NEAR | UP | 0.64 | 0.47 | -2.05 |
| 12-03 01:08 | +15 | NEAR | UP | 0.64 | open |  |
| 12-03 01:08 | +10 | NEAR | UP | 0.64 | open |  |
| 12-03 01:08 | +10 stop | BTC | UP | 0.65 | 0.47 | -2.14 |
| 12-03 01:08 | +10 stop | NEAR | UP | 0.54 | 0.69 | 1.17 |
| 12-03 01:08 | +15 | NEAR | UP | 0.54 | 0.69 | 1.17 |
| 12-03 01:08 | +10 | NEAR | UP | 0.54 | 0.69 | 1.17 |
| 12-03 01:07 | +10 stop | DOGE | UP | 0.63 | 0.45 | -2.15 |
| 12-03 01:07 | +15 | DOGE | UP | 0.63 | open |  |
| 12-03 01:07 | +10 | DOGE | UP | 0.63 | open |  |
| 12-03 01:07 | +5 | DOGE | UP | 0.63 | open |  |
| 12-03 01:07 | +5 | NEAR | UP | 0.69 | open |  |
| 12-03 01:07 | +10 stop | ZEC | DOWN | 0.69 | 0.86 | 1.46 |
| 12-03 01:07 | +10 stop | HYPE | DOWN | 0.49 | 0.34 | -1.84 |
| 12-03 01:06 | +10 stop | NEAR | UP | 0.53 | 0.68 | 1.16 |
| 12-03 01:06 | +15 | NEAR | UP | 0.53 | 0.68 | 1.16 |
| 12-03 01:06 | +10 | NEAR | UP | 0.53 | 0.68 | 1.16 |
| 12-03 01:06 | +5 | NEAR | UP | 0.53 | 0.60 | 0.35 |
| 12-03 01:06 | +10 stop | ZEC | UP | 0.61 | 0.33 | -3.13 |
| 12-03 01:06 | +10 | ZEC | UP | 0.61 | open |  |
| 12-03 01:06 | +5 | ZEC | UP | 0.60 | open |  |
| 12-03 01:05 | +5 | HYPE | UP | 0.62 | open |  |
| 12-03 01:05 | +10 stop | HYPE | UP | 0.57 | 0.42 | -1.86 |
| 12-03 01:05 | +5 | HYPE | UP | 0.57 | 0.65 | 0.46 |
| 12-03 01:03 | +10 stop | XRP | UP | 0.69 | 0.48 | -2.43 |
| 12-03 01:03 | +20 | XRP | UP | 0.69 | open |  |
| 12-03 01:03 | +15 | XRP | UP | 0.69 | open |  |
| 12-03 01:03 | +10 | XRP | UP | 0.69 | open |  |
| 12-03 01:03 | +5 | XRP | UP | 0.69 | open |  |
| 12-03 01:02 | +10 stop | ZEC | UP | 0.69 | 0.79 | 0.73 |
| 12-03 01:02 | +20 | ZEC | UP | 0.69 | open |  |
| 12-03 01:02 | +15 | ZEC | UP | 0.69 | open |  |

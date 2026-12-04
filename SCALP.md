# Range-Scalp Bot

*Updated Fri Dec 04 00:27 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 78252 | 68246 | 10006 (176) | 2 | $-21284.43 | -4.3% |
| **+10¢** | 58208 | 46506 | 11702 (223) | 2 | $-20045.15 | -5.5% |
| **+15¢** | 48758 | 36156 | 12602 (284) | 2 | $-18053.00 | -5.9% |
| **+20¢** | 43389 | 30125 | 13264 (355) | 2 | $-16392.00 | -6.0% |
| **+10¢ (15¢ stop)** | 95261 | 95028 | 233 (138) | 0 | $-35472.88 | -6.0% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-04 00:23 | +15 | ZEC | UP | 0.51 | 0.70 | 1.57 |
| 12-04 00:23 | +10 | ZEC | UP | 0.51 | 0.61 | 0.65 |
| 12-04 00:22 | +10 stop | ZEC | UP | 0.65 | 0.49 | -1.94 |
| 12-04 00:20 | +5 | BTC | UP | 0.63 | 0.70 | 0.38 |
| 12-04 00:19 | +10 stop | NEAR | UP | 0.66 | 0.78 | 0.94 |
| 12-04 00:19 | +10 | NEAR | UP | 0.64 | 0.78 | 1.06 |
| 12-04 00:19 | +5 | NEAR | UP | 0.64 | 0.78 | 1.06 |
| 12-04 00:19 | +10 stop | BNB | UP | 0.64 | 0.80 | 1.32 |
| 12-04 00:19 | +5 | SOL | UP | 0.69 | 0.74 | 0.21 |
| 12-04 00:19 | +10 stop | ZEC | DOWN | 0.69 | 0.47 | -2.53 |
| 12-04 00:19 | +5 | ZEC | DOWN | 0.69 | open |  |
| 12-04 00:18 | +5 | NEAR | UP | 0.63 | 0.70 | 0.38 |
| 12-04 00:18 | +10 stop | BNB | UP | 0.64 | 0.49 | -1.85 |
| 12-04 00:18 | +10 stop | HYPE | DOWN | 0.50 | 0.30 | -2.33 |
| 12-04 00:18 | +20 | HYPE | DOWN | 0.50 | open |  |
| 12-04 00:18 | +15 | HYPE | DOWN | 0.50 | open |  |
| 12-04 00:18 | +10 | HYPE | DOWN | 0.52 | open |  |
| 12-04 00:18 | +5 | HYPE | DOWN | 0.52 | open |  |
| 12-04 00:18 | +5 | ZEC | DOWN | 0.53 | 0.65 | 0.86 |
| 12-04 00:17 | +10 stop | BTC | DOWN | 0.46 | 0.29 | -2.03 |
| 12-04 00:17 | +20 | BTC | DOWN | 0.46 | open |  |
| 12-04 00:17 | +15 | BTC | DOWN | 0.46 | open |  |
| 12-04 00:17 | +10 | BTC | DOWN | 0.46 | open |  |
| 12-04 00:17 | +5 | BTC | DOWN | 0.46 | 0.54 | 0.44 |
| 12-04 00:17 | +10 stop | NEAR | UP | 0.60 | 0.70 | 0.68 |
| 12-04 00:17 | +20 | NEAR | UP | 0.60 | 0.84 | 2.13 |
| 12-04 00:17 | +15 | NEAR | UP | 0.60 | 0.78 | 1.50 |
| 12-04 00:17 | +10 | NEAR | UP | 0.60 | 0.70 | 0.68 |
| 12-04 00:17 | +5 | NEAR | UP | 0.59 | 0.66 | 0.37 |
| 12-04 00:17 | +5 | DOGE | UP | 0.61 | 0.68 | 0.41 |
| 12-04 00:17 | +10 stop | ZEC | UP | 0.50 | 0.34 | -1.94 |
| 12-04 00:17 | +20 | ZEC | UP | 0.50 | 0.70 | 1.67 |
| 12-04 00:17 | +15 | ZEC | UP | 0.50 | 0.68 | 1.46 |
| 12-04 00:17 | +10 | ZEC | UP | 0.50 | 0.68 | 1.46 |
| 12-04 00:17 | +5 | ZEC | UP | 0.50 | 0.56 | 0.24 |
| 12-04 00:17 | +10 stop | XRP | UP | 0.65 | 0.77 | 0.91 |
| 12-04 00:17 | +20 | XRP | UP | 0.65 | 0.87 | 1.96 |
| 12-04 00:17 | +15 | XRP | UP | 0.65 | 0.87 | 1.96 |
| 12-04 00:17 | +10 | XRP | UP | 0.65 | 0.77 | 0.91 |
| 12-04 00:17 | +5 | XRP | UP | 0.65 | 0.72 | 0.39 |

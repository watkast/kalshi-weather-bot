# Range-Scalp Bot

*Updated Thu Dec 03 00:09 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 77798 | 67847 | 9951 (173) | 4 | $-21206.77 | -4.3% |
| **+10¢** | 57883 | 46245 | 11638 (220) | 5 | $-19966.83 | -5.5% |
| **+15¢** | 48475 | 35942 | 12533 (280) | 4 | $-18004.73 | -5.9% |
| **+20¢** | 43131 | 29942 | 13189 (350) | 4 | $-16350.05 | -6.0% |
| **+10¢ (15¢ stop)** | 94716 | 94487 | 229 (138) | 3 | $-35206.33 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-03 00:08 | +5 | NEAR | UP | 0.65 | open |  |
| 12-03 00:08 | +10 stop | HYPE | DOWN | 0.67 | open |  |
| 12-03 00:08 | +5 | HYPE | DOWN | 0.67 | open |  |
| 12-03 00:08 | +5 | SOL | UP | 0.62 | open |  |
| 12-03 00:08 | +5 | NEAR | UP | 0.57 | 0.67 | 0.66 |
| 12-03 00:07 | +10 stop | ZEC | UP | 0.51 | open |  |
| 12-03 00:07 | +10 stop | ZEC | DOWN | 0.45 | 0.56 | 0.74 |
| 12-03 00:06 | +10 stop | NEAR | UP | 0.61 | open |  |
| 12-03 00:06 | +20 | NEAR | UP | 0.59 | open |  |
| 12-03 00:06 | +15 | NEAR | UP | 0.59 | open |  |
| 12-03 00:06 | +10 | NEAR | UP | 0.58 | open |  |
| 12-03 00:06 | +5 | NEAR | UP | 0.58 | 0.65 | 0.36 |
| 12-03 00:06 | +5 | HYPE | DOWN | 0.57 | 0.79 | 1.90 |
| 12-03 00:04 | +10 stop | HYPE | UP | 0.51 | 0.19 | -3.49 |
| 12-03 00:04 | +20 | HYPE | UP | 0.51 | open |  |
| 12-03 00:04 | +15 | HYPE | UP | 0.51 | open |  |
| 12-03 00:04 | +10 | HYPE | UP | 0.51 | open |  |
| 12-03 00:04 | +5 | HYPE | UP | 0.51 | 0.58 | 0.34 |
| 12-03 00:04 | +10 | DOGE | UP | 0.70 | open |  |
| 12-03 00:04 | +5 | XRP | UP | 0.68 | 0.73 | 0.20 |
| 12-03 00:04 | +10 stop | DOGE | UP | 0.68 | 0.50 | -2.14 |
| 12-03 00:03 | +10 stop | SOL | UP | 0.68 | 0.36 | -3.53 |
| 12-03 00:03 | +20 | SOL | UP | 0.68 | open |  |
| 12-03 00:03 | +15 | SOL | UP | 0.68 | open |  |
| 12-03 00:03 | +10 | SOL | UP | 0.68 | open |  |
| 12-03 00:03 | +5 | SOL | UP | 0.68 | 0.73 | 0.20 |
| 12-03 00:03 | +5 | ZEC | UP | 0.71 | open |  |
| 12-03 00:03 | +5 | DOGE | UP | 0.70 | 0.76 | 0.32 |
| 12-03 00:02 | +5 | ZEC | UP | 0.60 | 0.65 | 0.17 |
| 12-03 00:02 | +5 | BNB | UP | 0.67 | 0.74 | 0.40 |
| 12-03 00:02 | +10 stop | DOGE | UP | 0.54 | 0.64 | 0.65 |
| 12-03 00:02 | +20 | DOGE | UP | 0.54 | 0.74 | 1.68 |
| 12-03 00:02 | +15 | DOGE | UP | 0.55 | 0.72 | 1.37 |
| 12-03 00:02 | +10 | DOGE | UP | 0.55 | 0.68 | 0.96 |
| 12-03 00:02 | +5 | DOGE | UP | 0.55 | 0.60 | 0.15 |
| 12-03 00:02 | +10 stop | XRP | UP | 0.58 | 0.73 | 1.18 |
| 12-03 00:02 | +20 | XRP | UP | 0.58 | 0.81 | 2.01 |
| 12-03 00:02 | +15 | XRP | UP | 0.58 | 0.73 | 1.18 |
| 12-03 00:02 | +10 | XRP | UP | 0.58 | 0.73 | 1.18 |
| 12-03 00:02 | +5 | XRP | UP | 0.57 | 0.63 | 0.25 |

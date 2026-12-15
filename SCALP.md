# Range-Scalp Bot

*Updated Tue Dec 15 08:54 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 86553 | 75487 | 11066 (217) | 2 | $-23413.96 | -4.3% |
| **+10¢** | 64269 | 51326 | 12943 (271) | 2 | $-22035.56 | -5.5% |
| **+15¢** | 53795 | 39855 | 13940 (343) | 2 | $-19933.49 | -5.9% |
| **+20¢** | 47868 | 33199 | 14669 (422) | 2 | $-18059.03 | -6.0% |
| **+10¢ (15¢ stop)** | 104926 | 104638 | 288 (175) | 1 | $-38345.80 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-15 08:54 | +10 stop | NEAR | DOWN | 0.54 | open |  |
| 12-15 08:51 | +20 | NEAR | UP | 0.56 | open |  |
| 12-15 08:51 | +15 | NEAR | UP | 0.56 | open |  |
| 12-15 08:51 | +5 | NEAR | UP | 0.56 | open |  |
| 12-15 08:47 | +10 stop | NEAR | UP | 0.71 | 0.55 | -1.93 |
| 12-15 08:47 | +10 | NEAR | UP | 0.70 | open |  |
| 12-15 08:47 | +5 | NEAR | UP | 0.70 | 0.78 | 0.52 |
| 12-15 08:47 | +10 stop | HYPE | UP | 0.71 | 0.85 | 1.16 |
| 12-15 08:47 | +20 | HYPE | UP | 0.71 | 0.94 | 2.07 |
| 12-15 08:46 | +10 stop | NEAR | UP | 0.55 | 0.69 | 1.07 |
| 12-15 08:46 | +20 | NEAR | UP | 0.56 | 0.78 | 1.89 |
| 12-15 08:46 | +15 | NEAR | UP | 0.56 | 0.78 | 1.89 |
| 12-15 08:46 | +10 | NEAR | UP | 0.58 | 0.69 | 0.80 |
| 12-15 08:46 | +5 | NEAR | UP | 0.53 | 0.69 | 1.27 |
| 12-15 08:45 | +10 stop | XRP | DOWN | 0.65 | 0.35 | -3.34 |
| 12-15 08:45 | +20 | XRP | DOWN | 0.65 | open |  |
| 12-15 08:45 | +15 | XRP | DOWN | 0.65 | open |  |
| 12-15 08:45 | +10 | XRP | DOWN | 0.65 | open |  |
| 12-15 08:45 | +5 | XRP | DOWN | 0.65 | open |  |
| 12-15 08:43 | +10 stop | XRP | DOWN | 0.60 | 0.05 | -5.66 |
| 12-15 08:43 | +20 | XRP | DOWN | 0.59 | yes | -6.07 |
| 12-15 08:43 | +15 | XRP | DOWN | 0.60 | yes | -6.14 |
| 12-15 08:43 | +10 | XRP | DOWN | 0.60 | yes | -6.17 |
| 12-15 08:43 | +5 | XRP | DOWN | 0.60 | 0.67 | 0.37 |
| 12-15 08:43 | +10 stop | ZEC | DOWN | 0.70 | 0.80 | 0.73 |
| 12-15 08:43 | +10 | ZEC | DOWN | 0.71 | 0.95 | 2.17 |
| 12-15 08:41 | +10 stop | ZEC | UP | 0.60 | 0.43 | -2.05 |
| 12-15 08:41 | +20 | ZEC | UP | 0.59 | no | -6.07 |
| 12-15 08:41 | +15 | ZEC | UP | 0.60 | no | -6.17 |
| 12-15 08:41 | +5 | ZEC | UP | 0.60 | no | -6.17 |
| 12-15 08:39 | +10 stop | XRP | UP | 0.58 | 0.70 | 0.87 |
| 12-15 08:39 | +20 | XRP | UP | 0.58 | 0.81 | 2.01 |
| 12-15 08:39 | +15 | XRP | UP | 0.58 | 0.81 | 2.01 |
| 12-15 08:39 | +10 | XRP | UP | 0.58 | 0.70 | 0.87 |
| 12-15 08:39 | +5 | XRP | UP | 0.58 | 0.63 | 0.15 |
| 12-15 08:38 | +5 | XRP | UP | 0.52 | 0.71 | 1.57 |
| 12-15 08:38 | +5 | NEAR | UP | 0.69 | 0.80 | 0.83 |
| 12-15 08:37 | +10 stop | XRP | UP | 0.51 | 0.71 | 1.67 |
| 12-15 08:37 | +20 | XRP | UP | 0.51 | 0.71 | 1.67 |
| 12-15 08:37 | +15 | XRP | UP | 0.51 | 0.71 | 1.67 |

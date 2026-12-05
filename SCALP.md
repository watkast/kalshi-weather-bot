# Range-Scalp Bot

*Updated Sat Dec 05 04:13 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 79312 | 69183 | 10129 (182) | 5 | $-21480.66 | -4.3% |
| **+10¢** | 58971 | 47116 | 11855 (228) | 7 | $-20313.72 | -5.5% |
| **+15¢** | 49392 | 36631 | 12761 (289) | 8 | $-18268.36 | -5.9% |
| **+20¢** | 43957 | 30526 | 13431 (362) | 8 | $-16560.92 | -6.0% |
| **+10¢ (15¢ stop)** | 96421 | 96180 | 241 (144) | 0 | $-35707.14 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-05 04:08 | +10 stop | DOGE | UP | 0.58 | 0.73 | 1.18 |
| 12-05 04:08 | +5 | DOGE | UP | 0.58 | 0.66 | 0.46 |
| 12-05 04:06 | +10 stop | NEAR | UP | 0.70 | 0.83 | 1.05 |
| 12-05 04:06 | +20 | NEAR | UP | 0.70 | 0.91 | 1.92 |
| 12-05 04:06 | +10 | NEAR | UP | 0.70 | 0.83 | 1.05 |
| 12-05 04:06 | +5 | NEAR | UP | 0.70 | 0.77 | 0.42 |
| 12-05 04:05 | +10 stop | BTC | UP | 0.67 | 0.83 | 1.34 |
| 12-05 04:04 | +10 stop | ZEC | UP | 0.67 | 0.83 | 1.34 |
| 12-05 04:04 | +15 | NEAR | UP | 0.69 | 0.85 | 1.36 |
| 12-05 04:04 | +10 stop | XRP | UP | 0.59 | 0.69 | 0.68 |
| 12-05 04:04 | +10 | XRP | UP | 0.59 | 0.69 | 0.68 |
| 12-05 04:04 | +10 stop | HYPE | UP | 0.66 | 0.76 | 0.71 |
| 12-05 04:04 | +10 stop | BTC | UP | 0.57 | 0.68 | 0.76 |
| 12-05 04:04 | +5 | ZEC | UP | 0.70 | 0.83 | 1.05 |
| 12-05 04:03 | +10 stop | BNB | UP | 0.67 | 0.77 | 0.71 |
| 12-05 04:03 | +10 stop | DOGE | UP | 0.60 | 0.75 | 1.19 |
| 12-05 04:03 | +5 | DOGE | UP | 0.60 | 0.66 | 0.27 |
| 12-05 04:03 | +5 | ETH | UP | 0.69 | 0.76 | 0.42 |
| 12-05 04:03 | +10 stop | NEAR | UP | 0.62 | 0.72 | 0.71 |
| 12-05 04:03 | +10 | NEAR | UP | 0.62 | 0.72 | 0.71 |
| 12-05 04:03 | +5 | NEAR | UP | 0.62 | 0.72 | 0.68 |
| 12-05 04:03 | +10 stop | XRP | DOWN | 0.51 | 0.67 | 1.26 |
| 12-05 04:03 | +10 | XRP | DOWN | 0.51 | 0.67 | 1.26 |
| 12-05 04:03 | +5 | DOGE | DOWN | 0.40 | 0.58 | 1.45 |
| 12-05 04:03 | +10 stop | ZEC | DOWN | 0.56 | 0.36 | -2.30 |
| 12-05 04:03 | +20 | ZEC | DOWN | 0.56 | open |  |
| 12-05 04:03 | +15 | ZEC | DOWN | 0.56 | open |  |
| 12-05 04:03 | +10 | ZEC | DOWN | 0.56 | open |  |
| 12-05 04:03 | +5 | ZEC | DOWN | 0.56 | 0.64 | 0.45 |
| 12-05 04:02 | +5 | XRP | DOWN | 0.67 | open |  |
| 12-05 04:02 | +10 stop | NEAR | UP | 0.49 | 0.60 | 0.75 |
| 12-05 04:02 | +20 | NEAR | UP | 0.49 | 0.72 | 1.97 |
| 12-05 04:02 | +15 | NEAR | UP | 0.49 | 0.64 | 1.15 |
| 12-05 04:02 | +10 | NEAR | UP | 0.49 | 0.60 | 0.75 |
| 12-05 04:02 | +5 | NEAR | UP | 0.49 | 0.55 | 0.24 |
| 12-05 04:01 | +10 stop | BTC | DOWN | 0.60 | 0.43 | -2.05 |
| 12-05 04:01 | +20 | BTC | DOWN | 0.60 | open |  |
| 12-05 04:01 | +15 | BTC | DOWN | 0.61 | open |  |
| 12-05 04:01 | +10 | BTC | DOWN | 0.61 | open |  |
| 12-05 04:01 | +5 | BTC | DOWN | 0.60 | open |  |

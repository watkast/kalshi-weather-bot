# Range-Scalp Bot

*Updated Sun Dec 13 23:54 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 85863 | 74872 | 10991 (215) | 4 | $-23324.27 | -4.3% |
| **+10¢** | 63764 | 50907 | 12857 (268) | 5 | $-22011.61 | -5.5% |
| **+15¢** | 53366 | 39519 | 13847 (338) | 5 | $-19954.10 | -6.0% |
| **+20¢** | 47490 | 32924 | 14566 (414) | 5 | $-18080.67 | -6.1% |
| **+10¢ (15¢ stop)** | 104174 | 103887 | 287 (174) | 3 | $-38260.83 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-13 23:53 | +10 stop | BTC | DOWN | 0.66 | open |  |
| 12-13 23:53 | +10 | BTC | DOWN | 0.65 | open |  |
| 12-13 23:53 | +5 | BTC | DOWN | 0.65 | 0.73 | 0.50 |
| 12-13 23:53 | +10 stop | ETH | UP | 0.68 | open |  |
| 12-13 23:52 | +10 stop | BNB | DOWN | 0.57 | open |  |
| 12-13 23:52 | +10 stop | XRP | UP | 0.67 | 0.80 | 1.02 |
| 12-13 23:51 | +10 stop | BNB | DOWN | 0.68 | 0.51 | -2.04 |
| 12-13 23:51 | +20 | BNB | DOWN | 0.68 | open |  |
| 12-13 23:51 | +15 | BNB | DOWN | 0.69 | open |  |
| 12-13 23:51 | +10 | BNB | DOWN | 0.66 | open |  |
| 12-13 23:51 | +5 | BNB | DOWN | 0.68 | open |  |
| 12-13 23:50 | +10 stop | BNB | UP | 0.29 | 0.65 | 3.29 |
| 12-13 23:50 | +20 | BNB | UP | 0.29 | 0.65 | 3.29 |
| 12-13 23:50 | +15 | BNB | UP | 0.28 | 0.65 | 3.39 |
| 12-13 23:50 | +10 | BNB | UP | 0.28 | 0.65 | 3.34 |
| 12-13 23:50 | +5 | BNB | UP | 0.29 | 0.65 | 3.29 |
| 12-13 23:50 | +10 stop | DOGE | UP | 0.69 | 0.79 | 0.73 |
| 12-13 23:50 | +10 | DOGE | UP | 0.69 | 0.79 | 0.73 |
| 12-13 23:50 | +5 | DOGE | UP | 0.69 | 0.79 | 0.73 |
| 12-13 23:49 | +10 stop | ETH | DOWN | 0.55 | 0.39 | -1.95 |
| 12-13 23:49 | +20 | ETH | DOWN | 0.55 | open |  |
| 12-13 23:49 | +15 | ETH | DOWN | 0.55 | open |  |
| 12-13 23:49 | +10 | ETH | DOWN | 0.55 | open |  |
| 12-13 23:49 | +5 | ETH | DOWN | 0.55 | open |  |
| 12-13 23:48 | +10 stop | HYPE | UP | 0.61 | 0.76 | 1.20 |
| 12-13 23:48 | +5 | NEAR | UP | 0.57 | 0.73 | 1.28 |
| 12-13 23:47 | +10 stop | BTC | DOWN | 0.65 | 0.77 | 0.91 |
| 12-13 23:47 | +20 | BTC | DOWN | 0.65 | open |  |
| 12-13 23:47 | +15 | BTC | DOWN | 0.66 | open |  |
| 12-13 23:47 | +10 | BTC | DOWN | 0.66 | 0.77 | 0.81 |
| 12-13 23:47 | +5 | BTC | DOWN | 0.66 | 0.71 | 0.19 |
| 12-13 23:46 | +10 stop | NEAR | UP | 0.54 | 0.73 | 1.58 |
| 12-13 23:46 | +20 | NEAR | UP | 0.54 | 0.74 | 1.68 |
| 12-13 23:46 | +15 | NEAR | UP | 0.54 | 0.73 | 1.58 |
| 12-13 23:46 | +10 | NEAR | UP | 0.54 | 0.73 | 1.58 |
| 12-13 23:46 | +5 | NEAR | UP | 0.54 | 0.61 | 0.35 |
| 12-13 23:46 | +10 stop | XRP | DOWN | 0.63 | 0.47 | -1.95 |
| 12-13 23:46 | +20 | XRP | DOWN | 0.63 | open |  |
| 12-13 23:46 | +15 | XRP | DOWN | 0.63 | open |  |
| 12-13 23:46 | +10 | XRP | DOWN | 0.63 | open |  |

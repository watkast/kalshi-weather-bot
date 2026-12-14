# Range-Scalp Bot

*Updated Mon Dec 14 13:44 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 86364 | 75322 | 11042 (216) | 2 | $-23377.55 | -4.3% |
| **+10¢** | 64122 | 51204 | 12918 (270) | 3 | $-22028.18 | -5.5% |
| **+15¢** | 53668 | 39756 | 13912 (339) | 2 | $-19959.96 | -5.9% |
| **+20¢** | 47757 | 33121 | 14636 (417) | 3 | $-18061.43 | -6.0% |
| **+10¢ (15¢ stop)** | 104729 | 104441 | 288 (175) | 0 | $-38357.81 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-14 13:43 | +10 stop | XRP | UP | 0.60 | 0.85 | 2.24 |
| 12-14 13:43 | +5 | XRP | UP | 0.60 | 0.68 | 0.47 |
| 12-14 13:42 | +10 stop | SOL | UP | 0.64 | 0.80 | 1.31 |
| 12-14 13:42 | +10 stop | ZEC | UP | 0.63 | 0.76 | 1.00 |
| 12-14 13:42 | +15 | ZEC | UP | 0.63 | 0.84 | 1.83 |
| 12-14 13:42 | +10 | ZEC | UP | 0.63 | 0.76 | 1.00 |
| 12-14 13:41 | +5 | DOGE | UP | 0.70 | 0.85 | 1.26 |
| 12-14 13:41 | +10 stop | BNB | UP | 0.65 | 0.76 | 0.81 |
| 12-14 13:40 | +10 stop | DOGE | UP | 0.69 | 0.85 | 1.36 |
| 12-14 13:40 | +5 | SOL | DOWN | 0.55 | open |  |
| 12-14 13:40 | +10 stop | NEAR | UP | 0.65 | 0.50 | -1.84 |
| 12-14 13:40 | +10 stop | XRP | UP | 0.51 | 0.74 | 1.98 |
| 12-14 13:40 | +5 | XRP | UP | 0.51 | 0.56 | 0.14 |
| 12-14 13:40 | +5 | BNB | UP | 0.69 | 0.76 | 0.42 |
| 12-14 13:40 | +20 | SOL | DOWN | 0.56 | open |  |
| 12-14 13:40 | +15 | SOL | DOWN | 0.56 | open |  |
| 12-14 13:40 | +5 | SOL | DOWN | 0.56 | 0.61 | 0.15 |
| 12-14 13:39 | +5 | BNB | DOWN | 0.43 | 0.54 | 0.74 |
| 12-14 13:39 | +10 stop | ZEC | UP | 0.60 | 0.44 | -1.98 |
| 12-14 13:39 | +10 stop | DOGE | UP | 0.55 | 0.67 | 0.86 |
| 12-14 13:39 | +5 | BNB | UP | 0.52 | 0.58 | 0.24 |
| 12-14 13:38 | +10 stop | NEAR | DOWN | 0.51 | 0.64 | 0.95 |
| 12-14 13:38 | +10 stop | DOGE | DOWN | 0.40 | 0.65 | 2.17 |
| 12-14 13:38 | +10 stop | SOL | DOWN | 0.63 | 0.43 | -2.35 |
| 12-14 13:38 | +10 stop | BTC | UP | 0.70 | 0.80 | 0.73 |
| 12-14 13:38 | +20 | BTC | UP | 0.70 | 0.92 | 2.04 |
| 12-14 13:38 | +15 | BTC | UP | 0.69 | 0.92 | 2.14 |
| 12-14 13:38 | +10 | BTC | UP | 0.69 | 0.80 | 0.83 |
| 12-14 13:38 | +5 | BTC | UP | 0.69 | 0.75 | 0.31 |
| 12-14 13:38 | +10 stop | BNB | DOWN | 0.47 | 0.32 | -1.84 |
| 12-14 13:38 | +10 | BNB | DOWN | 0.48 | open |  |
| 12-14 13:38 | +5 | BNB | DOWN | 0.48 | 0.56 | 0.44 |
| 12-14 13:38 | +10 stop | ZEC | UP | 0.56 | 0.66 | 0.66 |
| 12-14 13:37 | +10 stop | NEAR | UP | 0.62 | 0.39 | -2.62 |
| 12-14 13:37 | +5 | ZEC | UP | 0.67 | 0.76 | 0.61 |
| 12-14 13:35 | +5 | NEAR | DOWN | 0.63 | open |  |
| 12-14 13:35 | +5 | DOGE | UP | 0.68 | 0.73 | 0.20 |
| 12-14 13:35 | +10 stop | XRP | UP | 0.68 | 0.47 | -2.44 |
| 12-14 13:35 | +15 | XRP | UP | 0.68 | 0.85 | 1.45 |
| 12-14 13:35 | +10 | XRP | UP | 0.69 | 0.85 | 1.37 |

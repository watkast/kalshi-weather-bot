# Range-Scalp Bot

*Updated Mon Dec 14 14:15 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 86408 | 75364 | 11044 (216) | 5 | $-23361.21 | -4.3% |
| **+10¢** | 64154 | 51233 | 12921 (270) | 5 | $-22011.21 | -5.5% |
| **+15¢** | 53694 | 39779 | 13915 (339) | 4 | $-19938.73 | -5.9% |
| **+20¢** | 47776 | 33134 | 14642 (417) | 4 | $-18069.62 | -6.0% |
| **+10¢ (15¢ stop)** | 104775 | 104487 | 288 (175) | 0 | $-38359.28 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-14 14:12 | +10 stop | BNB | UP | 0.60 | 0.29 | -3.42 |
| 12-14 14:12 | +10 | BNB | UP | 0.60 | open |  |
| 12-14 14:12 | +5 | BNB | UP | 0.66 | open |  |
| 12-14 14:10 | +5 | BNB | UP | 0.45 | 0.55 | 0.66 |
| 12-14 14:10 | +10 stop | BTC | UP | 0.61 | 0.73 | 0.89 |
| 12-14 14:09 | +10 stop | BNB | UP | 0.48 | 0.65 | 1.36 |
| 12-14 14:09 | +10 | BNB | UP | 0.48 | 0.65 | 1.36 |
| 12-14 14:09 | +5 | BNB | UP | 0.48 | 0.55 | 0.34 |
| 12-14 14:09 | +10 stop | ZEC | DOWN | 0.65 | 0.92 | 2.48 |
| 12-14 14:09 | +20 | ZEC | DOWN | 0.65 | 0.92 | 2.48 |
| 12-14 14:09 | +15 | ZEC | DOWN | 0.65 | 0.92 | 2.48 |
| 12-14 14:09 | +10 | ZEC | DOWN | 0.65 | 0.92 | 2.48 |
| 12-14 14:09 | +5 | ZEC | DOWN | 0.63 | 0.74 | 0.78 |
| 12-14 14:08 | +10 stop | SOL | UP | 0.65 | 0.81 | 1.37 |
| 12-14 14:07 | +5 | BNB | DOWN | 0.66 | 0.81 | 1.24 |
| 12-14 14:07 | +10 stop | XRP | UP | 0.57 | 0.69 | 0.87 |
| 12-14 14:07 | +10 stop | HYPE | UP | 0.52 | 0.36 | -1.95 |
| 12-14 14:06 | +5 | BTC | DOWN | 0.58 | 0.75 | 1.38 |
| 12-14 14:06 | +10 stop | SOL | DOWN | 0.61 | 0.45 | -1.95 |
| 12-14 14:06 | +10 stop | ETH | DOWN | 0.59 | 0.32 | -3.03 |
| 12-14 14:06 | +10 stop | BTC | DOWN | 0.58 | 0.25 | -3.62 |
| 12-14 14:06 | +10 stop | DOGE | UP | 0.53 | 0.63 | 0.65 |
| 12-14 14:06 | +10 stop | HYPE | UP | 0.51 | 0.36 | -1.85 |
| 12-14 14:05 | +10 stop | ZEC | DOWN | 0.62 | 0.82 | 1.72 |
| 12-14 14:05 | +15 | ZEC | DOWN | 0.62 | 0.82 | 1.76 |
| 12-14 14:05 | +10 | ZEC | DOWN | 0.62 | 0.82 | 1.72 |
| 12-14 14:05 | +5 | ZEC | DOWN | 0.62 | 0.82 | 1.72 |
| 12-14 14:05 | +5 | BTC | DOWN | 0.54 | 0.63 | 0.55 |
| 12-14 14:05 | +10 stop | BNB | DOWN | 0.70 | 0.81 | 0.84 |
| 12-14 14:05 | +20 | BNB | DOWN | 0.70 | 0.98 | 2.65 |
| 12-14 14:05 | +15 | BNB | DOWN | 0.70 | 0.98 | 2.65 |
| 12-14 14:05 | +10 | BNB | DOWN | 0.70 | 0.81 | 0.84 |
| 12-14 14:05 | +5 | BNB | DOWN | 0.70 | 0.75 | 0.21 |
| 12-14 14:05 | +10 stop | ETH | DOWN | 0.61 | 0.43 | -2.15 |
| 12-14 14:05 | +15 | ETH | DOWN | 0.61 | open |  |
| 12-14 14:05 | +10 | ETH | DOWN | 0.61 | open |  |
| 12-14 14:05 | +5 | ETH | DOWN | 0.61 | open |  |
| 12-14 14:04 | +10 stop | HYPE | DOWN | 0.60 | 0.43 | -2.04 |
| 12-14 14:04 | +10 | HYPE | DOWN | 0.60 | 0.79 | 1.62 |
| 12-14 14:04 | +5 | HYPE | DOWN | 0.60 | 0.79 | 1.62 |

# Range-Scalp Bot

*Updated Tue Dec 08 22:25 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 82756 | 72162 | 10594 (197) | 7 | $-22556.19 | -4.3% |
| **+10¢** | 61490 | 49084 | 12406 (245) | 7 | $-21418.71 | -5.5% |
| **+15¢** | 51492 | 38141 | 13351 (310) | 7 | $-19356.38 | -6.0% |
| **+20¢** | 45839 | 31794 | 14045 (385) | 8 | $-17533.37 | -6.1% |
| **+10¢ (15¢ stop)** | 100520 | 100257 | 263 (157) | 3 | $-37201.54 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-08 22:25 | +10 stop | BTC | DOWN | 0.61 | open |  |
| 12-08 22:24 | +10 stop | ZEC | UP | 0.69 | open |  |
| 12-08 22:24 | +5 | ZEC | UP | 0.69 | open |  |
| 12-08 22:24 | +10 stop | DOGE | DOWN | 0.60 | open |  |
| 12-08 22:23 | +10 stop | NEAR | UP | 0.70 | 0.87 | 1.47 |
| 12-08 22:23 | +5 | NEAR | UP | 0.70 | 0.79 | 0.63 |
| 12-08 22:22 | +10 stop | DOGE | DOWN | 0.71 | 0.54 | -2.03 |
| 12-08 22:21 | +10 stop | NEAR | UP | 0.54 | 0.39 | -1.85 |
| 12-08 22:21 | +10 | NEAR | UP | 0.54 | 0.66 | 0.86 |
| 12-08 22:21 | +5 | NEAR | UP | 0.54 | 0.59 | 0.15 |
| 12-08 22:21 | +5 | HYPE | DOWN | 0.65 | 0.78 | 1.01 |
| 12-08 22:21 | +10 stop | BNB | UP | 0.49 | 0.32 | -2.04 |
| 12-08 22:21 | +10 stop | DOGE | UP | 0.63 | 0.38 | -2.84 |
| 12-08 22:21 | +20 | DOGE | UP | 0.63 | open |  |
| 12-08 22:21 | +15 | DOGE | UP | 0.63 | open |  |
| 12-08 22:21 | +10 | DOGE | UP | 0.63 | open |  |
| 12-08 22:21 | +5 | DOGE | UP | 0.63 | open |  |
| 12-08 22:19 | +15 | BNB | UP | 0.64 | open |  |
| 12-08 22:18 | +10 stop | ETH | UP | 0.70 | 0.27 | -4.59 |
| 12-08 22:18 | +20 | ETH | UP | 0.70 | open |  |
| 12-08 22:18 | +15 | ETH | UP | 0.70 | open |  |
| 12-08 22:18 | +10 | ETH | UP | 0.70 | open |  |
| 12-08 22:18 | +5 | ETH | UP | 0.70 | open |  |
| 12-08 22:18 | +10 stop | ZEC | UP | 0.55 | 0.71 | 1.27 |
| 12-08 22:17 | +10 stop | XRP | UP | 0.68 | 0.50 | -2.14 |
| 12-08 22:17 | +15 | XRP | UP | 0.68 | open |  |
| 12-08 22:17 | +10 | XRP | UP | 0.68 | open |  |
| 12-08 22:17 | +5 | XRP | UP | 0.68 | open |  |
| 12-08 22:17 | +10 stop | BNB | UP | 0.71 | 0.54 | -2.02 |
| 12-08 22:17 | +10 | BNB | UP | 0.70 | open |  |
| 12-08 22:17 | +5 | BNB | UP | 0.70 | open |  |
| 12-08 22:17 | +10 stop | NEAR | UP | 0.67 | 0.77 | 0.71 |
| 12-08 22:17 | +20 | NEAR | UP | 0.67 | 0.87 | 1.78 |
| 12-08 22:17 | +15 | NEAR | UP | 0.66 | 0.87 | 1.89 |
| 12-08 22:17 | +10 | NEAR | UP | 0.66 | 0.77 | 0.84 |
| 12-08 22:17 | +5 | NEAR | UP | 0.66 | 0.72 | 0.32 |
| 12-08 22:17 | +10 stop | HYPE | DOWN | 0.59 | 0.69 | 0.68 |
| 12-08 22:17 | +20 | HYPE | DOWN | 0.59 | open |  |
| 12-08 22:17 | +15 | HYPE | DOWN | 0.59 | 0.78 | 1.60 |
| 12-08 22:17 | +10 | HYPE | DOWN | 0.59 | 0.69 | 0.68 |

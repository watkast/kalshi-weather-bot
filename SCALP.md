# Range-Scalp Bot

*Updated Wed Dec 23 03:22 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 96838 | 84481 | 12357 (251) | 7 | $-26010.05 | -4.3% |
| **+10¢** | 71688 | 57232 | 14456 (307) | 8 | $-24602.73 | -5.5% |
| **+15¢** | 60009 | 44455 | 15554 (391) | 9 | $-22068.09 | -5.9% |
| **+20¢** | 53356 | 36995 | 16361 (481) | 9 | $-19924.48 | -6.0% |
| **+10¢ (15¢ stop)** | 116858 | 116516 | 342 (203) | 2 | $-42127.17 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-23 03:22 | +10 stop | NEAR | UP | 0.69 | open |  |
| 12-23 03:22 | +5 | NEAR | UP | 0.69 | open |  |
| 12-23 03:21 | +5 | NEAR | UP | 0.50 | 0.61 | 0.75 |
| 12-23 03:20 | +10 stop | ZEC | DOWN | 0.69 | 0.84 | 1.25 |
| 12-23 03:20 | +10 | ZEC | DOWN | 0.70 | 0.84 | 1.15 |
| 12-23 03:20 | +5 | ZEC | DOWN | 0.70 | 0.75 | 0.21 |
| 12-23 03:19 | +10 stop | NEAR | UP | 0.68 | 0.47 | -2.44 |
| 12-23 03:19 | +5 | NEAR | UP | 0.68 | 0.75 | 0.40 |
| 12-23 03:19 | +10 stop | BNB | DOWN | 0.61 | 0.80 | 1.61 |
| 12-23 03:19 | +10 stop | ETH | DOWN | 0.68 | 0.84 | 1.34 |
| 12-23 03:19 | +10 stop | BTC | DOWN | 0.71 | 0.83 | 0.95 |
| 12-23 03:19 | +10 stop | SOL | DOWN | 0.68 | 0.79 | 0.82 |
| 12-23 03:19 | +10 stop | HYPE | DOWN | 0.65 | open |  |
| 12-23 03:19 | +10 stop | DOGE | DOWN | 0.68 | 0.81 | 1.03 |
| 12-23 03:18 | +5 | XRP | DOWN | 0.67 | 0.74 | 0.40 |
| 12-23 03:18 | +5 | NEAR | UP | 0.57 | 0.64 | 0.35 |
| 12-23 03:18 | +10 stop | ZEC | DOWN | 0.68 | 0.78 | 0.71 |
| 12-23 03:18 | +10 | ZEC | DOWN | 0.68 | 0.78 | 0.71 |
| 12-23 03:18 | +5 | ZEC | DOWN | 0.68 | 0.76 | 0.51 |
| 12-23 03:17 | +10 stop | ZEC | UP | 0.46 | 0.57 | 0.74 |
| 12-23 03:17 | +20 | ZEC | UP | 0.46 | open |  |
| 12-23 03:17 | +15 | ZEC | UP | 0.46 | open |  |
| 12-23 03:17 | +10 | ZEC | UP | 0.46 | 0.57 | 0.74 |
| 12-23 03:17 | +5 | ZEC | UP | 0.46 | 0.57 | 0.74 |
| 12-23 03:17 | +10 stop | HYPE | UP | 0.56 | 0.38 | -2.15 |
| 12-23 03:17 | +10 | HYPE | UP | 0.56 | open |  |
| 12-23 03:17 | +5 | HYPE | UP | 0.56 | open |  |
| 12-23 03:17 | +5 | BNB | UP | 0.64 | open |  |
| 12-23 03:16 | +10 stop | NEAR | UP | 0.66 | 0.51 | -1.84 |
| 12-23 03:16 | +20 | NEAR | UP | 0.66 | open |  |
| 12-23 03:16 | +15 | NEAR | UP | 0.66 | open |  |
| 12-23 03:16 | +10 | NEAR | UP | 0.67 | open |  |
| 12-23 03:16 | +5 | NEAR | UP | 0.67 | 0.74 | 0.40 |
| 12-23 03:16 | +10 stop | BTC | UP | 0.54 | 0.36 | -2.15 |
| 12-23 03:16 | +20 | BTC | UP | 0.54 | open |  |
| 12-23 03:16 | +15 | BTC | UP | 0.54 | open |  |
| 12-23 03:16 | +10 | BTC | UP | 0.54 | open |  |
| 12-23 03:16 | +5 | BTC | UP | 0.54 | open |  |
| 12-23 03:16 | +10 stop | XRP | UP | 0.60 | 0.41 | -2.24 |
| 12-23 03:16 | +20 | XRP | UP | 0.60 | open |  |

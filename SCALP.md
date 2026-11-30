# Range-Scalp Bot

*Updated Mon Nov 30 04:57 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 76280 | 66518 | 9762 (172) | 5 | $-20781.68 | -4.3% |
| **+10¢** | 56806 | 45408 | 11398 (219) | 5 | $-19406.51 | -5.4% |
| **+15¢** | 47568 | 35299 | 12269 (278) | 7 | $-17407.41 | -5.8% |
| **+20¢** | 42328 | 29418 | 12910 (347) | 7 | $-15750.67 | -5.9% |
| **+10¢ (15¢ stop)** | 92912 | 92688 | 224 (136) | 0 | $-34512.87 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 11-30 04:57 | +5 | DOGE | DOWN | 0.47 | 0.58 | 0.74 |
| 11-30 04:56 | +10 stop | BTC | UP | 0.71 | 0.82 | 0.84 |
| 11-30 04:56 | +5 | BTC | UP | 0.70 | 0.82 | 0.94 |
| 11-30 04:56 | +10 stop | BTC | UP | 0.55 | 0.65 | 0.66 |
| 11-30 04:56 | +5 | BTC | UP | 0.55 | 0.65 | 0.66 |
| 11-30 04:55 | +5 | HYPE | UP | 0.70 | open |  |
| 11-30 04:55 | +10 stop | ZEC | UP | 0.69 | 0.81 | 0.94 |
| 11-30 04:55 | +10 stop | SOL | DOWN | 0.62 | 0.75 | 0.99 |
| 11-30 04:55 | +10 stop | DOGE | DOWN | 0.63 | 0.46 | -2.05 |
| 11-30 04:55 | +10 | DOGE | DOWN | 0.63 | open |  |
| 11-30 04:55 | +5 | DOGE | DOWN | 0.63 | 0.70 | 0.38 |
| 11-30 04:54 | +10 stop | HYPE | UP | 0.63 | 0.74 | 0.79 |
| 11-30 04:54 | +10 stop | DOGE | DOWN | 0.54 | 0.65 | 0.76 |
| 11-30 04:54 | +10 | DOGE | DOWN | 0.54 | 0.65 | 0.76 |
| 11-30 04:54 | +5 | DOGE | DOWN | 0.54 | 0.65 | 0.76 |
| 11-30 04:54 | +10 stop | HYPE | DOWN | 0.39 | 0.60 | 1.76 |
| 11-30 04:54 | +10 stop | ETH | DOWN | 0.57 | 0.41 | -1.95 |
| 11-30 04:54 | +10 stop | ZEC | DOWN | 0.64 | 0.48 | -1.95 |
| 11-30 04:54 | +15 | ZEC | DOWN | 0.64 | open |  |
| 11-30 04:54 | +10 | ZEC | DOWN | 0.64 | open |  |
| 11-30 04:54 | +5 | ZEC | DOWN | 0.64 | open |  |
| 11-30 04:54 | +10 stop | XRP | UP | 0.71 | 0.83 | 0.95 |
| 11-30 04:54 | +20 | XRP | UP | 0.71 | open |  |
| 11-30 04:54 | +15 | XRP | UP | 0.71 | 0.87 | 1.37 |
| 11-30 04:54 | +10 | XRP | UP | 0.71 | 0.83 | 0.95 |
| 11-30 04:54 | +5 | XRP | UP | 0.71 | 0.76 | 0.22 |
| 11-30 04:54 | +5 | BTC | UP | 0.49 | 0.62 | 0.95 |
| 11-30 04:54 | +10 stop | DOGE | UP | 0.39 | 0.56 | 1.35 |
| 11-30 04:54 | +10 | DOGE | UP | 0.39 | 0.56 | 1.35 |
| 11-30 04:54 | +5 | DOGE | UP | 0.39 | 0.56 | 1.35 |
| 11-30 04:53 | +10 stop | HYPE | UP | 0.67 | 0.41 | -2.93 |
| 11-30 04:52 | +10 stop | BNB | UP | 0.58 | 0.32 | -2.91 |
| 11-30 04:52 | +10 stop | NEAR | DOWN | 0.60 | 0.70 | 0.68 |
| 11-30 04:52 | +10 stop | ETH | DOWN | 0.46 | 0.57 | 0.74 |
| 11-30 04:51 | +5 | ZEC | UP | 0.62 | 0.70 | 0.48 |
| 11-30 04:51 | +5 | DOGE | UP | 0.62 | 0.67 | 0.17 |
| 11-30 04:51 | +10 stop | SOL | UP | 0.51 | 0.30 | -2.43 |
| 11-30 04:51 | +10 | BTC | UP | 0.68 | 0.82 | 1.13 |
| 11-30 04:51 | +5 | BTC | UP | 0.68 | 0.77 | 0.61 |
| 11-30 04:51 | +10 stop | DOGE | UP | 0.58 | 0.71 | 0.97 |

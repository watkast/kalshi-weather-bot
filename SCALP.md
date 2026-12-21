# Range-Scalp Bot

*Updated Mon Dec 21 03:23 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 94215 | 82183 | 12032 (246) | 3 | $-25282.01 | -4.3% |
| **+10¢** | 69812 | 55731 | 14081 (303) | 6 | $-23940.74 | -5.5% |
| **+15¢** | 58420 | 43277 | 15143 (385) | 6 | $-21443.19 | -5.9% |
| **+20¢** | 51963 | 36045 | 15918 (470) | 6 | $-19287.13 | -5.9% |
| **+10¢ (15¢ stop)** | 113833 | 113505 | 328 (198) | 5 | $-41216.59 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-21 03:22 | +5 | BTC | UP | 0.55 | 0.65 | 0.66 |
| 12-21 03:22 | +5 | XRP | UP | 0.59 | open |  |
| 12-21 03:22 | +10 | HYPE | DOWN | 0.65 | open |  |
| 12-21 03:22 | +5 | HYPE | DOWN | 0.65 | 0.73 | 0.50 |
| 12-21 03:21 | +5 | XRP | UP | 0.57 | 0.65 | 0.46 |
| 12-21 03:21 | +10 stop | BNB | UP | 0.59 | open |  |
| 12-21 03:20 | +10 stop | BTC | UP | 0.62 | open |  |
| 12-21 03:20 | +10 stop | SOL | UP | 0.71 | 0.82 | 0.84 |
| 12-21 03:20 | +10 | SOL | UP | 0.71 | 0.82 | 0.84 |
| 12-21 03:20 | +5 | SOL | UP | 0.71 | 0.82 | 0.84 |
| 12-21 03:20 | +10 | HYPE | DOWN | 0.51 | 0.71 | 1.67 |
| 12-21 03:20 | +5 | HYPE | DOWN | 0.51 | 0.71 | 1.67 |
| 12-21 03:20 | +5 | ZEC | DOWN | 0.64 | 0.69 | 0.21 |
| 12-21 03:20 | +5 | BTC | UP | 0.63 | 0.68 | 0.17 |
| 12-21 03:19 | +10 stop | NEAR | UP | 0.65 | open |  |
| 12-21 03:19 | +15 | NEAR | UP | 0.64 | open |  |
| 12-21 03:19 | +10 | NEAR | UP | 0.64 | open |  |
| 12-21 03:19 | +5 | NEAR | UP | 0.65 | 0.71 | 0.29 |
| 12-21 03:19 | +5 | SOL | UP | 0.57 | 0.68 | 0.76 |
| 12-21 03:19 | +10 stop | DOGE | UP | 0.55 | 0.72 | 1.37 |
| 12-21 03:19 | +5 | ETH | UP | 0.67 | 0.73 | 0.30 |
| 12-21 03:18 | +5 | HYPE | DOWN | 0.63 | 0.68 | 0.17 |
| 12-21 03:18 | +10 stop | XRP | UP | 0.58 | open |  |
| 12-21 03:18 | +20 | XRP | UP | 0.58 | open |  |
| 12-21 03:18 | +15 | XRP | UP | 0.58 | open |  |
| 12-21 03:18 | +10 | XRP | UP | 0.57 | open |  |
| 12-21 03:18 | +5 | XRP | UP | 0.57 | 0.63 | 0.25 |
| 12-21 03:18 | +5 | HYPE | DOWN | 0.63 | 0.68 | 0.17 |
| 12-21 03:18 | +10 stop | BTC | DOWN | 0.52 | 0.36 | -1.95 |
| 12-21 03:18 | +20 | BTC | DOWN | 0.52 | open |  |
| 12-21 03:18 | +15 | BTC | DOWN | 0.52 | open |  |
| 12-21 03:18 | +10 | BTC | DOWN | 0.52 | open |  |
| 12-21 03:18 | +5 | BTC | DOWN | 0.52 | 0.58 | 0.24 |
| 12-21 03:17 | +10 stop | DOGE | DOWN | 0.54 | 0.39 | -1.85 |
| 12-21 03:17 | +20 | DOGE | DOWN | 0.54 | open |  |
| 12-21 03:17 | +15 | DOGE | DOWN | 0.54 | open |  |
| 12-21 03:17 | +10 | DOGE | DOWN | 0.54 | open |  |
| 12-21 03:17 | +5 | DOGE | DOWN | 0.54 | open |  |
| 12-21 03:17 | +10 stop | BNB | DOWN | 0.61 | 0.46 | -1.85 |
| 12-21 03:17 | +20 | BNB | DOWN | 0.62 | open |  |

# Range-Scalp Bot

*Updated Wed Dec 23 04:30 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 96919 | 84547 | 12372 (251) | 7 | $-26069.64 | -4.3% |
| **+10¢** | 71748 | 57274 | 14474 (307) | 9 | $-24677.00 | -5.5% |
| **+15¢** | 60060 | 44488 | 15572 (391) | 9 | $-22130.18 | -5.9% |
| **+20¢** | 53400 | 37018 | 16382 (482) | 9 | $-19997.12 | -6.0% |
| **+10¢ (15¢ stop)** | 116958 | 116616 | 342 (203) | 0 | $-42165.30 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-23 04:27 | +5 | HYPE | DOWN | 0.41 | 0.48 | 0.35 |
| 12-23 04:26 | +10 stop | HYPE | DOWN | 0.53 | 0.24 | -3.21 |
| 12-23 04:26 | +20 | HYPE | DOWN | 0.53 | open |  |
| 12-23 04:26 | +15 | HYPE | DOWN | 0.53 | open |  |
| 12-23 04:26 | +10 | HYPE | DOWN | 0.53 | open |  |
| 12-23 04:26 | +5 | HYPE | DOWN | 0.53 | 0.62 | 0.55 |
| 12-23 04:26 | +10 stop | SOL | UP | 0.66 | 0.78 | 0.91 |
| 12-23 04:25 | +10 stop | SOL | DOWN | 0.60 | 0.41 | -2.23 |
| 12-23 04:25 | +15 | SOL | DOWN | 0.60 | open |  |
| 12-23 04:25 | +10 | SOL | DOWN | 0.59 | open |  |
| 12-23 04:25 | +5 | SOL | DOWN | 0.60 | open |  |
| 12-23 04:25 | +10 stop | XRP | UP | 0.58 | 0.77 | 1.57 |
| 12-23 04:24 | +10 stop | SOL | DOWN | 0.66 | 0.79 | 1.02 |
| 12-23 04:24 | +10 | SOL | DOWN | 0.66 | 0.79 | 1.02 |
| 12-23 04:24 | +5 | SOL | DOWN | 0.66 | 0.79 | 1.02 |
| 12-23 04:24 | +10 stop | DOGE | UP | 0.64 | 0.74 | 0.69 |
| 12-23 04:22 | +10 stop | DOGE | UP | 0.56 | 0.71 | 1.17 |
| 12-23 04:22 | +10 stop | XRP | UP | 0.61 | 0.72 | 0.78 |
| 12-23 04:21 | +10 stop | BTC | UP | 0.63 | 0.75 | 0.89 |
| 12-23 04:21 | +10 stop | ETH | UP | 0.61 | 0.82 | 1.82 |
| 12-23 04:21 | +10 stop | BNB | UP | 0.67 | 0.77 | 0.71 |
| 12-23 04:21 | +10 stop | SOL | DOWN | 0.63 | 0.73 | 0.69 |
| 12-23 04:21 | +10 | SOL | DOWN | 0.63 | 0.73 | 0.69 |
| 12-23 04:21 | +5 | SOL | DOWN | 0.63 | 0.73 | 0.69 |
| 12-23 04:20 | +5 | ZEC | UP | 0.71 | 0.78 | 0.42 |
| 12-23 04:20 | +10 | DOGE | DOWN | 0.65 | open |  |
| 12-23 04:20 | +5 | DOGE | DOWN | 0.65 | open |  |
| 12-23 04:20 | +5 | BNB | DOWN | 0.51 | open |  |
| 12-23 04:19 | +5 | BNB | DOWN | 0.57 | 0.67 | 0.66 |
| 12-23 04:19 | +5 | BTC | DOWN | 0.63 | open |  |
| 12-23 04:19 | +5 | XRP | DOWN | 0.66 | open |  |
| 12-23 04:19 | +5 | ETH | DOWN | 0.69 | open |  |
| 12-23 04:19 | +10 stop | DOGE | DOWN | 0.66 | 0.50 | -1.94 |
| 12-23 04:19 | +10 stop | BNB | DOWN | 0.68 | 0.49 | -2.24 |
| 12-23 04:19 | +10 stop | NEAR | DOWN | 0.61 | 0.37 | -2.74 |
| 12-23 04:18 | +10 stop | BTC | DOWN | 0.61 | 0.46 | -1.85 |
| 12-23 04:18 | +10 stop | ZEC | UP | 0.60 | 0.71 | 0.79 |
| 12-23 04:18 | +10 stop | DOGE | UP | 0.59 | 0.36 | -2.61 |
| 12-23 04:17 | +5 | ZEC | UP | 0.61 | 0.67 | 0.27 |
| 12-23 04:17 | +10 stop | ETH | DOWN | 0.63 | 0.41 | -2.54 |

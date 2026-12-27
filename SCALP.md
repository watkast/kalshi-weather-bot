# Range-Scalp Bot

*Updated Sun Dec 27 15:30 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 103370 | 90235 | 13135 (270) | 4 | $-27394.26 | -4.2% |
| **+10¢** | 76403 | 60999 | 15404 (329) | 5 | $-26161.13 | -5.5% |
| **+15¢** | 63907 | 47355 | 16552 (413) | 4 | $-23337.10 | -5.8% |
| **+20¢** | 56854 | 39430 | 17424 (513) | 4 | $-21031.08 | -5.9% |
| **+10¢ (15¢ stop)** | 124344 | 123978 | 366 (219) | 0 | $-44127.68 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-27 15:26 | +10 stop | NEAR | UP | 0.64 | 0.79 | 1.21 |
| 12-27 15:24 | +10 stop | SOL | UP | 0.69 | 0.87 | 1.57 |
| 12-27 15:24 | +5 | SOL | UP | 0.65 | 0.71 | 0.29 |
| 12-27 15:23 | +10 stop | ZEC | UP | 0.71 | 0.82 | 0.84 |
| 12-27 15:22 | +10 stop | HYPE | UP | 0.65 | 0.80 | 1.22 |
| 12-27 15:22 | +10 stop | XRP | UP | 0.62 | 0.81 | 1.62 |
| 12-27 15:22 | +10 stop | BNB | UP | 0.71 | 0.83 | 0.95 |
| 12-27 15:22 | +10 stop | DOGE | UP | 0.70 | 0.85 | 1.26 |
| 12-27 15:22 | +10 stop | ETH | UP | 0.70 | 0.85 | 1.26 |
| 12-27 15:22 | +10 stop | SOL | DOWN | 0.53 | 0.35 | -2.14 |
| 12-27 15:22 | +20 | SOL | DOWN | 0.53 | open |  |
| 12-27 15:22 | +15 | SOL | DOWN | 0.54 | open |  |
| 12-27 15:22 | +10 | SOL | DOWN | 0.53 | open |  |
| 12-27 15:22 | +5 | SOL | DOWN | 0.53 | 0.59 | 0.25 |
| 12-27 15:22 | +10 stop | NEAR | DOWN | 0.56 | 0.37 | -2.25 |
| 12-27 15:22 | +15 | NEAR | DOWN | 0.56 | open |  |
| 12-27 15:22 | +10 | NEAR | DOWN | 0.56 | open |  |
| 12-27 15:22 | +5 | NEAR | DOWN | 0.56 | open |  |
| 12-27 15:21 | +10 | XRP | DOWN | 0.68 | open |  |
| 12-27 15:21 | +5 | XRP | DOWN | 0.68 | open |  |
| 12-27 15:21 | +10 stop | ZEC | DOWN | 0.66 | 0.51 | -1.84 |
| 12-27 15:21 | +5 | BTC | UP | 0.60 | 0.68 | 0.47 |
| 12-27 15:21 | +10 stop | HYPE | DOWN | 0.64 | 0.42 | -2.55 |
| 12-27 15:21 | +10 | HYPE | DOWN | 0.63 | open |  |
| 12-27 15:21 | +5 | HYPE | DOWN | 0.63 | open |  |
| 12-27 15:21 | +10 stop | XRP | DOWN | 0.65 | 0.38 | -3.03 |
| 12-27 15:21 | +10 stop | ETH | DOWN | 0.62 | 0.47 | -1.85 |
| 12-27 15:21 | +10 stop | BTC | UP | 0.59 | 0.77 | 1.50 |
| 12-27 15:21 | +15 | BTC | UP | 0.59 | 0.77 | 1.50 |
| 12-27 15:21 | +10 | BTC | UP | 0.59 | 0.77 | 1.50 |
| 12-27 15:21 | +5 | BTC | UP | 0.59 | 0.68 | 0.57 |
| 12-27 15:21 | +10 stop | HYPE | UP | 0.46 | 0.58 | 0.84 |
| 12-27 15:21 | +20 | HYPE | UP | 0.46 | 0.74 | 2.48 |
| 12-27 15:21 | +15 | HYPE | UP | 0.46 | 0.64 | 1.45 |
| 12-27 15:21 | +10 | HYPE | UP | 0.46 | 0.58 | 0.84 |
| 12-27 15:21 | +5 | HYPE | UP | 0.46 | 0.58 | 0.84 |
| 12-27 15:20 | +5 | SOL | DOWN | 0.71 | 0.77 | 0.32 |
| 12-27 15:20 | +10 stop | DOGE | UP | 0.70 | 0.54 | -1.94 |
| 12-27 15:20 | +15 | DOGE | UP | 0.70 | 0.86 | 1.35 |
| 12-27 15:20 | +10 | DOGE | UP | 0.70 | 0.85 | 1.25 |

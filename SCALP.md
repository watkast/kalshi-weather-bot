# Range-Scalp Bot

*Updated Wed Dec 23 20:25 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 97723 | 85253 | 12470 (251) | 5 | $-26284.72 | -4.3% |
| **+10¢** | 72328 | 57733 | 14595 (307) | 6 | $-24927.78 | -5.5% |
| **+15¢** | 60552 | 44859 | 15693 (391) | 6 | $-22280.44 | -5.9% |
| **+20¢** | 53844 | 37338 | 16506 (483) | 6 | $-20067.20 | -5.9% |
| **+10¢ (15¢ stop)** | 117874 | 117532 | 342 (203) | 1 | $-42410.54 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-23 20:25 | +10 stop | NEAR | DOWN | 0.67 | open |  |
| 12-23 20:23 | +5 | ZEC | UP | 0.68 | 0.80 | 0.92 |
| 12-23 20:23 | +10 stop | ETH | UP | 0.70 | 0.85 | 1.26 |
| 12-23 20:23 | +10 stop | ZEC | UP | 0.70 | 0.80 | 0.73 |
| 12-23 20:22 | +10 stop | DOGE | DOWN | 0.62 | 0.47 | -1.85 |
| 12-23 20:22 | +10 | DOGE | DOWN | 0.62 | open |  |
| 12-23 20:22 | +5 | DOGE | DOWN | 0.62 | open |  |
| 12-23 20:21 | +10 stop | ETH | DOWN | 0.60 | 0.43 | -2.05 |
| 12-23 20:21 | +10 stop | ZEC | DOWN | 0.70 | 0.52 | -2.13 |
| 12-23 20:21 | +10 stop | BNB | UP | 0.67 | 0.83 | 1.34 |
| 12-23 20:20 | +10 stop | ZEC | DOWN | 0.50 | 0.65 | 1.16 |
| 12-23 20:20 | +5 | SOL | DOWN | 0.58 | 0.73 | 1.18 |
| 12-23 20:20 | +5 | SOL | DOWN | 0.62 | 0.67 | 0.17 |
| 12-23 20:19 | +10 stop | XRP | UP | 0.61 | 0.74 | 0.99 |
| 12-23 20:19 | +10 stop | BNB | UP | 0.62 | 0.72 | 0.68 |
| 12-23 20:18 | +10 stop | ETH | UP | 0.65 | 0.47 | -2.14 |
| 12-23 20:18 | +10 stop | BTC | UP | 0.66 | 0.79 | 1.02 |
| 12-23 20:18 | +5 | ETH | UP | 0.67 | 0.72 | 0.19 |
| 12-23 20:18 | +5 | SOL | DOWN | 0.64 | 0.69 | 0.18 |
| 12-23 20:16 | +10 stop | XRP | DOWN | 0.58 | 0.41 | -2.05 |
| 12-23 20:16 | +20 | XRP | DOWN | 0.58 | open |  |
| 12-23 20:16 | +15 | XRP | DOWN | 0.58 | open |  |
| 12-23 20:16 | +10 | XRP | DOWN | 0.58 | open |  |
| 12-23 20:16 | +5 | XRP | DOWN | 0.58 | open |  |
| 12-23 20:16 | +10 stop | NEAR | UP | 0.52 | 0.30 | -2.53 |
| 12-23 20:16 | +20 | NEAR | UP | 0.52 | open |  |
| 12-23 20:16 | +15 | NEAR | UP | 0.52 | open |  |
| 12-23 20:16 | +10 | NEAR | UP | 0.52 | open |  |
| 12-23 20:16 | +5 | NEAR | UP | 0.52 | open |  |
| 12-23 20:16 | +10 stop | ZEC | UP | 0.62 | 0.41 | -2.44 |
| 12-23 20:16 | +20 | ZEC | UP | 0.62 | 0.94 | 3.01 |
| 12-23 20:16 | +15 | ZEC | UP | 0.62 | 0.80 | 1.51 |
| 12-23 20:16 | +10 | ZEC | UP | 0.61 | 0.71 | 0.68 |
| 12-23 20:16 | +5 | ZEC | UP | 0.61 | 0.68 | 0.38 |
| 12-23 20:15 | +10 stop | BNB | DOWN | 0.53 | 0.27 | -2.92 |
| 12-23 20:15 | +20 | BNB | DOWN | 0.53 | open |  |
| 12-23 20:15 | +15 | BNB | DOWN | 0.53 | open |  |
| 12-23 20:15 | +10 | BNB | DOWN | 0.53 | open |  |
| 12-23 20:15 | +5 | BNB | DOWN | 0.53 | open |  |
| 12-23 20:15 | +10 stop | ETH | DOWN | 0.52 | 0.31 | -2.43 |

# Range-Scalp Bot

*Updated Tue Dec 08 22:14 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 82745 | 72153 | 10592 (197) | 2 | $-22548.24 | -4.3% |
| **+10¢** | 61483 | 49079 | 12404 (245) | 2 | $-21410.43 | -5.5% |
| **+15¢** | 51484 | 38137 | 13347 (310) | 4 | $-19334.87 | -6.0% |
| **+20¢** | 45834 | 31793 | 14041 (385) | 4 | $-17507.55 | -6.1% |
| **+10¢ (15¢ stop)** | 100504 | 100241 | 263 (157) | 0 | $-37180.90 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-08 22:13 | +10 stop | XRP | UP | 0.70 | 0.23 | -4.98 |
| 12-08 22:12 | +10 stop | SOL | UP | 0.64 | 0.94 | 2.77 |
| 12-08 22:12 | +10 | SOL | UP | 0.64 | 0.94 | 2.75 |
| 12-08 22:12 | +5 | SOL | UP | 0.64 | 0.72 | 0.48 |
| 12-08 22:12 | +10 stop | ZEC | UP | 0.63 | 0.75 | 0.89 |
| 12-08 22:12 | +10 | ZEC | UP | 0.63 | 0.75 | 0.89 |
| 12-08 22:12 | +10 stop | XRP | DOWN | 0.65 | 0.30 | -3.81 |
| 12-08 22:11 | +10 stop | ZEC | UP | 0.49 | 0.61 | 0.85 |
| 12-08 22:11 | +10 | ZEC | UP | 0.49 | 0.61 | 0.85 |
| 12-08 22:11 | +10 stop | ETH | UP | 0.55 | 0.69 | 1.07 |
| 12-08 22:10 | +10 stop | BNB | DOWN | 0.63 | 0.83 | 1.73 |
| 12-08 22:10 | +10 | BNB | DOWN | 0.64 | 0.83 | 1.63 |
| 12-08 22:10 | +5 | BNB | DOWN | 0.64 | 0.70 | 0.28 |
| 12-08 22:10 | +10 stop | XRP | DOWN | 0.64 | 0.40 | -2.74 |
| 12-08 22:10 | +10 | XRP | DOWN | 0.64 | 0.76 | 0.90 |
| 12-08 22:10 | +5 | XRP | DOWN | 0.64 | 0.76 | 0.90 |
| 12-08 22:10 | +5 | ZEC | UP | 0.71 | 0.89 | 1.58 |
| 12-08 22:10 | +5 | ETH | DOWN | 0.54 | open |  |
| 12-08 22:10 | +10 stop | SOL | DOWN | 0.57 | 0.39 | -2.14 |
| 12-08 22:10 | +10 | SOL | DOWN | 0.57 | 0.76 | 1.63 |
| 12-08 22:10 | +5 | SOL | DOWN | 0.57 | 0.76 | 1.60 |
| 12-08 22:09 | +10 stop | ETH | DOWN | 0.58 | 0.36 | -2.55 |
| 12-08 22:09 | +10 | ETH | DOWN | 0.58 | open |  |
| 12-08 22:09 | +5 | ETH | DOWN | 0.58 | 0.66 | 0.46 |
| 12-08 22:09 | +10 stop | ZEC | UP | 0.62 | 0.73 | 0.79 |
| 12-08 22:09 | +10 | ZEC | UP | 0.62 | 0.73 | 0.79 |
| 12-08 22:09 | +5 | ZEC | UP | 0.62 | 0.67 | 0.17 |
| 12-08 22:06 | +5 | NEAR | DOWN | 0.71 | 0.88 | 1.47 |
| 12-08 22:05 | +10 stop | BNB | DOWN | 0.49 | 0.62 | 0.90 |
| 12-08 22:04 | +10 stop | SOL | DOWN | 0.70 | 0.80 | 0.73 |
| 12-08 22:04 | +20 | SOL | DOWN | 0.70 | open |  |
| 12-08 22:04 | +15 | SOL | DOWN | 0.70 | open |  |
| 12-08 22:04 | +10 | SOL | DOWN | 0.70 | 0.80 | 0.73 |
| 12-08 22:04 | +5 | SOL | DOWN | 0.70 | 0.80 | 0.73 |
| 12-08 22:04 | +10 stop | XRP | DOWN | 0.69 | 0.79 | 0.73 |
| 12-08 22:04 | +20 | XRP | DOWN | 0.69 | open |  |
| 12-08 22:04 | +15 | XRP | DOWN | 0.69 | open |  |
| 12-08 22:04 | +10 | XRP | DOWN | 0.66 | 0.79 | 1.02 |
| 12-08 22:04 | +5 | XRP | DOWN | 0.66 | 0.79 | 1.02 |
| 12-08 22:03 | +5 | ZEC | UP | 0.61 | 0.72 | 0.78 |

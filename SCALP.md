# Range-Scalp Bot

*Updated Sat Dec 26 18:27 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 101892 | 88927 | 12965 (268) | 5 | $-27080.81 | -4.2% |
| **+10¢** | 75345 | 60150 | 15195 (327) | 4 | $-25800.65 | -5.5% |
| **+15¢** | 63022 | 46695 | 16327 (410) | 4 | $-23048.10 | -5.8% |
| **+20¢** | 56063 | 38874 | 17189 (509) | 4 | $-20779.87 | -5.9% |
| **+10¢ (15¢ stop)** | 122670 | 122304 | 366 (219) | 0 | $-43660.69 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-26 18:25 | +10 stop | NEAR | UP | 0.69 | 0.81 | 0.94 |
| 12-26 18:23 | +10 stop | HYPE | DOWN | 0.65 | 0.75 | 0.70 |
| 12-26 18:23 | +10 stop | ZEC | UP | 0.61 | 0.85 | 2.14 |
| 12-26 18:23 | +10 stop | DOGE | UP | 0.60 | 0.83 | 2.03 |
| 12-26 18:22 | +10 stop | BNB | UP | 0.64 | 0.74 | 0.69 |
| 12-26 18:22 | +20 | BNB | UP | 0.64 | 0.88 | 2.15 |
| 12-26 18:22 | +15 | BNB | UP | 0.64 | 0.82 | 1.52 |
| 12-26 18:22 | +10 | BNB | UP | 0.64 | 0.74 | 0.69 |
| 12-26 18:22 | +5 | BNB | UP | 0.64 | 0.70 | 0.28 |
| 12-26 18:22 | +10 stop | SOL | UP | 0.63 | 0.73 | 0.69 |
| 12-26 18:22 | +10 stop | XRP | UP | 0.66 | 0.81 | 1.23 |
| 12-26 18:22 | +20 | XRP | UP | 0.66 | 0.87 | 1.86 |
| 12-26 18:22 | +15 | XRP | UP | 0.66 | 0.81 | 1.23 |
| 12-26 18:22 | +10 | XRP | UP | 0.66 | 0.81 | 1.23 |
| 12-26 18:22 | +5 | XRP | UP | 0.66 | 0.81 | 1.23 |
| 12-26 18:22 | +10 stop | ZEC | UP | 0.52 | 0.65 | 0.96 |
| 12-26 18:21 | +10 stop | DOGE | UP | 0.68 | 0.49 | -2.24 |
| 12-26 18:21 | +10 stop | ETH | UP | 0.60 | 0.75 | 1.19 |
| 12-26 18:21 | +20 | ETH | UP | 0.61 | 0.85 | 2.14 |
| 12-26 18:21 | +15 | ETH | UP | 0.61 | 0.77 | 1.30 |
| 12-26 18:21 | +10 | ETH | UP | 0.61 | 0.75 | 1.09 |
| 12-26 18:20 | +10 stop | HYPE | DOWN | 0.61 | 0.46 | -1.85 |
| 12-26 18:20 | +10 stop | BNB | DOWN | 0.48 | 0.31 | -2.03 |
| 12-26 18:19 | +10 stop | ETH | DOWN | 0.58 | 0.39 | -2.25 |
| 12-26 18:19 | +10 stop | DOGE | DOWN | 0.56 | 0.34 | -2.54 |
| 12-26 18:18 | +10 stop | NEAR | DOWN | 0.65 | 0.39 | -2.92 |
| 12-26 18:18 | +10 | XRP | UP | 0.62 | 0.76 | 1.10 |
| 12-26 18:18 | +5 | XRP | UP | 0.62 | 0.76 | 1.10 |
| 12-26 18:18 | +10 stop | SOL | UP | 0.58 | 0.69 | 0.77 |
| 12-26 18:18 | +10 stop | ZEC | UP | 0.63 | 0.74 | 0.79 |
| 12-26 18:18 | +10 stop | XRP | UP | 0.66 | 0.76 | 0.71 |
| 12-26 18:18 | +10 stop | HYPE | UP | 0.56 | 0.38 | -2.15 |
| 12-26 18:17 | +5 | SOL | DOWN | 0.59 | open |  |
| 12-26 18:17 | +5 | ZEC | DOWN | 0.55 | open |  |
| 12-26 18:17 | +10 stop | ETH | DOWN | 0.63 | 0.47 | -1.95 |
| 12-26 18:16 | +10 stop | SOL | DOWN | 0.58 | 0.42 | -1.96 |
| 12-26 18:16 | +20 | SOL | DOWN | 0.58 | open |  |
| 12-26 18:16 | +15 | SOL | DOWN | 0.58 | open |  |
| 12-26 18:16 | +10 | SOL | DOWN | 0.58 | open |  |
| 12-26 18:16 | +5 | SOL | DOWN | 0.58 | 0.66 | 0.46 |

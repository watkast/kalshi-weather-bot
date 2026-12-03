# Range-Scalp Bot

*Updated Thu Dec 03 03:22 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 78044 | 68064 | 9980 (173) | 6 | $-21248.49 | -4.3% |
| **+10¢** | 58056 | 46385 | 11671 (220) | 5 | $-20009.41 | -5.5% |
| **+15¢** | 48625 | 36059 | 12566 (280) | 3 | $-18018.90 | -5.9% |
| **+20¢** | 43268 | 30044 | 13224 (350) | 3 | $-16358.69 | -6.0% |
| **+10¢ (15¢ stop)** | 95024 | 94795 | 229 (138) | 1 | $-35333.86 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-03 03:22 | +15 | BTC | UP | 0.69 | open |  |
| 12-03 03:22 | +10 | BTC | UP | 0.71 | open |  |
| 12-03 03:22 | +5 | BTC | UP | 0.70 | open |  |
| 12-03 03:22 | +10 stop | BTC | UP | 0.70 | open |  |
| 12-03 03:20 | +10 stop | SOL | DOWN | 0.58 | 0.30 | -3.13 |
| 12-03 03:20 | +10 stop | ZEC | DOWN | 0.56 | 0.39 | -2.05 |
| 12-03 03:20 | +10 stop | XRP | DOWN | 0.67 | 0.79 | 0.92 |
| 12-03 03:20 | +5 | XRP | DOWN | 0.67 | 0.79 | 0.92 |
| 12-03 03:19 | +10 stop | BTC | DOWN | 0.61 | 0.46 | -1.85 |
| 12-03 03:19 | +10 stop | ETH | DOWN | 0.59 | 0.35 | -2.73 |
| 12-03 03:19 | +20 | ETH | DOWN | 0.59 | open |  |
| 12-03 03:19 | +15 | ETH | DOWN | 0.59 | open |  |
| 12-03 03:19 | +10 | ETH | DOWN | 0.59 | open |  |
| 12-03 03:19 | +5 | ETH | DOWN | 0.61 | open |  |
| 12-03 03:19 | +5 | BNB | DOWN | 0.51 | open |  |
| 12-03 03:19 | +5 | ZEC | DOWN | 0.53 | open |  |
| 12-03 03:19 | +10 stop | BNB | DOWN | 0.57 | 0.35 | -2.54 |
| 12-03 03:19 | +10 stop | DOGE | DOWN | 0.61 | 0.39 | -2.54 |
| 12-03 03:19 | +5 | DOGE | DOWN | 0.61 | open |  |
| 12-03 03:19 | +5 | BNB | DOWN | 0.57 | 0.63 | 0.25 |
| 12-03 03:19 | +10 stop | SOL | DOWN | 0.65 | 0.50 | -1.84 |
| 12-03 03:19 | +10 | SOL | DOWN | 0.65 | open |  |
| 12-03 03:19 | +5 | SOL | DOWN | 0.65 | open |  |
| 12-03 03:19 | +10 stop | HYPE | UP | 0.60 | 0.75 | 1.19 |
| 12-03 03:19 | +10 | HYPE | UP | 0.60 | 0.75 | 1.19 |
| 12-03 03:19 | +5 | HYPE | UP | 0.61 | 0.75 | 1.09 |
| 12-03 03:19 | +10 stop | ZEC | DOWN | 0.60 | 0.42 | -2.15 |
| 12-03 03:19 | +10 | ZEC | DOWN | 0.59 | open |  |
| 12-03 03:19 | +5 | ZEC | DOWN | 0.58 | 0.63 | 0.19 |
| 12-03 03:19 | +10 stop | NEAR | UP | 0.70 | 0.82 | 0.94 |
| 12-03 03:19 | +15 | NEAR | UP | 0.70 | 0.93 | 2.05 |
| 12-03 03:19 | +10 | NEAR | UP | 0.70 | 0.82 | 0.94 |
| 12-03 03:19 | +5 | NEAR | UP | 0.70 | 0.82 | 0.94 |
| 12-03 03:18 | +10 stop | DOGE | UP | 0.39 | 0.61 | 1.86 |
| 12-03 03:18 | +5 | DOGE | UP | 0.39 | 0.61 | 1.86 |
| 12-03 03:18 | +5 | BNB | UP | 0.37 | 0.68 | 2.77 |
| 12-03 03:18 | +10 stop | SOL | UP | 0.35 | 0.62 | 2.37 |
| 12-03 03:18 | +10 | SOL | UP | 0.36 | 0.62 | 2.26 |
| 12-03 03:18 | +5 | SOL | UP | 0.36 | 0.62 | 2.26 |
| 12-03 03:18 | +5 | XRP | UP | 0.32 | 0.61 | 2.57 |

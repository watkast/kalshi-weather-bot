# Range-Scalp Bot

*Updated Tue Dec 22 18:29 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 96231 | 83941 | 12290 (251) | 3 | $-25878.31 | -4.3% |
| **+10¢** | 71249 | 56872 | 14377 (307) | 3 | $-24506.87 | -5.5% |
| **+15¢** | 59635 | 44168 | 15467 (391) | 4 | $-21992.43 | -5.9% |
| **+20¢** | 53019 | 36749 | 16270 (481) | 4 | $-19884.52 | -6.0% |
| **+10¢ (15¢ stop)** | 116153 | 115811 | 342 (203) | 0 | $-41927.25 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-22 18:25 | +10 stop | ZEC | UP | 0.71 | 0.83 | 0.95 |
| 12-22 18:25 | +10 | ZEC | UP | 0.71 | 0.83 | 0.95 |
| 12-22 18:25 | +5 | ZEC | UP | 0.71 | 0.83 | 0.95 |
| 12-22 18:24 | +10 stop | HYPE | UP | 0.60 | 0.71 | 0.78 |
| 12-22 18:23 | +10 stop | XRP | UP | 0.61 | 0.71 | 0.68 |
| 12-22 18:23 | +10 stop | ZEC | DOWN | 0.66 | 0.76 | 0.71 |
| 12-22 18:23 | +20 | ZEC | DOWN | 0.66 | open |  |
| 12-22 18:23 | +15 | ZEC | DOWN | 0.66 | open |  |
| 12-22 18:23 | +10 | ZEC | DOWN | 0.66 | 0.76 | 0.71 |
| 12-22 18:23 | +5 | ZEC | DOWN | 0.66 | 0.76 | 0.71 |
| 12-22 18:22 | +10 stop | HYPE | UP | 0.63 | 0.41 | -2.54 |
| 12-22 18:22 | +10 stop | NEAR | UP | 0.65 | 0.78 | 1.01 |
| 12-22 18:22 | +5 | SOL | UP | 0.59 | 0.69 | 0.68 |
| 12-22 18:21 | +15 | DOGE | UP | 0.61 | 0.81 | 1.72 |
| 12-22 18:21 | +10 | DOGE | UP | 0.61 | 0.73 | 0.89 |
| 12-22 18:21 | +5 | DOGE | UP | 0.61 | 0.66 | 0.17 |
| 12-22 18:21 | +10 stop | XRP | DOWN | 0.69 | 0.48 | -2.39 |
| 12-22 18:21 | +20 | XRP | DOWN | 0.69 | open |  |
| 12-22 18:21 | +15 | XRP | DOWN | 0.69 | open |  |
| 12-22 18:21 | +10 | XRP | DOWN | 0.69 | open |  |
| 12-22 18:21 | +5 | XRP | DOWN | 0.69 | open |  |
| 12-22 18:21 | +10 stop | ETH | UP | 0.71 | 0.86 | 1.26 |
| 12-22 18:21 | +5 | ETH | UP | 0.71 | 0.77 | 0.32 |
| 12-22 18:21 | +5 | SOL | UP | 0.52 | 0.60 | 0.50 |
| 12-22 18:19 | +10 stop | BNB | UP | 0.71 | 0.81 | 0.74 |
| 12-22 18:19 | +15 | BNB | UP | 0.71 | 0.86 | 1.26 |
| 12-22 18:19 | +10 | BNB | UP | 0.71 | 0.81 | 0.74 |
| 12-22 18:19 | +5 | BNB | UP | 0.71 | 0.76 | 0.22 |
| 12-22 18:19 | +10 stop | HYPE | DOWN | 0.49 | 0.31 | -2.13 |
| 12-22 18:19 | +10 stop | DOGE | UP | 0.63 | 0.73 | 0.70 |
| 12-22 18:19 | +10 stop | NEAR | UP | 0.55 | 0.73 | 1.48 |
| 12-22 18:19 | +5 | SOL | UP | 0.50 | 0.63 | 0.97 |
| 12-22 18:19 | +10 stop | BTC | UP | 0.60 | 0.73 | 0.99 |
| 12-22 18:19 | +10 stop | ZEC | DOWN | 0.66 | 0.77 | 0.81 |
| 12-22 18:19 | +15 | ZEC | DOWN | 0.66 | 0.82 | 1.33 |
| 12-22 18:19 | +10 | ZEC | DOWN | 0.66 | 0.77 | 0.81 |
| 12-22 18:19 | +5 | ZEC | DOWN | 0.66 | 0.77 | 0.81 |
| 12-22 18:18 | +10 stop | DOGE | DOWN | 0.53 | 0.38 | -1.85 |
| 12-22 18:18 | +10 stop | NEAR | DOWN | 0.57 | 0.42 | -1.86 |
| 12-22 18:18 | +20 | NEAR | DOWN | 0.57 | open |  |

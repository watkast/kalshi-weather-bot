# Range-Scalp Bot

*Updated Sun Dec 27 21:28 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 103795 | 90611 | 13184 (270) | 8 | $-27490.01 | -4.2% |
| **+10¢** | 76706 | 61244 | 15462 (329) | 9 | $-26249.23 | -5.4% |
| **+15¢** | 64149 | 47538 | 16611 (413) | 9 | $-23392.09 | -5.8% |
| **+20¢** | 57073 | 39593 | 17480 (513) | 9 | $-21031.82 | -5.9% |
| **+10¢ (15¢ stop)** | 124867 | 124500 | 367 (219) | 0 | $-44316.14 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-27 21:21 | +10 stop | ZEC | DOWN | 0.65 | 0.83 | 1.54 |
| 12-27 21:20 | +10 stop | BTC | DOWN | 0.68 | 0.80 | 0.92 |
| 12-27 21:20 | +10 stop | SOL | DOWN | 0.68 | 0.79 | 0.82 |
| 12-27 21:19 | +10 stop | NEAR | DOWN | 0.69 | 0.80 | 0.83 |
| 12-27 21:19 | +5 | NEAR | DOWN | 0.69 | 0.80 | 0.83 |
| 12-27 21:19 | +10 stop | BNB | DOWN | 0.60 | 0.77 | 1.40 |
| 12-27 21:19 | +10 stop | DOGE | DOWN | 0.64 | 0.77 | 1.00 |
| 12-27 21:19 | +10 stop | ETH | DOWN | 0.63 | 0.75 | 0.89 |
| 12-27 21:19 | +10 stop | HYPE | DOWN | 0.66 | 0.84 | 1.54 |
| 12-27 21:19 | +10 stop | XRP | DOWN | 0.60 | 0.75 | 1.19 |
| 12-27 21:19 | +10 stop | ZEC | UP | 0.58 | 0.41 | -2.05 |
| 12-27 21:18 | +10 stop | BTC | DOWN | 0.64 | 0.48 | -1.95 |
| 12-27 21:18 | +10 stop | SOL | DOWN | 0.70 | 0.53 | -2.03 |
| 12-27 21:18 | +10 stop | NEAR | DOWN | 0.59 | 0.76 | 1.40 |
| 12-27 21:18 | +5 | NEAR | DOWN | 0.62 | 0.76 | 1.10 |
| 12-27 21:17 | +10 stop | XRP | DOWN | 0.58 | 0.74 | 1.28 |
| 12-27 21:17 | +10 stop | ETH | DOWN | 0.62 | 0.74 | 0.89 |
| 12-27 21:17 | +10 stop | BNB | DOWN | 0.53 | 0.64 | 0.75 |
| 12-27 21:17 | +10 stop | DOGE | DOWN | 0.57 | 0.68 | 0.76 |
| 12-27 21:17 | +10 stop | HYPE | DOWN | 0.63 | 0.73 | 0.69 |
| 12-27 21:16 | +5 | XRP | UP | 0.62 | open |  |
| 12-27 21:15 | +10 stop | NEAR | UP | 0.55 | 0.65 | 0.66 |
| 12-27 21:15 | +20 | NEAR | UP | 0.55 | open |  |
| 12-27 21:15 | +15 | NEAR | UP | 0.55 | open |  |
| 12-27 21:15 | +10 | NEAR | UP | 0.59 | open |  |
| 12-27 21:15 | +5 | NEAR | UP | 0.58 | 0.65 | 0.36 |
| 12-27 21:15 | +10 stop | ZEC | UP | 0.65 | 0.50 | -1.84 |
| 12-27 21:15 | +20 | ZEC | UP | 0.65 | open |  |
| 12-27 21:15 | +15 | ZEC | UP | 0.65 | open |  |
| 12-27 21:15 | +10 | ZEC | UP | 0.65 | open |  |
| 12-27 21:15 | +5 | ZEC | UP | 0.66 | open |  |
| 12-27 21:15 | +10 stop | BNB | UP | 0.68 | 0.36 | -3.53 |
| 12-27 21:15 | +20 | BNB | UP | 0.68 | open |  |
| 12-27 21:15 | +15 | BNB | UP | 0.68 | open |  |
| 12-27 21:15 | +10 | BNB | UP | 0.68 | open |  |
| 12-27 21:15 | +5 | BNB | UP | 0.68 | open |  |
| 12-27 21:15 | +10 stop | BTC | UP | 0.65 | 0.43 | -2.54 |
| 12-27 21:15 | +20 | BTC | UP | 0.65 | open |  |
| 12-27 21:15 | +15 | BTC | UP | 0.64 | open |  |
| 12-27 21:15 | +10 | BTC | UP | 0.64 | open |  |

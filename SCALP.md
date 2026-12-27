# Range-Scalp Bot

*Updated Sun Dec 27 22:50 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 103887 | 90672 | 13215 (270) | 1 | $-27660.57 | -4.2% |
| **+10¢** | 76779 | 61284 | 15495 (329) | 1 | $-26425.52 | -5.5% |
| **+15¢** | 64211 | 47564 | 16647 (413) | 3 | $-23582.84 | -5.9% |
| **+20¢** | 57131 | 39614 | 17517 (513) | 5 | $-21229.52 | -5.9% |
| **+10¢ (15¢ stop)** | 124971 | 124604 | 367 (219) | 1 | $-44344.55 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-27 22:50 | +10 stop | HYPE | UP | 0.57 | open |  |
| 12-27 22:47 | +5 | DOGE | UP | 0.66 | 0.72 | 0.29 |
| 12-27 22:47 | +10 stop | BTC | UP | 0.69 | 0.82 | 1.04 |
| 12-27 22:47 | +20 | BTC | UP | 0.69 | open |  |
| 12-27 22:47 | +15 | BTC | UP | 0.69 | open |  |
| 12-27 22:47 | +10 | BTC | UP | 0.69 | 0.82 | 1.04 |
| 12-27 22:47 | +5 | BTC | UP | 0.69 | 0.74 | 0.21 |
| 12-27 22:47 | +5 | NEAR | UP | 0.70 | 0.79 | 0.63 |
| 12-27 22:47 | +10 stop | SOL | UP | 0.71 | 0.82 | 0.84 |
| 12-27 22:47 | +20 | SOL | UP | 0.71 | open |  |
| 12-27 22:47 | +15 | SOL | UP | 0.70 | open |  |
| 12-27 22:47 | +10 | SOL | UP | 0.70 | 0.80 | 0.73 |
| 12-27 22:47 | +5 | SOL | UP | 0.68 | 0.77 | 0.59 |
| 12-27 22:46 | +10 stop | BNB | UP | 0.66 | 0.84 | 1.54 |
| 12-27 22:46 | +20 | BNB | UP | 0.65 | open |  |
| 12-27 22:46 | +15 | BNB | UP | 0.65 | 0.84 | 1.64 |
| 12-27 22:46 | +10 | BNB | UP | 0.65 | 0.75 | 0.70 |
| 12-27 22:46 | +5 | BNB | UP | 0.65 | 0.71 | 0.29 |
| 12-27 22:46 | +10 stop | DOGE | UP | 0.60 | 0.72 | 0.88 |
| 12-27 22:46 | +20 | DOGE | UP | 0.60 | 0.82 | 1.92 |
| 12-27 22:46 | +15 | DOGE | UP | 0.60 | 0.82 | 1.92 |
| 12-27 22:46 | +10 | DOGE | UP | 0.60 | 0.72 | 0.88 |
| 12-27 22:46 | +5 | DOGE | UP | 0.60 | 0.65 | 0.17 |
| 12-27 22:46 | +10 stop | HYPE | DOWN | 0.64 | 0.49 | -1.85 |
| 12-27 22:46 | +20 | HYPE | DOWN | 0.64 | open |  |
| 12-27 22:46 | +15 | HYPE | DOWN | 0.64 | open |  |
| 12-27 22:46 | +10 | HYPE | DOWN | 0.64 | open |  |
| 12-27 22:46 | +5 | HYPE | DOWN | 0.64 | open |  |
| 12-27 22:46 | +10 stop | XRP | UP | 0.65 | 0.75 | 0.70 |
| 12-27 22:46 | +20 | XRP | UP | 0.65 | 0.85 | 1.75 |
| 12-27 22:46 | +15 | XRP | UP | 0.65 | 0.85 | 1.75 |
| 12-27 22:46 | +10 | XRP | UP | 0.65 | 0.75 | 0.70 |
| 12-27 22:46 | +5 | XRP | UP | 0.65 | 0.70 | 0.19 |
| 12-27 22:45 | +10 stop | NEAR | UP | 0.70 | 0.80 | 0.73 |
| 12-27 22:45 | +20 | NEAR | UP | 0.70 | open |  |
| 12-27 22:45 | +15 | NEAR | UP | 0.70 | 0.85 | 1.26 |
| 12-27 22:45 | +10 | NEAR | UP | 0.70 | 0.80 | 0.73 |
| 12-27 22:45 | +5 | NEAR | UP | 0.68 | 0.73 | 0.23 |
| 12-27 22:45 | +10 stop | ZEC | UP | 0.55 | 0.74 | 1.58 |
| 12-27 22:45 | +20 | ZEC | UP | 0.55 | 0.77 | 1.89 |

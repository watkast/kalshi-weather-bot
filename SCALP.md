# Range-Scalp Bot

*Updated Thu Dec 31 22:13 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 108705 | 94845 | 13860 (285) | 6 | $-29136.45 | -4.3% |
| **+10¢** | 80348 | 64096 | 16252 (356) | 6 | $-27794.25 | -5.5% |
| **+15¢** | 67182 | 49712 | 17470 (448) | 6 | $-24953.19 | -5.9% |
| **+20¢** | 59774 | 41407 | 18367 (551) | 6 | $-22380.61 | -6.0% |
| **+10¢ (15¢ stop)** | 130668 | 130278 | 390 (235) | 0 | $-46200.97 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-31 22:11 | +10 stop | ZEC | UP | 0.62 | 0.80 | 1.52 |
| 12-31 22:10 | +10 stop | HYPE | UP | 0.59 | 0.74 | 1.19 |
| 12-31 22:10 | +10 stop | ZEC | DOWN | 0.60 | 0.41 | -2.24 |
| 12-31 22:08 | +10 stop | ZEC | UP | 0.71 | 0.46 | -2.83 |
| 12-31 22:07 | +10 stop | NEAR | UP | 0.66 | 0.83 | 1.44 |
| 12-31 22:06 | +10 stop | NEAR | UP | 0.58 | 0.68 | 0.66 |
| 12-31 22:06 | +10 stop | XRP | UP | 0.63 | 0.73 | 0.69 |
| 12-31 22:06 | +15 | XRP | UP | 0.63 | 0.82 | 1.62 |
| 12-31 22:06 | +10 | XRP | UP | 0.63 | 0.73 | 0.69 |
| 12-31 22:06 | +5 | XRP | UP | 0.63 | 0.68 | 0.17 |
| 12-31 22:05 | +10 stop | HYPE | UP | 0.63 | 0.77 | 1.10 |
| 12-31 22:05 | +10 stop | SOL | UP | 0.68 | 0.80 | 0.92 |
| 12-31 22:05 | +5 | XRP | UP | 0.67 | 0.72 | 0.19 |
| 12-31 22:04 | +10 stop | XRP | UP | 0.53 | 0.72 | 1.57 |
| 12-31 22:04 | +20 | XRP | UP | 0.53 | 0.73 | 1.68 |
| 12-31 22:04 | +15 | XRP | UP | 0.53 | 0.72 | 1.57 |
| 12-31 22:04 | +10 | XRP | UP | 0.52 | 0.72 | 1.67 |
| 12-31 22:04 | +5 | XRP | UP | 0.52 | 0.57 | 0.14 |
| 12-31 22:04 | +10 stop | DOGE | UP | 0.60 | 0.71 | 0.78 |
| 12-31 22:03 | +10 stop | HYPE | DOWN | 0.61 | 0.36 | -2.84 |
| 12-31 22:03 | +20 | HYPE | DOWN | 0.61 | open |  |
| 12-31 22:03 | +15 | HYPE | DOWN | 0.62 | open |  |
| 12-31 22:03 | +10 | HYPE | DOWN | 0.62 | open |  |
| 12-31 22:03 | +5 | HYPE | DOWN | 0.62 | open |  |
| 12-31 22:02 | +10 stop | BNB | UP | 0.64 | 0.75 | 0.79 |
| 12-31 22:02 | +10 stop | DOGE | DOWN | 0.59 | 0.41 | -2.14 |
| 12-31 22:01 | +10 stop | BTC | UP | 0.63 | 0.83 | 1.73 |
| 12-31 22:01 | +20 | BTC | UP | 0.63 | 0.83 | 1.73 |
| 12-31 22:01 | +15 | BTC | UP | 0.63 | 0.83 | 1.73 |
| 12-31 22:01 | +10 | BTC | UP | 0.63 | 0.83 | 1.73 |
| 12-31 22:01 | +5 | BTC | UP | 0.63 | 0.70 | 0.38 |
| 12-31 22:01 | +10 stop | NEAR | DOWN | 0.53 | 0.28 | -2.83 |
| 12-31 22:01 | +20 | NEAR | DOWN | 0.53 | open |  |
| 12-31 22:01 | +15 | NEAR | DOWN | 0.53 | open |  |
| 12-31 22:01 | +10 | NEAR | DOWN | 0.53 | open |  |
| 12-31 22:01 | +5 | NEAR | DOWN | 0.53 | open |  |
| 12-31 22:01 | +10 stop | BNB | DOWN | 0.51 | 0.36 | -1.85 |
| 12-31 22:01 | +20 | BNB | DOWN | 0.51 | open |  |
| 12-31 22:01 | +15 | BNB | DOWN | 0.51 | open |  |
| 12-31 22:01 | +10 | BNB | DOWN | 0.51 | open |  |

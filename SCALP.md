# Range-Scalp Bot

*Updated Wed Dec 23 07:14 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 97111 | 84707 | 12404 (251) | 2 | $-26179.23 | -4.3% |
| **+10¢** | 71882 | 57367 | 14515 (307) | 2 | $-24829.62 | -5.5% |
| **+15¢** | 60169 | 44555 | 15614 (391) | 3 | $-22280.97 | -5.9% |
| **+20¢** | 53501 | 37077 | 16424 (482) | 4 | $-20130.60 | -6.0% |
| **+10¢ (15¢ stop)** | 117167 | 116825 | 342 (203) | 0 | $-42246.14 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-23 07:13 | +15 | BTC | UP | 0.62 | 0.94 | 2.95 |
| 12-23 07:13 | +10 | BTC | UP | 0.63 | 0.94 | 2.85 |
| 12-23 07:13 | +5 | BTC | UP | 0.63 | 0.94 | 2.85 |
| 12-23 07:13 | +10 stop | SOL | UP | 0.68 | 0.85 | 1.45 |
| 12-23 07:13 | +20 | SOL | UP | 0.68 | 0.97 | 2.76 |
| 12-23 07:13 | +15 | SOL | UP | 0.69 | 0.85 | 1.36 |
| 12-23 07:13 | +10 | SOL | UP | 0.69 | 0.85 | 1.36 |
| 12-23 07:13 | +5 | SOL | UP | 0.69 | 0.85 | 1.36 |
| 12-23 07:13 | +10 stop | BTC | UP | 0.71 | 0.94 | 2.07 |
| 12-23 07:13 | +20 | BTC | UP | 0.70 | 0.94 | 2.17 |
| 12-23 07:12 | +10 stop | ZEC | UP | 0.66 | 0.40 | -2.93 |
| 12-23 07:12 | +5 | ZEC | UP | 0.66 | open |  |
| 12-23 07:10 | +10 stop | NEAR | UP | 0.58 | 0.70 | 0.88 |
| 12-23 07:10 | +10 | NEAR | UP | 0.58 | 0.70 | 0.88 |
| 12-23 07:10 | +5 | NEAR | UP | 0.58 | 0.70 | 0.88 |
| 12-23 07:10 | +10 stop | DOGE | DOWN | 0.65 | 0.80 | 1.22 |
| 12-23 07:09 | +10 stop | ZEC | UP | 0.65 | 0.46 | -2.24 |
| 12-23 07:09 | +5 | ZEC | UP | 0.65 | 0.74 | 0.60 |
| 12-23 07:09 | +10 stop | XRP | DOWN | 0.53 | 0.65 | 0.86 |
| 12-23 07:08 | +10 stop | ZEC | DOWN | 0.46 | 0.59 | 0.95 |
| 12-23 07:08 | +5 | ZEC | DOWN | 0.46 | 0.59 | 0.95 |
| 12-23 07:08 | +10 stop | NEAR | DOWN | 0.67 | 0.50 | -2.04 |
| 12-23 07:08 | +10 stop | DOGE | DOWN | 0.66 | 0.45 | -2.44 |
| 12-23 07:07 | +5 | NEAR | UP | 0.53 | 0.75 | 1.88 |
| 12-23 07:07 | +10 stop | DOGE | UP | 0.57 | 0.39 | -2.15 |
| 12-23 07:07 | +10 stop | NEAR | UP | 0.57 | 0.39 | -2.15 |
| 12-23 07:07 | +5 | NEAR | UP | 0.57 | 0.64 | 0.35 |
| 12-23 07:06 | +10 stop | DOGE | DOWN | 0.42 | 0.54 | 0.84 |
| 12-23 07:06 | +10 stop | XRP | DOWN | 0.52 | 0.65 | 0.96 |
| 12-23 07:06 | +10 stop | ZEC | UP | 0.68 | 0.50 | -2.14 |
| 12-23 07:06 | +20 | ZEC | UP | 0.68 | open |  |
| 12-23 07:06 | +15 | ZEC | UP | 0.69 | open |  |
| 12-23 07:06 | +10 | ZEC | UP | 0.67 | open |  |
| 12-23 07:06 | +5 | ZEC | UP | 0.67 | 0.76 | 0.61 |
| 12-23 07:05 | +10 stop | HYPE | UP | 0.59 | 0.74 | 1.19 |
| 12-23 07:05 | +10 | HYPE | UP | 0.59 | 0.74 | 1.19 |
| 12-23 07:05 | +5 | HYPE | UP | 0.59 | 0.66 | 0.37 |
| 12-23 07:04 | +5 | NEAR | UP | 0.58 | 0.63 | 0.15 |
| 12-23 07:04 | +10 stop | BTC | UP | 0.68 | 0.78 | 0.71 |
| 12-23 07:02 | +10 stop | BNB | UP | 0.65 | 0.77 | 0.91 |

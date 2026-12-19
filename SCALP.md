# Range-Scalp Bot

*Updated Sat Dec 19 11:13 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 91493 | 79814 | 11679 (235) | 7 | $-24575.45 | -4.3% |
| **+10¢** | 67838 | 54180 | 13658 (292) | 7 | $-23097.38 | -5.4% |
| **+15¢** | 56791 | 42090 | 14701 (373) | 8 | $-20742.04 | -5.8% |
| **+20¢** | 50529 | 35078 | 15451 (457) | 8 | $-18575.14 | -5.9% |
| **+10¢ (15¢ stop)** | 110648 | 110338 | 310 (188) | 2 | $-40143.14 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-19 11:13 | +10 stop | DOGE | DOWN | 0.62 | open |  |
| 12-19 11:13 | +10 stop | BTC | DOWN | 0.65 | 0.76 | 0.81 |
| 12-19 11:13 | +20 | BTC | DOWN | 0.65 | open |  |
| 12-19 11:13 | +15 | BTC | DOWN | 0.65 | open |  |
| 12-19 11:13 | +10 | BTC | DOWN | 0.65 | 0.76 | 0.81 |
| 12-19 11:13 | +5 | BTC | DOWN | 0.66 | 0.76 | 0.71 |
| 12-19 11:13 | +10 stop | NEAR | DOWN | 0.66 | open |  |
| 12-19 11:13 | +20 | NEAR | DOWN | 0.66 | open |  |
| 12-19 11:13 | +15 | NEAR | DOWN | 0.66 | open |  |
| 12-19 11:13 | +10 | NEAR | DOWN | 0.66 | open |  |
| 12-19 11:13 | +5 | NEAR | DOWN | 0.66 | open |  |
| 12-19 11:12 | +10 stop | DOGE | UP | 0.58 | 0.43 | -1.86 |
| 12-19 11:12 | +20 | DOGE | UP | 0.58 | open |  |
| 12-19 11:12 | +15 | DOGE | UP | 0.58 | open |  |
| 12-19 11:12 | +10 | DOGE | UP | 0.58 | open |  |
| 12-19 11:12 | +5 | DOGE | UP | 0.58 | open |  |
| 12-19 11:11 | +10 stop | ZEC | UP | 0.54 | 0.39 | -1.85 |
| 12-19 11:11 | +15 | ZEC | UP | 0.54 | open |  |
| 12-19 11:11 | +10 | ZEC | UP | 0.54 | open |  |
| 12-19 11:11 | +5 | ZEC | UP | 0.54 | open |  |
| 12-19 11:11 | +10 stop | ETH | DOWN | 0.63 | 0.74 | 0.79 |
| 12-19 11:09 | +10 stop | SOL | DOWN | 0.56 | 0.77 | 1.79 |
| 12-19 11:09 | +10 stop | ZEC | UP | 0.69 | 0.53 | -1.93 |
| 12-19 11:08 | +10 stop | BTC | DOWN | 0.49 | 0.26 | -2.62 |
| 12-19 11:07 | +10 stop | ZEC | DOWN | 0.60 | 0.44 | -1.95 |
| 12-19 11:06 | +10 stop | NEAR | UP | 0.46 | 0.62 | 1.25 |
| 12-19 11:06 | +10 stop | DOGE | UP | 0.68 | 0.78 | 0.71 |
| 12-19 11:06 | +15 | DOGE | UP | 0.67 | 0.83 | 1.34 |
| 12-19 11:06 | +10 | DOGE | UP | 0.67 | 0.78 | 0.81 |
| 12-19 11:06 | +5 | DOGE | UP | 0.66 | 0.71 | 0.20 |
| 12-19 11:05 | +10 stop | ETH | DOWN | 0.60 | 0.79 | 1.61 |
| 12-19 11:05 | +10 stop | BTC | DOWN | 0.60 | 0.72 | 0.88 |
| 12-19 11:04 | +10 stop | NEAR | UP | 0.70 | 0.54 | -1.97 |
| 12-19 11:04 | +10 | NEAR | UP | 0.70 | 0.84 | 1.11 |
| 12-19 11:04 | +5 | NEAR | UP | 0.70 | 0.80 | 0.69 |
| 12-19 11:04 | +10 stop | ZEC | UP | 0.51 | 0.32 | -2.24 |
| 12-19 11:04 | +10 stop | HYPE | DOWN | 0.71 | 0.87 | 1.37 |
| 12-19 11:03 | +10 stop | ZEC | DOWN | 0.58 | 0.40 | -2.15 |
| 12-19 11:03 | +10 stop | SOL | DOWN | 0.52 | 0.66 | 1.06 |
| 12-19 11:02 | +10 stop | ETH | UP | 0.66 | 0.43 | -2.64 |

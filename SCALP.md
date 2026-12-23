# Range-Scalp Bot

*Updated Wed Dec 23 22:28 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 97861 | 85363 | 12498 (251) | 3 | $-26401.27 | -4.3% |
| **+10¢** | 72429 | 57802 | 14627 (307) | 3 | $-25056.72 | -5.5% |
| **+15¢** | 60638 | 44910 | 15728 (391) | 4 | $-22413.86 | -5.9% |
| **+20¢** | 53923 | 37381 | 16542 (483) | 3 | $-20200.79 | -6.0% |
| **+10¢ (15¢ stop)** | 118057 | 117715 | 342 (203) | 0 | $-42492.41 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-23 22:25 | +10 stop | SOL | DOWN | 0.68 | 0.79 | 0.82 |
| 12-23 22:24 | +10 stop | ZEC | DOWN | 0.70 | 0.94 | 2.18 |
| 12-23 22:24 | +20 | ZEC | DOWN | 0.70 | 0.94 | 2.18 |
| 12-23 22:24 | +15 | ZEC | DOWN | 0.70 | 0.94 | 2.18 |
| 12-23 22:24 | +10 | ZEC | DOWN | 0.70 | 0.94 | 2.18 |
| 12-23 22:24 | +5 | ZEC | DOWN | 0.70 | 0.79 | 0.63 |
| 12-23 22:23 | +15 | DOGE | DOWN | 0.61 | open |  |
| 12-23 22:22 | +10 stop | HYPE | DOWN | 0.67 | 0.46 | -2.44 |
| 12-23 22:22 | +15 | HYPE | DOWN | 0.67 | open |  |
| 12-23 22:22 | +10 | HYPE | DOWN | 0.67 | open |  |
| 12-23 22:22 | +5 | HYPE | DOWN | 0.67 | open |  |
| 12-23 22:22 | +10 stop | NEAR | UP | 0.71 | 0.82 | 0.84 |
| 12-23 22:22 | +20 | NEAR | UP | 0.71 | 0.94 | 2.15 |
| 12-23 22:22 | +15 | NEAR | UP | 0.71 | 0.86 | 1.26 |
| 12-23 22:22 | +10 | NEAR | UP | 0.71 | 0.82 | 0.84 |
| 12-23 22:22 | +5 | NEAR | UP | 0.71 | 0.77 | 0.32 |
| 12-23 22:22 | +10 stop | DOGE | DOWN | 0.65 | 0.50 | -1.84 |
| 12-23 22:21 | +10 stop | BNB | UP | 0.22 | 0.59 | 3.40 |
| 12-23 22:21 | +10 | BNB | UP | 0.22 | 0.59 | 3.40 |
| 12-23 22:21 | +5 | BNB | UP | 0.22 | 0.59 | 3.40 |
| 12-23 22:21 | +10 stop | DOGE | UP | 0.61 | 0.37 | -2.74 |
| 12-23 22:21 | +10 stop | XRP | UP | 0.63 | 0.19 | -4.68 |
| 12-23 22:21 | +20 | XRP | UP | 0.63 | open |  |
| 12-23 22:21 | +15 | XRP | UP | 0.63 | open |  |
| 12-23 22:21 | +10 | XRP | UP | 0.63 | open |  |
| 12-23 22:21 | +5 | XRP | UP | 0.63 | open |  |
| 12-23 22:20 | +10 stop | ZEC | DOWN | 0.52 | 0.74 | 1.88 |
| 12-23 22:20 | +5 | ZEC | DOWN | 0.58 | 0.74 | 1.28 |
| 12-23 22:20 | +10 stop | SOL | DOWN | 0.56 | 0.79 | 2.00 |
| 12-23 22:20 | +10 stop | DOGE | DOWN | 0.55 | 0.36 | -2.25 |
| 12-23 22:20 | +15 | DOGE | DOWN | 0.55 | 0.70 | 1.17 |
| 12-23 22:20 | +10 stop | BNB | DOWN | 0.70 | 0.49 | -2.43 |
| 12-23 22:19 | +5 | XRP | DOWN | 0.70 | 0.75 | 0.21 |
| 12-23 22:19 | +10 stop | BTC | DOWN | 0.71 | 0.48 | -2.63 |
| 12-23 22:19 | +10 stop | HYPE | UP | 0.57 | 0.25 | -3.52 |
| 12-23 22:19 | +5 | HYPE | UP | 0.57 | 0.63 | 0.25 |
| 12-23 22:19 | +5 | ZEC | UP | 0.50 | 0.57 | 0.34 |
| 12-23 22:18 | +15 | SOL | UP | 0.66 | open |  |
| 12-23 22:18 | +10 stop | ZEC | UP | 0.62 | 0.45 | -2.05 |
| 12-23 22:18 | +10 stop | SOL | UP | 0.66 | 0.49 | -2.04 |

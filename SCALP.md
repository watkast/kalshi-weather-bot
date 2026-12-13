# Range-Scalp Bot

*Updated Sun Dec 13 23:24 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 85822 | 74834 | 10988 (215) | 2 | $-23325.15 | -4.3% |
| **+10¢** | 63733 | 50879 | 12854 (268) | 2 | $-22024.55 | -5.5% |
| **+15¢** | 53342 | 39500 | 13842 (338) | 2 | $-19954.55 | -6.0% |
| **+20¢** | 47469 | 32908 | 14561 (414) | 3 | $-18085.29 | -6.1% |
| **+10¢ (15¢ stop)** | 104136 | 103849 | 287 (174) | 0 | $-38279.62 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-13 23:21 | +10 stop | NEAR | DOWN | 0.70 | 0.84 | 1.17 |
| 12-13 23:21 | +10 stop | ZEC | DOWN | 0.70 | 0.81 | 0.84 |
| 12-13 23:19 | +10 stop | NEAR | DOWN | 0.62 | 0.75 | 0.99 |
| 12-13 23:19 | +10 stop | HYPE | DOWN | 0.70 | 0.83 | 1.05 |
| 12-13 23:19 | +10 | HYPE | DOWN | 0.70 | 0.83 | 1.05 |
| 12-13 23:19 | +5 | DOGE | DOWN | 0.61 | 0.71 | 0.68 |
| 12-13 23:19 | +10 stop | ZEC | DOWN | 0.57 | 0.68 | 0.76 |
| 12-13 23:19 | +5 | XRP | DOWN | 0.64 | 0.74 | 0.69 |
| 12-13 23:19 | +5 | HYPE | DOWN | 0.69 | 0.79 | 0.72 |
| 12-13 23:19 | +10 stop | DOGE | DOWN | 0.67 | 0.77 | 0.71 |
| 12-13 23:19 | +10 | DOGE | DOWN | 0.67 | 0.77 | 0.71 |
| 12-13 23:18 | +5 | ZEC | UP | 0.53 | open |  |
| 12-13 23:17 | +10 stop | BTC | DOWN | 0.71 | 0.82 | 0.84 |
| 12-13 23:17 | +20 | BTC | DOWN | 0.70 | 0.92 | 1.94 |
| 12-13 23:17 | +15 | BTC | DOWN | 0.70 | 0.85 | 1.26 |
| 12-13 23:17 | +5 | NEAR | UP | 0.59 | open |  |
| 12-13 23:17 | +10 | BTC | DOWN | 0.71 | 0.82 | 0.84 |
| 12-13 23:17 | +5 | BTC | DOWN | 0.71 | 0.80 | 0.63 |
| 12-13 23:17 | +5 | DOGE | DOWN | 0.61 | 0.68 | 0.37 |
| 12-13 23:16 | +10 stop | NEAR | UP | 0.50 | 0.30 | -2.33 |
| 12-13 23:16 | +20 | NEAR | UP | 0.50 | open |  |
| 12-13 23:16 | +15 | NEAR | UP | 0.50 | open |  |
| 12-13 23:16 | +10 | NEAR | UP | 0.50 | open |  |
| 12-13 23:16 | +5 | NEAR | UP | 0.50 | 0.56 | 0.24 |
| 12-13 23:16 | +10 stop | HYPE | DOWN | 0.58 | 0.68 | 0.66 |
| 12-13 23:16 | +20 | HYPE | DOWN | 0.58 | 0.79 | 1.80 |
| 12-13 23:16 | +15 | HYPE | DOWN | 0.58 | 0.79 | 1.80 |
| 12-13 23:16 | +10 | HYPE | DOWN | 0.58 | 0.68 | 0.66 |
| 12-13 23:16 | +5 | HYPE | DOWN | 0.58 | 0.63 | 0.15 |
| 12-13 23:16 | +10 stop | SOL | DOWN | 0.66 | 0.77 | 0.81 |
| 12-13 23:16 | +20 | SOL | DOWN | 0.66 | 0.88 | 1.96 |
| 12-13 23:16 | +15 | SOL | DOWN | 0.66 | 0.81 | 1.23 |
| 12-13 23:16 | +10 | SOL | DOWN | 0.66 | 0.77 | 0.81 |
| 12-13 23:16 | +5 | SOL | DOWN | 0.66 | 0.71 | 0.19 |
| 12-13 23:16 | +10 stop | BNB | DOWN | 0.67 | 0.81 | 1.09 |
| 12-13 23:16 | +20 | BNB | DOWN | 0.67 | open |  |
| 12-13 23:16 | +15 | BNB | DOWN | 0.67 | 0.85 | 1.50 |
| 12-13 23:16 | +10 | BNB | DOWN | 0.67 | 0.77 | 0.73 |
| 12-13 23:16 | +5 | BNB | DOWN | 0.67 | 0.74 | 0.42 |
| 12-13 23:16 | +10 stop | ZEC | UP | 0.54 | 0.37 | -2.05 |

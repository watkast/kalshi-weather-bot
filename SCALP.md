# Range-Scalp Bot

*Updated Mon Dec 28 07:10 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 104393 | 91112 | 13281 (271) | 6 | $-27803.89 | -4.2% |
| **+10¢** | 77165 | 61594 | 15571 (330) | 7 | $-26552.35 | -5.5% |
| **+15¢** | 64538 | 47811 | 16727 (414) | 8 | $-23670.69 | -5.8% |
| **+20¢** | 57439 | 39838 | 17601 (514) | 8 | $-21273.38 | -5.9% |
| **+10¢ (15¢ stop)** | 125624 | 125257 | 367 (219) | 1 | $-44515.05 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-28 07:09 | +10 stop | HYPE | DOWN | 0.70 | open |  |
| 12-28 07:09 | +10 | HYPE | DOWN | 0.70 | open |  |
| 12-28 07:09 | +5 | HYPE | DOWN | 0.70 | 0.77 | 0.42 |
| 12-28 07:09 | +10 stop | HYPE | UP | 0.53 | 0.65 | 0.86 |
| 12-28 07:09 | +15 | HYPE | UP | 0.53 | open |  |
| 12-28 07:09 | +10 | HYPE | UP | 0.53 | 0.65 | 0.86 |
| 12-28 07:09 | +5 | HYPE | UP | 0.54 | 0.65 | 0.76 |
| 12-28 07:07 | +10 stop | BTC | UP | 0.46 | 0.56 | 0.64 |
| 12-28 07:07 | +10 stop | ZEC | DOWN | 0.69 | 0.85 | 1.31 |
| 12-28 07:07 | +10 | ZEC | DOWN | 0.69 | 0.85 | 1.36 |
| 12-28 07:07 | +5 | ZEC | DOWN | 0.69 | 0.78 | 0.62 |
| 12-28 07:07 | +10 stop | SOL | DOWN | 0.64 | 0.80 | 1.31 |
| 12-28 07:06 | +10 stop | BTC | UP | 0.61 | 0.46 | -1.85 |
| 12-28 07:06 | +20 | BTC | UP | 0.61 | open |  |
| 12-28 07:06 | +15 | BTC | UP | 0.61 | open |  |
| 12-28 07:06 | +10 | BTC | UP | 0.60 | open |  |
| 12-28 07:06 | +5 | BTC | UP | 0.60 | open |  |
| 12-28 07:04 | +10 stop | DOGE | DOWN | 0.55 | 0.65 | 0.66 |
| 12-28 07:04 | +10 stop | SOL | UP | 0.62 | 0.46 | -1.95 |
| 12-28 07:04 | +10 | SOL | UP | 0.62 | open |  |
| 12-28 07:04 | +5 | SOL | UP | 0.62 | open |  |
| 12-28 07:04 | +10 stop | BNB | UP | 0.56 | 0.40 | -1.95 |
| 12-28 07:04 | +10 stop | ZEC | UP | 0.53 | 0.28 | -2.83 |
| 12-28 07:04 | +10 stop | NEAR | UP | 0.50 | 0.29 | -2.43 |
| 12-28 07:03 | +10 stop | DOGE | DOWN | 0.42 | 0.56 | 1.04 |
| 12-28 07:03 | +10 stop | BNB | DOWN | 0.54 | 0.37 | -2.05 |
| 12-28 07:03 | +10 stop | HYPE | UP | 0.71 | 0.84 | 1.05 |
| 12-28 07:03 | +20 | HYPE | UP | 0.71 | open |  |
| 12-28 07:03 | +15 | HYPE | UP | 0.70 | 0.86 | 1.36 |
| 12-28 07:03 | +10 | HYPE | UP | 0.70 | 0.84 | 1.15 |
| 12-28 07:03 | +5 | HYPE | UP | 0.71 | 0.84 | 1.05 |
| 12-28 07:03 | +10 stop | ZEC | DOWN | 0.63 | 0.39 | -2.74 |
| 12-28 07:03 | +20 | ZEC | DOWN | 0.61 | 0.85 | 2.14 |
| 12-28 07:03 | +15 | ZEC | DOWN | 0.61 | 0.78 | 1.40 |
| 12-28 07:03 | +10 | ZEC | DOWN | 0.61 | 0.71 | 0.68 |
| 12-28 07:03 | +5 | ZEC | DOWN | 0.61 | 0.71 | 0.68 |
| 12-28 07:03 | +5 | XRP | UP | 0.63 | 0.69 | 0.28 |
| 12-28 07:03 | +10 stop | ETH | UP | 0.49 | 0.34 | -1.84 |
| 12-28 07:03 | +10 stop | BTC | UP | 0.61 | 0.74 | 0.99 |
| 12-28 07:03 | +20 | BTC | UP | 0.61 | 0.82 | 1.82 |

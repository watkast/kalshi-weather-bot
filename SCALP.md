# Range-Scalp Bot

*Updated Mon Dec 07 06:55 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 81555 | 71124 | 10431 (192) | 5 | $-22167.16 | -4.3% |
| **+10¢** | 60613 | 48408 | 12205 (240) | 5 | $-20967.82 | -5.5% |
| **+15¢** | 50779 | 37643 | 13136 (302) | 5 | $-18886.87 | -5.9% |
| **+20¢** | 45197 | 31376 | 13821 (376) | 5 | $-17097.68 | -6.0% |
| **+10¢ (15¢ stop)** | 99073 | 98818 | 255 (151) | 0 | $-36554.16 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-07 06:54 | +10 stop | ZEC | UP | 0.56 | 0.24 | -3.51 |
| 12-07 06:54 | +10 | ZEC | UP | 0.57 | open |  |
| 12-07 06:54 | +5 | ZEC | UP | 0.56 | open |  |
| 12-07 06:54 | +5 | BNB | UP | 0.66 | open |  |
| 12-07 06:53 | +10 stop | BNB | UP | 0.68 | 0.51 | -2.04 |
| 12-07 06:52 | +5 | BTC | DOWN | 0.71 | 0.76 | 0.22 |
| 12-07 06:50 | +10 stop | BTC | DOWN | 0.67 | 0.80 | 1.02 |
| 12-07 06:50 | +5 | BTC | DOWN | 0.66 | 0.75 | 0.60 |
| 12-07 06:50 | +10 stop | HYPE | DOWN | 0.50 | 0.62 | 0.85 |
| 12-07 06:50 | +5 | ZEC | UP | 0.61 | 0.77 | 1.30 |
| 12-07 06:49 | +10 stop | ETH | DOWN | 0.71 | 0.82 | 0.84 |
| 12-07 06:49 | +10 stop | BNB | UP | 0.65 | 0.45 | -2.34 |
| 12-07 06:49 | +20 | BNB | UP | 0.65 | open |  |
| 12-07 06:49 | +15 | BNB | UP | 0.65 | open |  |
| 12-07 06:49 | +10 | BNB | UP | 0.66 | open |  |
| 12-07 06:49 | +5 | BNB | UP | 0.65 | 0.70 | 0.19 |
| 12-07 06:49 | +5 | ZEC | UP | 0.60 | 0.65 | 0.17 |
| 12-07 06:49 | +10 stop | BTC | UP | 0.52 | 0.34 | -2.14 |
| 12-07 06:49 | +10 | BTC | UP | 0.52 | open |  |
| 12-07 06:49 | +5 | BTC | UP | 0.52 | 0.57 | 0.14 |
| 12-07 06:49 | +10 stop | XRP | DOWN | 0.70 | 0.80 | 0.73 |
| 12-07 06:49 | +5 | NEAR | DOWN | 0.61 | 0.71 | 0.68 |
| 12-07 06:48 | +5 | HYPE | UP | 0.57 | open |  |
| 12-07 06:48 | +10 stop | DOGE | UP | 0.41 | 0.61 | 1.66 |
| 12-07 06:48 | +10 stop | HYPE | UP | 0.59 | 0.40 | -2.21 |
| 12-07 06:48 | +10 stop | SOL | UP | 0.62 | 0.27 | -3.81 |
| 12-07 06:48 | +10 stop | ETH | UP | 0.71 | 0.55 | -1.93 |
| 12-07 06:48 | +10 stop | ZEC | UP | 0.59 | 0.77 | 1.51 |
| 12-07 06:48 | +10 | ZEC | UP | 0.59 | 0.77 | 1.51 |
| 12-07 06:48 | +5 | ZEC | UP | 0.59 | 0.65 | 0.28 |
| 12-07 06:48 | +5 | SOL | UP | 0.61 | open |  |
| 12-07 06:48 | +10 stop | NEAR | DOWN | 0.52 | 0.71 | 1.57 |
| 12-07 06:48 | +10 | NEAR | DOWN | 0.54 | 0.71 | 1.37 |
| 12-07 06:48 | +5 | NEAR | DOWN | 0.54 | 0.61 | 0.35 |
| 12-07 06:47 | +10 stop | HYPE | DOWN | 0.46 | 0.59 | 0.95 |
| 12-07 06:47 | +5 | SOL | DOWN | 0.47 | 0.56 | 0.54 |
| 12-07 06:47 | +5 | BNB | UP | 0.70 | 0.81 | 0.84 |
| 12-07 06:47 | +10 stop | BNB | UP | 0.59 | 0.74 | 1.19 |
| 12-07 06:47 | +20 | BNB | UP | 0.59 | 0.81 | 1.92 |
| 12-07 06:47 | +15 | BNB | UP | 0.59 | 0.74 | 1.19 |

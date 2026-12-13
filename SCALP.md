# Range-Scalp Bot

*Updated Sun Dec 13 10:37 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 85688 | 74721 | 10967 (214) | 4 | $-23270.40 | -4.3% |
| **+10¢** | 63619 | 50790 | 12829 (267) | 6 | $-21967.27 | -5.5% |
| **+15¢** | 53245 | 39432 | 13813 (336) | 6 | $-19898.75 | -6.0% |
| **+20¢** | 47376 | 32847 | 14529 (411) | 6 | $-18036.00 | -6.1% |
| **+10¢ (15¢ stop)** | 103938 | 103652 | 286 (174) | 5 | $-38225.42 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-13 10:37 | +10 stop | NEAR | DOWN | 0.59 | open |  |
| 12-13 10:37 | +20 | NEAR | DOWN | 0.59 | open |  |
| 12-13 10:37 | +15 | NEAR | DOWN | 0.59 | open |  |
| 12-13 10:37 | +10 | NEAR | DOWN | 0.59 | open |  |
| 12-13 10:37 | +5 | NEAR | DOWN | 0.59 | 0.67 | 0.43 |
| 12-13 10:36 | +10 stop | SOL | DOWN | 0.71 | open |  |
| 12-13 10:36 | +20 | SOL | DOWN | 0.71 | open |  |
| 12-13 10:36 | +15 | SOL | DOWN | 0.71 | open |  |
| 12-13 10:36 | +10 | SOL | DOWN | 0.71 | open |  |
| 12-13 10:36 | +5 | SOL | DOWN | 0.71 | open |  |
| 12-13 10:36 | +10 stop | DOGE | DOWN | 0.70 | open |  |
| 12-13 10:36 | +20 | DOGE | DOWN | 0.70 | open |  |
| 12-13 10:36 | +15 | DOGE | DOWN | 0.65 | open |  |
| 12-13 10:36 | +10 | DOGE | DOWN | 0.65 | open |  |
| 12-13 10:36 | +5 | DOGE | DOWN | 0.65 | 0.73 | 0.50 |
| 12-13 10:36 | +10 stop | HYPE | UP | 0.71 | open |  |
| 12-13 10:36 | +5 | XRP | DOWN | 0.62 | open |  |
| 12-13 10:35 | +10 stop | XRP | DOWN | 0.59 | open |  |
| 12-13 10:35 | +5 | XRP | DOWN | 0.59 | 0.65 | 0.27 |
| 12-13 10:35 | +10 stop | BNB | DOWN | 0.31 | 0.66 | 3.19 |
| 12-13 10:35 | +20 | BNB | DOWN | 0.31 | 0.66 | 3.19 |
| 12-13 10:35 | +15 | BNB | DOWN | 0.31 | 0.66 | 3.19 |
| 12-13 10:35 | +10 | BNB | DOWN | 0.31 | 0.66 | 3.19 |
| 12-13 10:35 | +5 | BNB | DOWN | 0.31 | 0.66 | 3.19 |
| 12-13 10:34 | +10 stop | HYPE | DOWN | 0.68 | 0.50 | -2.14 |
| 12-13 10:33 | +10 stop | NEAR | DOWN | 0.56 | 0.71 | 1.17 |
| 12-13 10:33 | +10 | NEAR | DOWN | 0.56 | 0.71 | 1.17 |
| 12-13 10:33 | +5 | NEAR | DOWN | 0.56 | 0.71 | 1.17 |
| 12-13 10:32 | +10 stop | XRP | DOWN | 0.61 | 0.75 | 1.09 |
| 12-13 10:32 | +10 stop | BTC | DOWN | 0.59 | 0.77 | 1.50 |
| 12-13 10:32 | +5 | XRP | DOWN | 0.62 | 0.75 | 0.99 |
| 12-13 10:31 | +10 stop | BNB | DOWN | 0.66 | 0.84 | 1.50 |
| 12-13 10:31 | +20 | BNB | DOWN | 0.66 | 0.88 | 1.98 |
| 12-13 10:31 | +15 | BNB | DOWN | 0.66 | 0.84 | 1.56 |
| 12-13 10:31 | +10 | BNB | DOWN | 0.65 | 0.84 | 1.64 |
| 12-13 10:31 | +5 | BNB | DOWN | 0.65 | 0.84 | 1.64 |
| 12-13 10:31 | +10 stop | HYPE | UP | 0.67 | 0.47 | -2.34 |
| 12-13 10:31 | +20 | HYPE | UP | 0.67 | open |  |
| 12-13 10:31 | +15 | HYPE | UP | 0.67 | open |  |
| 12-13 10:31 | +10 | HYPE | UP | 0.67 | open |  |

# Range-Scalp Bot

*Updated Thu Dec 31 05:54 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 107868 | 94111 | 13757 (283) | 8 | $-28947.96 | -4.3% |
| **+10¢** | 79744 | 63615 | 16129 (352) | 8 | $-27615.93 | -5.5% |
| **+15¢** | 66687 | 49350 | 17337 (443) | 8 | $-24753.26 | -5.9% |
| **+20¢** | 59342 | 41107 | 18235 (545) | 8 | $-22272.31 | -6.0% |
| **+10¢ (15¢ stop)** | 129693 | 129305 | 388 (233) | 0 | $-45811.83 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-31 05:53 | +10 stop | ZEC | UP | 0.70 | 0.54 | -1.93 |
| 12-31 05:53 | +10 | ZEC | UP | 0.70 | open |  |
| 12-31 05:53 | +5 | ZEC | UP | 0.69 | open |  |
| 12-31 05:52 | +10 stop | NEAR | UP | 0.49 | 0.67 | 1.46 |
| 12-31 05:52 | +10 stop | SOL | UP | 0.71 | 0.85 | 1.16 |
| 12-31 05:51 | +10 stop | NEAR | DOWN | 0.48 | 0.58 | 0.64 |
| 12-31 05:51 | +5 | ETH | DOWN | 0.62 | open |  |
| 12-31 05:51 | +10 stop | SOL | UP | 0.70 | 0.51 | -2.23 |
| 12-31 05:51 | +5 | BNB | DOWN | 0.58 | open |  |
| 12-31 05:51 | +10 stop | XRP | DOWN | 0.51 | 0.33 | -2.14 |
| 12-31 05:50 | +10 stop | DOGE | UP | 0.60 | 0.70 | 0.68 |
| 12-31 05:50 | +10 stop | ETH | DOWN | 0.66 | 0.48 | -2.14 |
| 12-31 05:50 | +10 | ETH | DOWN | 0.65 | open |  |
| 12-31 05:50 | +5 | ETH | DOWN | 0.66 | 0.73 | 0.40 |
| 12-31 05:50 | +10 stop | NEAR | DOWN | 0.70 | 0.55 | -1.83 |
| 12-31 05:50 | +10 | NEAR | DOWN | 0.70 | open |  |
| 12-31 05:50 | +5 | NEAR | DOWN | 0.70 | open |  |
| 12-31 05:50 | +10 stop | BTC | DOWN | 0.65 | 0.49 | -1.94 |
| 12-31 05:50 | +10 | BTC | DOWN | 0.64 | open |  |
| 12-31 05:50 | +5 | BTC | DOWN | 0.66 | open |  |
| 12-31 05:49 | +10 stop | BNB | DOWN | 0.55 | 0.29 | -2.93 |
| 12-31 05:49 | +15 | BNB | DOWN | 0.55 | open |  |
| 12-31 05:49 | +10 | BNB | DOWN | 0.55 | open |  |
| 12-31 05:49 | +5 | BNB | DOWN | 0.55 | 0.62 | 0.35 |
| 12-31 05:49 | +10 stop | SOL | UP | 0.57 | 0.67 | 0.66 |
| 12-31 05:49 | +10 stop | XRP | DOWN | 0.68 | 0.52 | -1.94 |
| 12-31 05:49 | +20 | XRP | DOWN | 0.68 | open |  |
| 12-31 05:49 | +15 | XRP | DOWN | 0.68 | open |  |
| 12-31 05:49 | +10 | XRP | DOWN | 0.68 | open |  |
| 12-31 05:49 | +5 | XRP | DOWN | 0.68 | open |  |
| 12-31 05:49 | +5 | DOGE | DOWN | 0.60 | open |  |
| 12-31 05:48 | +10 stop | ZEC | DOWN | 0.66 | 0.76 | 0.71 |
| 12-31 05:48 | +20 | ZEC | DOWN | 0.65 | open |  |
| 12-31 05:48 | +15 | ZEC | DOWN | 0.65 | open |  |
| 12-31 05:48 | +10 | ZEC | DOWN | 0.65 | 0.75 | 0.70 |
| 12-31 05:48 | +5 | ZEC | DOWN | 0.65 | 0.70 | 0.19 |
| 12-31 05:47 | +10 stop | HYPE | DOWN | 0.69 | 0.81 | 0.95 |
| 12-31 05:47 | +10 | HYPE | DOWN | 0.69 | 0.81 | 0.95 |
| 12-31 05:47 | +5 | BNB | DOWN | 0.67 | 0.74 | 0.41 |
| 12-31 05:47 | +5 | HYPE | DOWN | 0.66 | 0.74 | 0.50 |

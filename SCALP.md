# Range-Scalp Bot

*Updated Thu Dec 31 03:31 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 107696 | 93955 | 13741 (283) | 6 | $-28935.85 | -4.3% |
| **+10¢** | 79619 | 63514 | 16105 (352) | 6 | $-27564.75 | -5.5% |
| **+15¢** | 66596 | 49283 | 17313 (443) | 6 | $-24703.71 | -5.9% |
| **+20¢** | 59262 | 41051 | 18211 (545) | 6 | $-22235.80 | -6.0% |
| **+10¢ (15¢ stop)** | 129502 | 129114 | 388 (233) | 6 | $-45778.81 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-31 03:31 | +10 stop | NEAR | DOWN | 0.53 | open |  |
| 12-31 03:31 | +20 | NEAR | DOWN | 0.52 | open |  |
| 12-31 03:31 | +15 | NEAR | DOWN | 0.52 | open |  |
| 12-31 03:31 | +10 | NEAR | DOWN | 0.52 | open |  |
| 12-31 03:31 | +5 | NEAR | DOWN | 0.52 | open |  |
| 12-31 03:31 | +10 stop | XRP | UP | 0.58 | open |  |
| 12-31 03:31 | +20 | XRP | UP | 0.57 | open |  |
| 12-31 03:31 | +15 | XRP | UP | 0.57 | open |  |
| 12-31 03:31 | +10 | XRP | UP | 0.57 | open |  |
| 12-31 03:31 | +5 | XRP | UP | 0.57 | open |  |
| 12-31 03:30 | +10 stop | BNB | UP | 0.53 | open |  |
| 12-31 03:30 | +20 | BNB | UP | 0.53 | open |  |
| 12-31 03:30 | +15 | BNB | UP | 0.53 | open |  |
| 12-31 03:30 | +10 | BNB | UP | 0.53 | open |  |
| 12-31 03:30 | +5 | BNB | UP | 0.53 | open |  |
| 12-31 03:30 | +10 stop | BTC | DOWN | 0.56 | open |  |
| 12-31 03:30 | +20 | BTC | DOWN | 0.56 | open |  |
| 12-31 03:30 | +15 | BTC | DOWN | 0.56 | open |  |
| 12-31 03:30 | +10 | BTC | DOWN | 0.57 | open |  |
| 12-31 03:30 | +5 | BTC | DOWN | 0.57 | open |  |
| 12-31 03:30 | +10 stop | ETH | DOWN | 0.60 | open |  |
| 12-31 03:30 | +20 | ETH | DOWN | 0.60 | open |  |
| 12-31 03:30 | +15 | ETH | DOWN | 0.60 | open |  |
| 12-31 03:30 | +10 | ETH | DOWN | 0.62 | open |  |
| 12-31 03:30 | +5 | ETH | DOWN | 0.62 | open |  |
| 12-31 03:30 | +10 stop | ZEC | DOWN | 0.68 | open |  |
| 12-31 03:30 | +20 | ZEC | DOWN | 0.68 | open |  |
| 12-31 03:30 | +15 | ZEC | DOWN | 0.68 | open |  |
| 12-31 03:30 | +10 | ZEC | DOWN | 0.68 | open |  |
| 12-31 03:30 | +5 | ZEC | DOWN | 0.68 | open |  |
| 12-31 03:29 | +10 stop | ETH | DOWN | 0.45 | 0.66 | 1.80 |
| 12-31 03:27 | +10 stop | ETH | UP | 0.22 | 0.61 | 3.60 |
| 12-31 03:25 | +10 stop | ZEC | DOWN | 0.47 | 0.26 | -2.42 |
| 12-31 03:24 | +10 stop | NEAR | DOWN | 0.55 | 0.68 | 0.96 |
| 12-31 03:24 | +10 stop | SOL | UP | 0.66 | 0.80 | 1.14 |
| 12-31 03:24 | +15 | SOL | UP | 0.66 | 0.88 | 1.98 |
| 12-31 03:24 | +10 | SOL | UP | 0.66 | 0.80 | 1.14 |
| 12-31 03:24 | +5 | SOL | UP | 0.66 | 0.73 | 0.42 |
| 12-31 03:23 | +10 stop | ETH | UP | 0.50 | 0.61 | 0.75 |
| 12-31 03:23 | +10 stop | NEAR | UP | 0.55 | 0.34 | -2.46 |

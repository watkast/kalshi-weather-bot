# Range-Scalp Bot

*Updated Sun Dec 27 05:08 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 102631 | 89566 | 13065 (269) | 4 | $-27343.61 | -4.2% |
| **+10¢** | 75875 | 60557 | 15318 (328) | 6 | $-26127.50 | -5.5% |
| **+15¢** | 63461 | 47004 | 16457 (411) | 8 | $-23343.40 | -5.9% |
| **+20¢** | 56457 | 39134 | 17323 (510) | 9 | $-21056.37 | -6.0% |
| **+10¢ (15¢ stop)** | 123517 | 123151 | 366 (219) | 4 | $-43925.48 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-27 05:08 | +10 stop | HYPE | DOWN | 0.58 | open |  |
| 12-27 05:08 | +10 stop | ZEC | UP | 0.57 | open |  |
| 12-27 05:08 | +10 | ZEC | UP | 0.57 | open |  |
| 12-27 05:08 | +5 | ZEC | UP | 0.57 | 0.62 | 0.15 |
| 12-27 05:07 | +10 stop | BTC | UP | 0.62 | open |  |
| 12-27 05:07 | +5 | BTC | UP | 0.62 | open |  |
| 12-27 05:07 | +10 stop | DOGE | DOWN | 0.61 | 0.73 | 0.89 |
| 12-27 05:06 | +10 stop | XRP | UP | 0.64 | 0.47 | -2.05 |
| 12-27 05:05 | +5 | BTC | UP | 0.66 | 0.74 | 0.50 |
| 12-27 05:05 | +10 stop | BNB | UP | 0.57 | 0.67 | 0.66 |
| 12-27 05:05 | +20 | BNB | UP | 0.57 | open |  |
| 12-27 05:05 | +15 | BNB | UP | 0.57 | 0.74 | 1.38 |
| 12-27 05:05 | +10 | BNB | UP | 0.57 | 0.67 | 0.66 |
| 12-27 05:05 | +5 | BNB | UP | 0.57 | 0.67 | 0.66 |
| 12-27 05:05 | +10 stop | NEAR | UP | 0.67 | open |  |
| 12-27 05:05 | +10 | NEAR | UP | 0.67 | open |  |
| 12-27 05:05 | +5 | NEAR | UP | 0.67 | open |  |
| 12-27 05:04 | +10 stop | SOL | DOWN | 0.56 | 0.71 | 1.17 |
| 12-27 05:04 | +10 stop | ETH | UP | 0.64 | 0.74 | 0.69 |
| 12-27 05:04 | +20 | ETH | UP | 0.64 | open |  |
| 12-27 05:04 | +15 | ETH | UP | 0.64 | open |  |
| 12-27 05:04 | +10 | ETH | UP | 0.64 | 0.74 | 0.69 |
| 12-27 05:04 | +5 | ETH | UP | 0.64 | 0.69 | 0.18 |
| 12-27 05:04 | +10 stop | BTC | UP | 0.57 | 0.69 | 0.87 |
| 12-27 05:04 | +10 stop | DOGE | DOWN | 0.70 | 0.53 | -2.03 |
| 12-27 05:04 | +10 stop | XRP | DOWN | 0.60 | 0.39 | -2.44 |
| 12-27 05:04 | +10 | XRP | DOWN | 0.57 | 0.71 | 1.02 |
| 12-27 05:04 | +5 | XRP | DOWN | 0.57 | 0.71 | 1.02 |
| 12-27 05:04 | +5 | BTC | UP | 0.56 | 0.61 | 0.15 |
| 12-27 05:03 | +10 stop | XRP | UP | 0.53 | 0.65 | 0.86 |
| 12-27 05:03 | +20 | XRP | UP | 0.53 | open |  |
| 12-27 05:03 | +15 | XRP | UP | 0.53 | open |  |
| 12-27 05:03 | +10 | XRP | UP | 0.53 | 0.65 | 0.86 |
| 12-27 05:03 | +5 | XRP | UP | 0.53 | 0.65 | 0.86 |
| 12-27 05:03 | +5 | DOGE | UP | 0.65 | open |  |
| 12-27 05:02 | +10 stop | BTC | UP | 0.71 | 0.54 | -2.03 |
| 12-27 05:02 | +20 | BTC | UP | 0.71 | open |  |
| 12-27 05:02 | +15 | BTC | UP | 0.71 | open |  |
| 12-27 05:02 | +10 | BTC | UP | 0.71 | open |  |
| 12-27 05:02 | +5 | BTC | UP | 0.71 | 0.76 | 0.22 |

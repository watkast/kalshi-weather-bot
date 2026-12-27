# Range-Scalp Bot

*Updated Sun Dec 27 03:17 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 102490 | 89439 | 13051 (268) | 7 | $-27343.62 | -4.2% |
| **+10¢** | 75769 | 60469 | 15300 (327) | 7 | $-26122.61 | -5.5% |
| **+15¢** | 63373 | 46935 | 16438 (410) | 7 | $-23353.42 | -5.9% |
| **+20¢** | 56380 | 39075 | 17305 (509) | 7 | $-21080.30 | -6.0% |
| **+10¢ (15¢ stop)** | 123371 | 123005 | 366 (219) | 7 | $-43925.84 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-27 03:16 | +10 stop | BNB | UP | 0.56 | open |  |
| 12-27 03:16 | +20 | BNB | UP | 0.56 | open |  |
| 12-27 03:16 | +15 | BNB | UP | 0.56 | open |  |
| 12-27 03:16 | +10 | BNB | UP | 0.56 | open |  |
| 12-27 03:16 | +5 | BNB | UP | 0.56 | open |  |
| 12-27 03:16 | +5 | NEAR | DOWN | 0.61 | open |  |
| 12-27 03:16 | +5 | ZEC | DOWN | 0.59 | open |  |
| 12-27 03:16 | +10 stop | XRP | DOWN | 0.54 | open |  |
| 12-27 03:16 | +20 | XRP | DOWN | 0.54 | open |  |
| 12-27 03:16 | +15 | XRP | DOWN | 0.54 | open |  |
| 12-27 03:16 | +10 | XRP | DOWN | 0.54 | open |  |
| 12-27 03:16 | +5 | XRP | DOWN | 0.54 | open |  |
| 12-27 03:15 | +10 stop | ETH | UP | 0.56 | open |  |
| 12-27 03:15 | +20 | ETH | UP | 0.56 | open |  |
| 12-27 03:15 | +15 | ETH | UP | 0.56 | open |  |
| 12-27 03:15 | +10 | ETH | UP | 0.58 | open |  |
| 12-27 03:15 | +5 | ETH | UP | 0.59 | open |  |
| 12-27 03:15 | +10 stop | HYPE | UP | 0.66 | open |  |
| 12-27 03:15 | +20 | HYPE | UP | 0.66 | open |  |
| 12-27 03:15 | +15 | HYPE | UP | 0.66 | open |  |
| 12-27 03:15 | +10 | HYPE | UP | 0.66 | open |  |
| 12-27 03:15 | +5 | HYPE | UP | 0.66 | open |  |
| 12-27 03:15 | +10 stop | NEAR | DOWN | 0.63 | open |  |
| 12-27 03:15 | +20 | NEAR | DOWN | 0.63 | open |  |
| 12-27 03:15 | +15 | NEAR | DOWN | 0.63 | open |  |
| 12-27 03:15 | +10 | NEAR | DOWN | 0.63 | open |  |
| 12-27 03:15 | +5 | NEAR | DOWN | 0.63 | 0.69 | 0.28 |
| 12-27 03:15 | +10 stop | SOL | UP | 0.57 | open |  |
| 12-27 03:15 | +20 | SOL | UP | 0.57 | open |  |
| 12-27 03:15 | +15 | SOL | UP | 0.57 | open |  |
| 12-27 03:15 | +10 | SOL | UP | 0.57 | open |  |
| 12-27 03:15 | +5 | SOL | UP | 0.57 | open |  |
| 12-27 03:15 | +10 stop | ZEC | DOWN | 0.54 | open |  |
| 12-27 03:15 | +20 | ZEC | DOWN | 0.54 | open |  |
| 12-27 03:15 | +15 | ZEC | DOWN | 0.54 | open |  |
| 12-27 03:15 | +10 | ZEC | DOWN | 0.54 | open |  |
| 12-27 03:15 | +5 | ZEC | DOWN | 0.54 | 0.59 | 0.15 |
| 12-27 03:06 | +10 stop | ETH | UP | 0.66 | 0.83 | 1.44 |
| 12-27 03:05 | +10 stop | BNB | UP | 0.69 | 0.79 | 0.73 |
| 12-27 03:05 | +10 stop | DOGE | UP | 0.62 | 0.73 | 0.79 |

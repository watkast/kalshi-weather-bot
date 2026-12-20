# Range-Scalp Bot

*Updated Sun Dec 20 15:10 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 93313 | 81379 | 11934 (246) | 4 | $-25146.04 | -4.3% |
| **+10¢** | 69170 | 55208 | 13962 (303) | 5 | $-23783.95 | -5.5% |
| **+15¢** | 57891 | 42866 | 15025 (385) | 6 | $-21386.84 | -5.9% |
| **+20¢** | 51498 | 35704 | 15794 (470) | 7 | $-19264.82 | -6.0% |
| **+10¢ (15¢ stop)** | 112799 | 112472 | 327 (197) | 3 | $-40829.93 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-20 15:09 | +10 stop | SOL | DOWN | 0.63 | open |  |
| 12-20 15:09 | +10 stop | XRP | UP | 0.59 | open |  |
| 12-20 15:09 | +5 | BNB | UP | 0.63 | open |  |
| 12-20 15:08 | +10 stop | NEAR | UP | 0.65 | 0.48 | -2.04 |
| 12-20 15:08 | +10 | NEAR | UP | 0.65 | open |  |
| 12-20 15:08 | +5 | NEAR | UP | 0.65 | open |  |
| 12-20 15:08 | +10 stop | XRP | UP | 0.56 | 0.66 | 0.66 |
| 12-20 15:07 | +10 stop | SOL | DOWN | 0.71 | 0.50 | -2.43 |
| 12-20 15:07 | +10 stop | ETH | UP | 0.66 | 0.78 | 0.91 |
| 12-20 15:07 | +10 | ETH | UP | 0.66 | 0.78 | 0.91 |
| 12-20 15:07 | +5 | ETH | UP | 0.66 | 0.71 | 0.19 |
| 12-20 15:07 | +5 | NEAR | UP | 0.59 | 0.65 | 0.27 |
| 12-20 15:06 | +10 stop | ZEC | UP | 0.60 | 0.71 | 0.78 |
| 12-20 15:06 | +5 | ZEC | UP | 0.60 | 0.67 | 0.37 |
| 12-20 15:06 | +10 stop | BNB | UP | 0.63 | open |  |
| 12-20 15:06 | +5 | BNB | UP | 0.63 | 0.71 | 0.48 |
| 12-20 15:06 | +10 stop | BTC | UP | 0.65 | 0.78 | 1.01 |
| 12-20 15:06 | +5 | BTC | UP | 0.64 | 0.70 | 0.28 |
| 12-20 15:06 | +5 | NEAR | DOWN | 0.46 | 0.56 | 0.64 |
| 12-20 15:06 | +10 | ZEC | DOWN | 0.53 | open |  |
| 12-20 15:06 | +5 | ZEC | DOWN | 0.53 | 0.62 | 0.55 |
| 12-20 15:05 | +10 stop | SOL | DOWN | 0.70 | 0.52 | -2.13 |
| 12-20 15:05 | +5 | BNB | UP | 0.51 | 0.56 | 0.14 |
| 12-20 15:05 | +5 | BTC | UP | 0.48 | 0.55 | 0.34 |
| 12-20 15:05 | +10 stop | ETH | UP | 0.61 | 0.72 | 0.78 |
| 12-20 15:05 | +10 | ETH | UP | 0.61 | 0.72 | 0.78 |
| 12-20 15:05 | +5 | ETH | UP | 0.61 | 0.68 | 0.37 |
| 12-20 15:05 | +10 stop | NEAR | UP | 0.54 | 0.65 | 0.76 |
| 12-20 15:05 | +20 | NEAR | UP | 0.54 | open |  |
| 12-20 15:05 | +15 | NEAR | UP | 0.54 | open |  |
| 12-20 15:05 | +10 | NEAR | UP | 0.54 | 0.65 | 0.76 |
| 12-20 15:05 | +5 | NEAR | UP | 0.54 | 0.62 | 0.45 |
| 12-20 15:04 | +10 stop | XRP | UP | 0.63 | 0.46 | -2.05 |
| 12-20 15:04 | +5 | ZEC | DOWN | 0.56 | 0.65 | 0.56 |
| 12-20 15:04 | +10 stop | BTC | UP | 0.64 | 0.45 | -2.25 |
| 12-20 15:04 | +10 | BTC | UP | 0.64 | 0.78 | 1.10 |
| 12-20 15:04 | +5 | BTC | UP | 0.64 | 0.72 | 0.48 |
| 12-20 15:04 | +10 stop | ZEC | DOWN | 0.60 | 0.42 | -2.15 |
| 12-20 15:04 | +10 stop | ETH | UP | 0.65 | 0.75 | 0.70 |
| 12-20 15:04 | +20 | ETH | UP | 0.65 | open |  |

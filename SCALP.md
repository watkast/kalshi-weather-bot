# Range-Scalp Bot

*Updated Wed Dec 23 03:49 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 96870 | 84505 | 12365 (251) | 1 | $-26049.47 | -4.3% |
| **+10¢** | 71715 | 57250 | 14465 (307) | 3 | $-24642.26 | -5.5% |
| **+15¢** | 60033 | 44469 | 15564 (391) | 4 | $-22108.09 | -5.9% |
| **+20¢** | 53377 | 37006 | 16371 (481) | 7 | $-19963.24 | -6.0% |
| **+10¢ (15¢ stop)** | 116883 | 116541 | 342 (203) | 2 | $-42122.52 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-23 03:49 | +5 | BTC | UP | 0.62 | 0.72 | 0.68 |
| 12-23 03:47 | +10 stop | HYPE | UP | 0.69 | 0.82 | 0.99 |
| 12-23 03:47 | +20 | HYPE | UP | 0.69 | open |  |
| 12-23 03:47 | +15 | HYPE | UP | 0.70 | open |  |
| 12-23 03:47 | +10 | HYPE | UP | 0.70 | 0.82 | 0.94 |
| 12-23 03:47 | +5 | HYPE | UP | 0.70 | 0.78 | 0.52 |
| 12-23 03:47 | +10 stop | BTC | UP | 0.70 | open |  |
| 12-23 03:47 | +20 | BTC | UP | 0.70 | open |  |
| 12-23 03:47 | +15 | BTC | UP | 0.70 | open |  |
| 12-23 03:47 | +10 | BTC | UP | 0.70 | open |  |
| 12-23 03:47 | +5 | BTC | UP | 0.70 | 0.76 | 0.32 |
| 12-23 03:46 | +10 stop | ZEC | UP | 0.70 | open |  |
| 12-23 03:46 | +20 | ZEC | UP | 0.70 | open |  |
| 12-23 03:46 | +15 | ZEC | UP | 0.70 | open |  |
| 12-23 03:46 | +10 | ZEC | UP | 0.70 | open |  |
| 12-23 03:46 | +5 | ZEC | UP | 0.70 | 0.76 | 0.32 |
| 12-23 03:46 | +10 stop | NEAR | UP | 0.66 | 0.77 | 0.81 |
| 12-23 03:46 | +20 | NEAR | UP | 0.66 | 0.86 | 1.75 |
| 12-23 03:46 | +15 | NEAR | UP | 0.66 | 0.84 | 1.54 |
| 12-23 03:46 | +10 | NEAR | UP | 0.66 | 0.77 | 0.81 |
| 12-23 03:46 | +5 | NEAR | UP | 0.66 | 0.71 | 0.19 |
| 12-23 03:46 | +10 stop | BNB | UP | 0.69 | 0.84 | 1.25 |
| 12-23 03:46 | +20 | BNB | UP | 0.69 | open |  |
| 12-23 03:46 | +15 | BNB | UP | 0.69 | 0.84 | 1.25 |
| 12-23 03:46 | +10 | BNB | UP | 0.69 | 0.84 | 1.25 |
| 12-23 03:46 | +5 | BNB | UP | 0.69 | 0.74 | 0.21 |
| 12-23 03:46 | +10 stop | DOGE | UP | 0.69 | 0.79 | 0.73 |
| 12-23 03:46 | +20 | DOGE | UP | 0.69 | open |  |
| 12-23 03:46 | +15 | DOGE | UP | 0.69 | 0.84 | 1.25 |
| 12-23 03:46 | +10 | DOGE | UP | 0.69 | 0.79 | 0.73 |
| 12-23 03:46 | +5 | DOGE | UP | 0.69 | 0.77 | 0.52 |
| 12-23 03:46 | +10 stop | XRP | DOWN | 0.40 | 0.55 | 1.15 |
| 12-23 03:46 | +20 | XRP | DOWN | 0.40 | open |  |
| 12-23 03:46 | +15 | XRP | DOWN | 0.40 | 0.55 | 1.15 |
| 12-23 03:46 | +10 | XRP | DOWN | 0.40 | 0.55 | 1.15 |
| 12-23 03:46 | +5 | XRP | DOWN | 0.40 | 0.55 | 1.15 |
| 12-23 03:45 | +10 stop | ETH | DOWN | 0.55 | 0.31 | -2.73 |
| 12-23 03:45 | +20 | ETH | DOWN | 0.55 | open |  |
| 12-23 03:45 | +15 | ETH | DOWN | 0.55 | open |  |
| 12-23 03:45 | +10 | ETH | DOWN | 0.55 | open |  |

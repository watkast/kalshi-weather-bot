# Range-Scalp Bot

*Updated Sun Dec 27 05:29 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 102664 | 89597 | 13067 (269) | 3 | $-27338.52 | -4.2% |
| **+10¢** | 75898 | 60577 | 15321 (328) | 3 | $-26123.23 | -5.5% |
| **+15¢** | 63482 | 47021 | 16461 (411) | 3 | $-23341.25 | -5.9% |
| **+20¢** | 56476 | 39149 | 17327 (510) | 3 | $-21049.38 | -5.9% |
| **+10¢ (15¢ stop)** | 123563 | 123197 | 366 (219) | 0 | $-43957.83 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-27 05:26 | +10 stop | NEAR | DOWN | 0.69 | 0.81 | 0.94 |
| 12-27 05:26 | +5 | NEAR | DOWN | 0.70 | 0.77 | 0.42 |
| 12-27 05:25 | +10 stop | DOGE | DOWN | 0.56 | 0.25 | -3.42 |
| 12-27 05:25 | +10 stop | BNB | UP | 0.43 | 0.59 | 1.25 |
| 12-27 05:24 | +10 stop | HYPE | UP | 0.70 | 0.80 | 0.73 |
| 12-27 05:24 | +20 | HYPE | UP | 0.70 | 0.95 | 2.32 |
| 12-27 05:24 | +15 | HYPE | UP | 0.70 | 0.87 | 1.47 |
| 12-27 05:24 | +10 | HYPE | UP | 0.71 | 0.81 | 0.74 |
| 12-27 05:24 | +10 stop | BTC | UP | 0.65 | 0.75 | 0.70 |
| 12-27 05:24 | +5 | BTC | UP | 0.65 | 0.70 | 0.19 |
| 12-27 05:24 | +10 stop | NEAR | DOWN | 0.57 | 0.74 | 1.38 |
| 12-27 05:24 | +5 | BNB | UP | 0.67 | 0.73 | 0.30 |
| 12-27 05:23 | +20 | DOGE | UP | 0.68 | open |  |
| 12-27 05:23 | +15 | DOGE | UP | 0.68 | open |  |
| 12-27 05:23 | +10 stop | ETH | UP | 0.69 | 0.79 | 0.73 |
| 12-27 05:23 | +15 | ETH | UP | 0.69 | 0.92 | 2.07 |
| 12-27 05:23 | +10 | ETH | UP | 0.69 | 0.79 | 0.73 |
| 12-27 05:23 | +5 | ETH | UP | 0.69 | 0.75 | 0.31 |
| 12-27 05:23 | +10 stop | BNB | UP | 0.60 | 0.43 | -2.05 |
| 12-27 05:23 | +5 | BNB | UP | 0.60 | 0.69 | 0.58 |
| 12-27 05:23 | +10 stop | SOL | UP | 0.64 | 0.74 | 0.69 |
| 12-27 05:23 | +10 stop | ZEC | DOWN | 0.70 | 0.86 | 1.36 |
| 12-27 05:22 | +10 stop | NEAR | UP | 0.65 | 0.44 | -2.44 |
| 12-27 05:22 | +10 stop | BTC | UP | 0.57 | 0.67 | 0.66 |
| 12-27 05:22 | +10 stop | DOGE | UP | 0.68 | 0.52 | -1.94 |
| 12-27 05:21 | +10 stop | HYPE | UP | 0.58 | 0.78 | 1.69 |
| 12-27 05:21 | +10 stop | XRP | UP | 0.70 | 0.80 | 0.73 |
| 12-27 05:21 | +10 | XRP | UP | 0.70 | 0.80 | 0.73 |
| 12-27 05:21 | +5 | XRP | UP | 0.70 | 0.79 | 0.63 |
| 12-27 05:20 | +5 | DOGE | DOWN | 0.61 | open |  |
| 12-27 05:20 | +5 | HYPE | DOWN | 0.69 | open |  |
| 12-27 05:19 | +5 | XRP | UP | 0.61 | 0.67 | 0.27 |
| 12-27 05:19 | +10 stop | NEAR | DOWN | 0.65 | 0.47 | -2.14 |
| 12-27 05:19 | +10 stop | ZEC | DOWN | 0.65 | 0.49 | -1.94 |
| 12-27 05:19 | +10 stop | DOGE | DOWN | 0.60 | 0.43 | -2.05 |
| 12-27 05:19 | +10 | DOGE | DOWN | 0.60 | open |  |
| 12-27 05:19 | +5 | NEAR | DOWN | 0.65 | 0.74 | 0.60 |
| 12-27 05:19 | +10 stop | BNB | DOWN | 0.61 | 0.40 | -2.44 |
| 12-27 05:19 | +10 stop | XRP | UP | 0.57 | 0.67 | 0.66 |
| 12-27 05:19 | +15 | XRP | UP | 0.57 | 0.74 | 1.38 |

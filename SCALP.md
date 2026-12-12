# Range-Scalp Bot

*Updated Sat Dec 12 19:56 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 85362 | 74447 | 10915 (213) | 4 | $-23119.33 | -4.3% |
| **+10¢** | 63379 | 50608 | 12771 (266) | 6 | $-21819.90 | -5.5% |
| **+15¢** | 53041 | 39294 | 13747 (332) | 6 | $-19738.44 | -5.9% |
| **+20¢** | 47197 | 32737 | 14460 (408) | 6 | $-17868.17 | -6.0% |
| **+10¢ (15¢ stop)** | 103504 | 103221 | 283 (172) | 1 | $-38013.78 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-12 19:55 | +5 | HYPE | UP | 0.69 | 0.75 | 0.31 |
| 12-12 19:55 | +10 stop | HYPE | UP | 0.70 | open |  |
| 12-12 19:54 | +10 stop | BTC | UP | 0.66 | 0.49 | -2.04 |
| 12-12 19:53 | +10 stop | DOGE | UP | 0.70 | 0.80 | 0.73 |
| 12-12 19:53 | +20 | DOGE | UP | 0.70 | 0.94 | 2.15 |
| 12-12 19:53 | +15 | DOGE | UP | 0.70 | 0.94 | 2.15 |
| 12-12 19:53 | +10 | DOGE | UP | 0.70 | 0.80 | 0.73 |
| 12-12 19:53 | +5 | DOGE | UP | 0.70 | 0.75 | 0.21 |
| 12-12 19:53 | +10 stop | XRP | UP | 0.59 | 0.78 | 1.60 |
| 12-12 19:52 | +5 | ETH | UP | 0.69 | 0.76 | 0.42 |
| 12-12 19:51 | +10 stop | BNB | UP | 0.67 | 0.87 | 1.76 |
| 12-12 19:51 | +5 | ETH | UP | 0.56 | 0.61 | 0.15 |
| 12-12 19:51 | +10 stop | ZEC | UP | 0.64 | 0.80 | 1.31 |
| 12-12 19:51 | +10 | ZEC | UP | 0.64 | 0.80 | 1.31 |
| 12-12 19:50 | +5 | DOGE | UP | 0.71 | 0.76 | 0.22 |
| 12-12 19:50 | +5 | HYPE | UP | 0.66 | 0.78 | 0.91 |
| 12-12 19:50 | +5 | BTC | DOWN | 0.63 | open |  |
| 12-12 19:50 | +10 stop | BTC | DOWN | 0.61 | 0.46 | -1.85 |
| 12-12 19:50 | +10 | BTC | DOWN | 0.61 | open |  |
| 12-12 19:50 | +10 stop | XRP | DOWN | 0.63 | 0.44 | -2.25 |
| 12-12 19:50 | +5 | BTC | DOWN | 0.55 | 0.61 | 0.25 |
| 12-12 19:49 | +15 | DOGE | UP | 0.63 | 0.78 | 1.20 |
| 12-12 19:49 | +5 | DOGE | UP | 0.63 | 0.68 | 0.17 |
| 12-12 19:49 | +10 stop | ZEC | UP | 0.45 | 0.56 | 0.74 |
| 12-12 19:49 | +10 | ZEC | UP | 0.45 | 0.56 | 0.74 |
| 12-12 19:49 | +10 stop | DOGE | UP | 0.63 | 0.76 | 1.00 |
| 12-12 19:49 | +10 | DOGE | UP | 0.63 | 0.76 | 1.00 |
| 12-12 19:49 | +10 stop | SOL | UP | 0.60 | 0.71 | 0.78 |
| 12-12 19:49 | +10 stop | HYPE | UP | 0.61 | 0.78 | 1.40 |
| 12-12 19:49 | +5 | DOGE | UP | 0.63 | 0.68 | 0.17 |
| 12-12 19:49 | +5 | ZEC | UP | 0.70 | 0.80 | 0.73 |
| 12-12 19:48 | +5 | HYPE | UP | 0.58 | 0.64 | 0.25 |
| 12-12 19:48 | +5 | NEAR | UP | 0.65 | 0.70 | 0.19 |
| 12-12 19:48 | +10 | XRP | DOWN | 0.65 | open |  |
| 12-12 19:48 | +5 | XRP | DOWN | 0.65 | open |  |
| 12-12 19:48 | +10 stop | ETH | DOWN | 0.48 | 0.23 | -2.81 |
| 12-12 19:48 | +20 | ETH | DOWN | 0.48 | open |  |
| 12-12 19:48 | +15 | ETH | DOWN | 0.48 | open |  |
| 12-12 19:48 | +10 | ETH | DOWN | 0.48 | open |  |
| 12-12 19:48 | +5 | ETH | DOWN | 0.48 | 0.54 | 0.24 |

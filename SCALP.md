# Range-Scalp Bot

*Updated Thu Dec 17 19:58 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 88792 | 77435 | 11357 (229) | 4 | $-23975.03 | -4.3% |
| **+10¢** | 65872 | 52596 | 13276 (285) | 5 | $-22534.14 | -5.4% |
| **+15¢** | 55141 | 40857 | 14284 (362) | 5 | $-20232.23 | -5.8% |
| **+20¢** | 49076 | 34055 | 15021 (443) | 5 | $-18213.72 | -5.9% |
| **+10¢ (15¢ stop)** | 107494 | 107190 | 304 (185) | 0 | $-39130.56 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-17 19:57 | +10 stop | XRP | DOWN | 0.67 | 0.80 | 1.02 |
| 12-17 19:56 | +10 stop | BNB | UP | 0.51 | 0.74 | 1.98 |
| 12-17 19:56 | +5 | BNB | UP | 0.51 | 0.58 | 0.34 |
| 12-17 19:56 | +15 | DOGE | DOWN | 0.63 | 0.80 | 1.41 |
| 12-17 19:56 | +5 | DOGE | DOWN | 0.63 | 0.70 | 0.38 |
| 12-17 19:55 | +10 stop | SOL | UP | 0.57 | 0.28 | -3.23 |
| 12-17 19:55 | +10 | SOL | UP | 0.58 | open |  |
| 12-17 19:55 | +5 | SOL | UP | 0.58 | open |  |
| 12-17 19:54 | +5 | SOL | UP | 0.67 | 0.72 | 0.19 |
| 12-17 19:54 | +10 stop | SOL | UP | 0.62 | 0.72 | 0.68 |
| 12-17 19:54 | +20 | SOL | UP | 0.62 | open |  |
| 12-17 19:54 | +15 | SOL | UP | 0.62 | open |  |
| 12-17 19:54 | +10 | SOL | UP | 0.62 | 0.72 | 0.68 |
| 12-17 19:54 | +5 | SOL | UP | 0.62 | 0.69 | 0.38 |
| 12-17 19:53 | +5 | BNB | UP | 0.55 | 0.61 | 0.27 |
| 12-17 19:53 | +5 | ETH | UP | 0.57 | open |  |
| 12-17 19:53 | +10 stop | ETH | UP | 0.55 | 0.40 | -1.85 |
| 12-17 19:53 | +10 stop | BNB | UP | 0.62 | 0.73 | 0.79 |
| 12-17 19:53 | +10 stop | ZEC | DOWN | 0.59 | 0.72 | 0.98 |
| 12-17 19:53 | +5 | ZEC | DOWN | 0.59 | 0.66 | 0.33 |
| 12-17 19:52 | +10 stop | BNB | DOWN | 0.58 | 0.38 | -2.35 |
| 12-17 19:52 | +15 | BNB | DOWN | 0.58 | open |  |
| 12-17 19:52 | +10 | BNB | DOWN | 0.58 | open |  |
| 12-17 19:52 | +10 stop | DOGE | DOWN | 0.63 | 0.80 | 1.37 |
| 12-17 19:52 | +10 | DOGE | DOWN | 0.63 | 0.80 | 1.41 |
| 12-17 19:52 | +5 | DOGE | DOWN | 0.63 | 0.68 | 0.17 |
| 12-17 19:52 | +10 stop | XRP | DOWN | 0.64 | 0.79 | 1.21 |
| 12-17 19:51 | +10 stop | ETH | DOWN | 0.69 | 0.53 | -1.93 |
| 12-17 19:51 | +10 stop | DOGE | DOWN | 0.52 | 0.62 | 0.68 |
| 12-17 19:51 | +20 | DOGE | DOWN | 0.52 | 0.80 | 2.53 |
| 12-17 19:51 | +15 | DOGE | DOWN | 0.52 | 0.68 | 1.29 |
| 12-17 19:51 | +10 | DOGE | DOWN | 0.52 | 0.62 | 0.68 |
| 12-17 19:51 | +5 | DOGE | DOWN | 0.52 | 0.62 | 0.68 |
| 12-17 19:50 | +5 | ETH | UP | 0.53 | 0.60 | 0.35 |
| 12-17 19:50 | +10 stop | SOL | UP | 0.59 | 0.74 | 1.19 |
| 12-17 19:50 | +10 stop | ZEC | DOWN | 0.62 | 0.76 | 1.10 |
| 12-17 19:49 | +5 | ETH | UP | 0.61 | 0.66 | 0.17 |
| 12-17 19:49 | +5 | XRP | UP | 0.67 | open |  |
| 12-17 19:49 | +10 stop | HYPE | UP | 0.62 | 0.46 | -1.95 |
| 12-17 19:48 | +10 stop | BTC | DOWN | 0.58 | 0.73 | 1.18 |

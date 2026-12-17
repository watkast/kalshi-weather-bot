# Range-Scalp Bot

*Updated Thu Dec 17 18:29 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 88697 | 77355 | 11342 (229) | 3 | $-23932.88 | -4.3% |
| **+10¢** | 65802 | 52543 | 13259 (285) | 4 | $-22494.12 | -5.4% |
| **+15¢** | 55083 | 40815 | 14268 (362) | 4 | $-20207.87 | -5.8% |
| **+20¢** | 49024 | 34019 | 15005 (443) | 4 | $-18196.59 | -5.9% |
| **+10¢ (15¢ stop)** | 107388 | 107084 | 304 (185) | 0 | $-39103.09 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-17 18:27 | +10 stop | ZEC | UP | 0.63 | 0.95 | 2.96 |
| 12-17 18:27 | +10 | ZEC | UP | 0.63 | 0.95 | 2.96 |
| 12-17 18:27 | +5 | ZEC | UP | 0.63 | 0.69 | 0.31 |
| 12-17 18:25 | +10 stop | ZEC | UP | 0.65 | 0.44 | -2.42 |
| 12-17 18:25 | +15 | ZEC | UP | 0.63 | 0.95 | 2.95 |
| 12-17 18:25 | +10 | ZEC | UP | 0.63 | 0.74 | 0.79 |
| 12-17 18:25 | +5 | ZEC | UP | 0.63 | 0.69 | 0.28 |
| 12-17 18:25 | +10 stop | NEAR | DOWN | 0.69 | 0.91 | 1.99 |
| 12-17 18:24 | +10 stop | DOGE | DOWN | 0.71 | 0.87 | 1.37 |
| 12-17 18:24 | +20 | DOGE | DOWN | 0.71 | 0.99 | 2.69 |
| 12-17 18:24 | +15 | DOGE | DOWN | 0.70 | 0.87 | 1.47 |
| 12-17 18:24 | +10 | DOGE | DOWN | 0.70 | 0.87 | 1.47 |
| 12-17 18:24 | +5 | DOGE | DOWN | 0.70 | 0.87 | 1.49 |
| 12-17 18:23 | +10 stop | NEAR | DOWN | 0.53 | 0.82 | 2.61 |
| 12-17 18:22 | +10 stop | BNB | DOWN | 0.60 | 0.82 | 1.92 |
| 12-17 18:21 | +10 | DOGE | UP | 0.61 | 0.71 | 0.68 |
| 12-17 18:21 | +10 stop | NEAR | DOWN | 0.69 | 0.52 | -2.03 |
| 12-17 18:21 | +10 stop | SOL | DOWN | 0.61 | 0.72 | 0.78 |
| 12-17 18:21 | +10 stop | HYPE | DOWN | 0.71 | 0.84 | 1.05 |
| 12-17 18:20 | +10 stop | BNB | DOWN | 0.65 | 0.50 | -1.84 |
| 12-17 18:20 | +10 stop | BNB | DOWN | 0.71 | 0.55 | -1.93 |
| 12-17 18:20 | +5 | BNB | DOWN | 0.71 | 0.82 | 0.84 |
| 12-17 18:19 | +10 stop | SOL | DOWN | 0.60 | 0.70 | 0.68 |
| 12-17 18:19 | +10 stop | HYPE | UP | 0.54 | 0.37 | -2.05 |
| 12-17 18:19 | +10 stop | DOGE | UP | 0.65 | 0.78 | 1.01 |
| 12-17 18:18 | +10 stop | XRP | UP | 0.51 | 0.66 | 1.16 |
| 12-17 18:18 | +10 stop | ZEC | UP | 0.61 | 0.75 | 1.09 |
| 12-17 18:18 | +10 stop | BTC | DOWN | 0.70 | 0.86 | 1.36 |
| 12-17 18:18 | +20 | BTC | DOWN | 0.70 | 0.92 | 1.94 |
| 12-17 18:18 | +15 | BTC | DOWN | 0.70 | 0.86 | 1.36 |
| 12-17 18:18 | +10 | BTC | DOWN | 0.70 | 0.86 | 1.36 |
| 12-17 18:18 | +5 | BTC | DOWN | 0.70 | 0.77 | 0.42 |
| 12-17 18:18 | +5 | DOGE | UP | 0.69 | 0.78 | 0.62 |
| 12-17 18:17 | +10 stop | ETH | UP | 0.51 | 0.23 | -3.11 |
| 12-17 18:17 | +20 | ETH | UP | 0.51 | open |  |
| 12-17 18:17 | +15 | ETH | UP | 0.51 | open |  |
| 12-17 18:17 | +10 | ETH | UP | 0.51 | open |  |
| 12-17 18:17 | +5 | ETH | UP | 0.51 | open |  |
| 12-17 18:17 | +5 | BNB | UP | 0.47 | 0.52 | 0.14 |
| 12-17 18:17 | +5 | DOGE | UP | 0.54 | 0.59 | 0.15 |

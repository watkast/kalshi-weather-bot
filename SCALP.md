# Range-Scalp Bot

*Updated Thu Dec 17 16:16 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 88520 | 77194 | 11326 (229) | 0 | $-23925.55 | -4.3% |
| **+10¢** | 65683 | 52449 | 13234 (284) | 0 | $-22454.20 | -5.4% |
| **+15¢** | 54981 | 40735 | 14246 (361) | 0 | $-20213.17 | -5.9% |
| **+20¢** | 48934 | 33953 | 14981 (442) | 0 | $-18198.91 | -5.9% |
| **+10¢ (15¢ stop)** | 107163 | 106859 | 304 (185) | 0 | $-38988.13 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-17 16:12 | +10 stop | BTC | UP | 0.41 | 0.58 | 1.35 |
| 12-17 16:12 | +10 stop | DOGE | UP | 0.56 | 0.68 | 0.86 |
| 12-17 16:12 | +20 | DOGE | UP | 0.56 | 0.90 | 3.17 |
| 12-17 16:12 | +15 | DOGE | UP | 0.56 | 0.90 | 3.17 |
| 12-17 16:12 | +10 | DOGE | UP | 0.56 | 0.68 | 0.86 |
| 12-17 16:12 | +5 | DOGE | UP | 0.56 | 0.68 | 0.86 |
| 12-17 16:10 | +10 stop | XRP | UP | 0.70 | 0.84 | 1.15 |
| 12-17 16:10 | +5 | XRP | UP | 0.70 | 0.76 | 0.32 |
| 12-17 16:09 | +5 | XRP | DOWN | 0.47 | 0.54 | 0.34 |
| 12-17 16:08 | +10 stop | BNB | UP | 0.59 | 0.82 | 2.02 |
| 12-17 16:08 | +5 | BNB | UP | 0.59 | 0.68 | 0.57 |
| 12-17 16:08 | +5 | XRP | DOWN | 0.46 | 0.58 | 0.84 |
| 12-17 16:07 | +5 | ETH | DOWN | 0.68 | yes | -6.96 |
| 12-17 16:07 | +10 stop | ETH | DOWN | 0.65 | 0.49 | -1.94 |
| 12-17 16:07 | +5 | BTC | DOWN | 0.69 | yes | -7.05 |
| 12-17 16:07 | +10 stop | BTC | DOWN | 0.60 | 0.39 | -2.44 |
| 12-17 16:06 | +10 stop | ZEC | UP | 0.71 | 0.82 | 0.84 |
| 12-17 16:05 | +5 | XRP | DOWN | 0.51 | 0.58 | 0.34 |
| 12-17 16:05 | +10 stop | BTC | DOWN | 0.60 | 0.41 | -2.24 |
| 12-17 16:05 | +20 | BTC | DOWN | 0.60 | yes | -6.17 |
| 12-17 16:05 | +15 | BTC | DOWN | 0.60 | yes | -6.17 |
| 12-17 16:05 | +10 | BTC | DOWN | 0.60 | yes | -6.17 |
| 12-17 16:05 | +5 | BTC | DOWN | 0.59 | 0.66 | 0.37 |
| 12-17 16:05 | +5 | SOL | DOWN | 0.63 | 0.78 | 1.20 |
| 12-17 16:04 | +5 | SOL | DOWN | 0.53 | 0.58 | 0.14 |
| 12-17 16:04 | +10 stop | NEAR | UP | 0.61 | 0.74 | 0.99 |
| 12-17 16:04 | +10 stop | ZEC | UP | 0.57 | 0.69 | 0.87 |
| 12-17 16:04 | +10 stop | HYPE | UP | 0.60 | 0.70 | 0.68 |
| 12-17 16:04 | +10 stop | XRP | DOWN | 0.56 | 0.32 | -2.74 |
| 12-17 16:04 | +20 | XRP | DOWN | 0.56 | 0.84 | 2.52 |
| 12-17 16:04 | +15 | XRP | DOWN | 0.56 | 0.84 | 2.52 |
| 12-17 16:04 | +10 | XRP | DOWN | 0.56 | 0.84 | 2.52 |
| 12-17 16:04 | +5 | XRP | DOWN | 0.57 | 0.63 | 0.25 |
| 12-17 16:03 | +10 stop | DOGE | UP | 0.57 | 0.84 | 2.42 |
| 12-17 16:03 | +10 | DOGE | UP | 0.57 | 0.84 | 2.42 |
| 12-17 16:03 | +10 stop | ZEC | UP | 0.57 | 0.67 | 0.66 |
| 12-17 16:03 | +10 stop | ETH | UP | 0.54 | 0.39 | -1.85 |
| 12-17 16:03 | +10 stop | BNB | UP | 0.62 | 0.43 | -2.23 |
| 12-17 16:03 | +20 | BNB | UP | 0.62 | 0.82 | 1.74 |
| 12-17 16:03 | +15 | BNB | UP | 0.62 | 0.82 | 1.74 |

# Range-Scalp Bot

*Updated Thu Dec 17 16:57 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 88568 | 77237 | 11331 (229) | 4 | $-23937.55 | -4.3% |
| **+10¢** | 65721 | 52481 | 13240 (284) | 4 | $-22458.83 | -5.4% |
| **+15¢** | 55015 | 40765 | 14250 (361) | 4 | $-20186.25 | -5.8% |
| **+20¢** | 48963 | 33977 | 14986 (442) | 5 | $-18178.01 | -5.9% |
| **+10¢ (15¢ stop)** | 107236 | 106932 | 304 (185) | 0 | $-39022.85 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-17 16:56 | +10 stop | ZEC | DOWN | 0.52 | 0.69 | 1.37 |
| 12-17 16:55 | +10 stop | NEAR | UP | 0.26 | 0.56 | 2.68 |
| 12-17 16:55 | +20 | NEAR | UP | 0.26 | 0.56 | 2.68 |
| 12-17 16:55 | +15 | NEAR | UP | 0.26 | 0.56 | 2.68 |
| 12-17 16:55 | +10 | NEAR | UP | 0.26 | 0.56 | 2.68 |
| 12-17 16:55 | +5 | NEAR | UP | 0.27 | 0.56 | 2.58 |
| 12-17 16:52 | +10 stop | XRP | UP | 0.71 | 0.89 | 1.58 |
| 12-17 16:51 | +10 stop | DOGE | UP | 0.71 | 0.54 | -1.99 |
| 12-17 16:50 | +10 stop | ZEC | UP | 0.65 | 0.84 | 1.64 |
| 12-17 16:50 | +5 | BTC | UP | 0.68 | 0.73 | 0.20 |
| 12-17 16:49 | +10 stop | NEAR | UP | 0.59 | 0.74 | 1.17 |
| 12-17 16:49 | +10 | NEAR | UP | 0.59 | 0.74 | 1.15 |
| 12-17 16:49 | +5 | NEAR | UP | 0.59 | 0.66 | 0.38 |
| 12-17 16:49 | +15 | ETH | UP | 0.70 | 0.95 | 2.35 |
| 12-17 16:48 | +10 stop | ETH | UP | 0.68 | 0.78 | 0.71 |
| 12-17 16:48 | +10 | ETH | UP | 0.67 | 0.78 | 0.81 |
| 12-17 16:48 | +10 stop | BTC | UP | 0.62 | 0.73 | 0.79 |
| 12-17 16:48 | +10 stop | SOL | UP | 0.59 | 0.71 | 0.92 |
| 12-17 16:48 | +10 stop | NEAR | UP | 0.45 | 0.55 | 0.66 |
| 12-17 16:48 | +20 | NEAR | UP | 0.45 | 0.66 | 1.78 |
| 12-17 16:48 | +15 | NEAR | UP | 0.45 | 0.60 | 1.17 |
| 12-17 16:48 | +10 | NEAR | UP | 0.45 | 0.55 | 0.66 |
| 12-17 16:48 | +5 | NEAR | UP | 0.45 | 0.55 | 0.64 |
| 12-17 16:48 | +10 stop | BNB | UP | 0.59 | 0.83 | 2.13 |
| 12-17 16:48 | +10 stop | XRP | UP | 0.65 | 0.48 | -2.00 |
| 12-17 16:48 | +10 stop | DOGE | UP | 0.47 | 0.66 | 1.56 |
| 12-17 16:48 | +5 | ETH | UP | 0.63 | 0.69 | 0.28 |
| 12-17 16:47 | +10 stop | BNB | DOWN | 0.59 | 0.44 | -1.85 |
| 12-17 16:47 | +20 | BNB | DOWN | 0.59 | open |  |
| 12-17 16:47 | +15 | BNB | DOWN | 0.59 | open |  |
| 12-17 16:47 | +10 | BNB | DOWN | 0.59 | open |  |
| 12-17 16:47 | +5 | BNB | DOWN | 0.59 | open |  |
| 12-17 16:47 | +10 stop | BTC | DOWN | 0.58 | 0.40 | -2.15 |
| 12-17 16:47 | +10 stop | XRP | DOWN | 0.60 | 0.45 | -1.85 |
| 12-17 16:47 | +20 | XRP | DOWN | 0.60 | open |  |
| 12-17 16:47 | +15 | XRP | DOWN | 0.60 | open |  |
| 12-17 16:47 | +10 | XRP | DOWN | 0.60 | open |  |
| 12-17 16:47 | +5 | XRP | DOWN | 0.60 | open |  |
| 12-17 16:47 | +10 stop | DOGE | DOWN | 0.66 | 0.41 | -2.83 |
| 12-17 16:47 | +20 | DOGE | DOWN | 0.66 | open |  |

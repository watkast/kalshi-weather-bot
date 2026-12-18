# Range-Scalp Bot

*Updated Fri Dec 18 00:05 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 89089 | 77705 | 11384 (229) | 1 | $-23987.23 | -4.3% |
| **+10¢** | 66098 | 52784 | 13314 (285) | 1 | $-22559.21 | -5.4% |
| **+15¢** | 55334 | 41008 | 14326 (362) | 1 | $-20255.47 | -5.8% |
| **+20¢** | 49241 | 34179 | 15062 (444) | 1 | $-18194.54 | -5.9% |
| **+10¢ (15¢ stop)** | 107821 | 107517 | 304 (185) | 1 | $-39194.55 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-18 00:03 | +10 stop | NEAR | UP | 0.68 | open |  |
| 12-18 00:02 | +10 stop | DOGE | UP | 0.62 | 0.81 | 1.61 |
| 12-18 00:02 | +20 | DOGE | UP | 0.63 | 0.86 | 2.06 |
| 12-18 00:02 | +15 | DOGE | UP | 0.62 | 0.81 | 1.62 |
| 12-18 00:02 | +10 | DOGE | UP | 0.62 | 0.81 | 1.62 |
| 12-18 00:02 | +5 | DOGE | UP | 0.62 | 0.81 | 1.62 |
| 12-18 00:02 | +10 stop | ZEC | UP | 0.59 | 0.79 | 1.71 |
| 12-18 00:02 | +20 | ZEC | UP | 0.59 | 0.79 | 1.71 |
| 12-18 00:02 | +15 | ZEC | UP | 0.58 | 0.79 | 1.82 |
| 12-18 00:02 | +10 | ZEC | UP | 0.58 | 0.79 | 1.82 |
| 12-18 00:02 | +5 | ZEC | UP | 0.58 | 0.79 | 1.82 |
| 12-18 00:02 | +10 stop | HYPE | UP | 0.60 | 0.70 | 0.69 |
| 12-18 00:02 | +20 | HYPE | UP | 0.60 | 0.84 | 2.14 |
| 12-18 00:02 | +15 | HYPE | UP | 0.59 | 0.84 | 2.23 |
| 12-18 00:02 | +10 | HYPE | UP | 0.55 | 0.70 | 1.17 |
| 12-18 00:02 | +5 | HYPE | UP | 0.56 | 0.70 | 1.07 |
| 12-18 00:01 | +10 stop | SOL | UP | 0.68 | 0.93 | 2.29 |
| 12-18 00:01 | +20 | SOL | UP | 0.67 | 0.93 | 2.38 |
| 12-18 00:01 | +15 | SOL | UP | 0.67 | 0.93 | 2.38 |
| 12-18 00:01 | +10 | SOL | UP | 0.67 | 0.77 | 0.71 |
| 12-18 00:01 | +5 | SOL | UP | 0.67 | 0.77 | 0.71 |
| 12-18 00:01 | +10 stop | XRP | UP | 0.71 | 0.82 | 0.84 |
| 12-18 00:01 | +15 | XRP | UP | 0.71 | 0.94 | 2.06 |
| 12-18 00:01 | +5 | XRP | UP | 0.71 | 0.82 | 0.84 |
| 12-18 00:01 | +10 stop | BNB | UP | 0.66 | 0.77 | 0.83 |
| 12-18 00:01 | +20 | BNB | UP | 0.66 | 0.94 | 2.58 |
| 12-18 00:01 | +15 | BNB | UP | 0.66 | 0.83 | 1.46 |
| 12-18 00:01 | +10 | BNB | UP | 0.65 | 0.77 | 0.91 |
| 12-18 00:01 | +5 | BNB | UP | 0.65 | 0.74 | 0.62 |
| 12-18 00:01 | +10 stop | NEAR | DOWN | 0.66 | 0.41 | -2.83 |
| 12-18 00:01 | +20 | NEAR | DOWN | 0.66 | open |  |
| 12-18 00:01 | +15 | NEAR | DOWN | 0.66 | open |  |
| 12-18 00:01 | +10 | NEAR | DOWN | 0.66 | open |  |
| 12-18 00:01 | +5 | NEAR | DOWN | 0.66 | open |  |
| 12-17 23:58 | +10 stop | BTC | DOWN | 0.55 | 0.16 | -4.18 |
| 12-17 23:58 | +5 | BTC | DOWN | 0.58 | yes | -5.98 |
| 12-17 23:58 | +10 stop | HYPE | UP | 0.21 | 0.66 | 4.22 |
| 12-17 23:58 | +20 | HYPE | UP | 0.21 | 0.66 | 4.22 |
| 12-17 23:58 | +15 | HYPE | UP | 0.21 | 0.66 | 4.22 |
| 12-17 23:58 | +10 | HYPE | UP | 0.20 | 0.66 | 4.32 |

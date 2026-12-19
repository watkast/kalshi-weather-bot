# Range-Scalp Bot

*Updated Sat Dec 19 02:44 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 90879 | 79284 | 11595 (235) | 4 | $-24345.04 | -4.3% |
| **+10¢** | 67386 | 53822 | 13564 (292) | 4 | $-22901.70 | -5.4% |
| **+15¢** | 56417 | 41818 | 14599 (373) | 6 | $-20536.95 | -5.8% |
| **+20¢** | 50199 | 34852 | 15347 (457) | 5 | $-18405.22 | -5.8% |
| **+10¢ (15¢ stop)** | 109904 | 109595 | 309 (188) | 0 | $-39843.65 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-19 02:43 | +10 stop | BNB | UP | 0.44 | 0.54 | 0.64 |
| 12-19 02:43 | +5 | BNB | UP | 0.44 | 0.54 | 0.64 |
| 12-19 02:42 | +10 stop | SOL | DOWN | 0.71 | 0.85 | 1.16 |
| 12-19 02:42 | +20 | SOL | DOWN | 0.71 | open |  |
| 12-19 02:42 | +15 | SOL | DOWN | 0.71 | open |  |
| 12-19 02:42 | +10 | SOL | DOWN | 0.71 | 0.85 | 1.16 |
| 12-19 02:42 | +5 | SOL | DOWN | 0.71 | 0.77 | 0.32 |
| 12-19 02:42 | +10 stop | BNB | UP | 0.60 | 0.72 | 0.83 |
| 12-19 02:42 | +15 | BNB | UP | 0.60 | open |  |
| 12-19 02:42 | +5 | BNB | UP | 0.61 | 0.72 | 0.78 |
| 12-19 02:42 | +10 stop | ZEC | UP | 0.71 | 0.86 | 1.26 |
| 12-19 02:41 | +10 stop | XRP | DOWN | 0.66 | 0.85 | 1.65 |
| 12-19 02:40 | +10 stop | SOL | DOWN | 0.64 | 0.76 | 0.90 |
| 12-19 02:40 | +10 stop | BTC | DOWN | 0.54 | 0.67 | 0.96 |
| 12-19 02:40 | +10 stop | BNB | DOWN | 0.53 | 0.64 | 0.75 |
| 12-19 02:40 | +10 stop | ETH | UP | 0.70 | 0.54 | -1.93 |
| 12-19 02:39 | +5 | BTC | DOWN | 0.62 | 0.67 | 0.17 |
| 12-19 02:39 | +5 | BTC | UP | 0.50 | 0.56 | 0.24 |
| 12-19 02:38 | +10 stop | ETH | UP | 0.71 | 0.52 | -2.23 |
| 12-19 02:38 | +10 stop | XRP | UP | 0.59 | 0.34 | -2.83 |
| 12-19 02:38 | +10 stop | BNB | UP | 0.52 | 0.36 | -1.95 |
| 12-19 02:37 | +10 stop | BTC | UP | 0.55 | 0.37 | -2.15 |
| 12-19 02:37 | +5 | BTC | UP | 0.55 | 0.62 | 0.35 |
| 12-19 02:37 | +10 stop | SOL | UP | 0.70 | 0.50 | -2.33 |
| 12-19 02:35 | +10 stop | BNB | DOWN | 0.59 | 0.38 | -2.44 |
| 12-19 02:35 | +10 stop | XRP | UP | 0.53 | 0.70 | 1.37 |
| 12-19 02:35 | +10 stop | ZEC | UP | 0.69 | 0.79 | 0.73 |
| 12-19 02:34 | +10 stop | NEAR | UP | 0.64 | 0.77 | 1.01 |
| 12-19 02:33 | +10 stop | DOGE | UP | 0.61 | 0.72 | 0.78 |
| 12-19 02:33 | +10 stop | ETH | DOWN | 0.67 | 0.48 | -2.24 |
| 12-19 02:33 | +10 | ETH | DOWN | 0.67 | open |  |
| 12-19 02:33 | +10 stop | BTC | DOWN | 0.68 | 0.52 | -1.94 |
| 12-19 02:33 | +15 | BTC | DOWN | 0.68 | 0.85 | 1.45 |
| 12-19 02:33 | +10 | BTC | DOWN | 0.68 | 0.80 | 0.92 |
| 12-19 02:33 | +5 | BTC | DOWN | 0.68 | 0.73 | 0.20 |
| 12-19 02:33 | +10 stop | SOL | DOWN | 0.53 | 0.32 | -2.44 |
| 12-19 02:33 | +20 | SOL | DOWN | 0.53 | 0.76 | 1.99 |
| 12-19 02:33 | +15 | SOL | DOWN | 0.53 | 0.76 | 1.99 |
| 12-19 02:33 | +10 | SOL | DOWN | 0.53 | 0.63 | 0.65 |
| 12-19 02:33 | +5 | SOL | DOWN | 0.53 | 0.61 | 0.45 |

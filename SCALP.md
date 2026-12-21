# Range-Scalp Bot

*Updated Mon Dec 21 02:21 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 94142 | 82119 | 12023 (246) | 3 | $-25260.06 | -4.3% |
| **+10¢** | 69765 | 55695 | 14070 (303) | 5 | $-23911.37 | -5.5% |
| **+15¢** | 58381 | 43249 | 15132 (385) | 6 | $-21421.37 | -5.9% |
| **+20¢** | 51924 | 36017 | 15907 (470) | 7 | $-19278.18 | -5.9% |
| **+10¢ (15¢ stop)** | 113762 | 113434 | 328 (198) | 0 | $-41218.26 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-21 02:19 | +10 stop | DOGE | UP | 0.69 | 0.80 | 0.83 |
| 12-21 02:19 | +10 | DOGE | UP | 0.69 | 0.80 | 0.83 |
| 12-21 02:19 | +5 | DOGE | UP | 0.69 | 0.80 | 0.83 |
| 12-21 02:19 | +10 stop | XRP | UP | 0.57 | 0.70 | 0.97 |
| 12-21 02:19 | +20 | XRP | UP | 0.57 | 0.79 | 1.90 |
| 12-21 02:19 | +15 | XRP | UP | 0.58 | 0.74 | 1.28 |
| 12-21 02:19 | +10 | XRP | UP | 0.58 | 0.70 | 0.87 |
| 12-21 02:19 | +5 | XRP | UP | 0.58 | 0.63 | 0.15 |
| 12-21 02:19 | +10 stop | SOL | UP | 0.69 | 0.81 | 0.94 |
| 12-21 02:19 | +5 | BNB | UP | 0.54 | 0.62 | 0.45 |
| 12-21 02:19 | +5 | BTC | UP | 0.59 | 0.71 | 0.88 |
| 12-21 02:18 | +10 stop | ETH | UP | 0.62 | 0.73 | 0.79 |
| 12-21 02:18 | +5 | BTC | UP | 0.62 | 0.67 | 0.17 |
| 12-21 02:16 | +10 stop | BTC | UP | 0.66 | 0.76 | 0.71 |
| 12-21 02:16 | +20 | BTC | UP | 0.67 | open |  |
| 12-21 02:16 | +15 | BTC | UP | 0.67 | open |  |
| 12-21 02:16 | +10 | BTC | UP | 0.67 | open |  |
| 12-21 02:16 | +5 | BTC | UP | 0.68 | 0.73 | 0.20 |
| 12-21 02:16 | +10 stop | BNB | UP | 0.67 | 0.52 | -1.84 |
| 12-21 02:16 | +20 | BNB | UP | 0.67 | open |  |
| 12-21 02:16 | +15 | BNB | UP | 0.67 | open |  |
| 12-21 02:16 | +10 | BNB | UP | 0.67 | 0.79 | 0.92 |
| 12-21 02:16 | +5 | BNB | UP | 0.67 | 0.73 | 0.30 |
| 12-21 02:16 | +10 stop | ZEC | UP | 0.62 | 0.81 | 1.62 |
| 12-21 02:16 | +10 stop | DOGE | UP | 0.71 | 0.81 | 0.74 |
| 12-21 02:16 | +20 | DOGE | UP | 0.71 | open |  |
| 12-21 02:16 | +15 | DOGE | UP | 0.71 | 0.86 | 1.26 |
| 12-21 02:16 | +10 | DOGE | UP | 0.71 | 0.81 | 0.74 |
| 12-21 02:16 | +5 | DOGE | UP | 0.71 | 0.78 | 0.42 |
| 12-21 02:16 | +10 stop | NEAR | UP | 0.70 | 0.82 | 0.96 |
| 12-21 02:16 | +20 | NEAR | UP | 0.70 | 0.91 | 1.92 |
| 12-21 02:16 | +15 | NEAR | UP | 0.70 | 0.88 | 1.59 |
| 12-21 02:16 | +10 | NEAR | UP | 0.70 | 0.82 | 0.96 |
| 12-21 02:16 | +5 | NEAR | UP | 0.70 | 0.82 | 0.96 |
| 12-21 02:15 | +10 stop | SOL | DOWN | 0.51 | 0.34 | -2.04 |
| 12-21 02:15 | +20 | SOL | DOWN | 0.51 | open |  |
| 12-21 02:15 | +15 | SOL | DOWN | 0.51 | open |  |
| 12-21 02:15 | +10 | SOL | DOWN | 0.51 | open |  |
| 12-21 02:15 | +5 | SOL | DOWN | 0.51 | open |  |
| 12-21 02:15 | +10 stop | ETH | DOWN | 0.52 | 0.28 | -2.73 |

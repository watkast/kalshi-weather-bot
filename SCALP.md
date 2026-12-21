# Range-Scalp Bot

*Updated Mon Dec 21 04:24 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 94291 | 82249 | 12042 (246) | 2 | $-25307.79 | -4.3% |
| **+10¢** | 69869 | 55778 | 14091 (303) | 2 | $-23956.14 | -5.5% |
| **+15¢** | 58467 | 43312 | 15155 (385) | 3 | $-21464.53 | -5.9% |
| **+20¢** | 52004 | 36072 | 15932 (470) | 5 | $-19318.71 | -5.9% |
| **+10¢ (15¢ stop)** | 113934 | 113606 | 328 (198) | 3 | $-41296.19 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-21 04:24 | +5 | BTC | UP | 0.69 | open |  |
| 12-21 04:24 | +10 stop | SOL | UP | 0.69 | open |  |
| 12-21 04:22 | +10 stop | BTC | UP | 0.62 | open |  |
| 12-21 04:22 | +20 | BTC | UP | 0.62 | open |  |
| 12-21 04:22 | +15 | BTC | UP | 0.62 | open |  |
| 12-21 04:22 | +10 | BTC | UP | 0.62 | open |  |
| 12-21 04:22 | +5 | BTC | UP | 0.61 | 0.67 | 0.27 |
| 12-21 04:22 | +15 | SOL | UP | 0.56 | open |  |
| 12-21 04:22 | +10 | SOL | UP | 0.56 | 0.68 | 0.83 |
| 12-21 04:22 | +5 | SOL | UP | 0.56 | 0.66 | 0.63 |
| 12-21 04:21 | +10 stop | BNB | UP | 0.59 | open |  |
| 12-21 04:19 | +10 stop | NEAR | UP | 0.70 | 0.80 | 0.73 |
| 12-21 04:19 | +10 stop | SOL | UP | 0.68 | 0.51 | -2.04 |
| 12-21 04:19 | +10 stop | DOGE | UP | 0.62 | 0.72 | 0.68 |
| 12-21 04:18 | +10 stop | ETH | UP | 0.63 | 0.78 | 1.20 |
| 12-21 04:18 | +10 | ETH | UP | 0.62 | 0.78 | 1.30 |
| 12-21 04:18 | +5 | ETH | UP | 0.62 | 0.78 | 1.30 |
| 12-21 04:18 | +10 stop | NEAR | UP | 0.57 | 0.73 | 1.28 |
| 12-21 04:18 | +5 | BTC | UP | 0.60 | 0.69 | 0.58 |
| 12-21 04:17 | +10 stop | NEAR | UP | 0.70 | 0.51 | -2.23 |
| 12-21 04:17 | +20 | NEAR | UP | 0.70 | open |  |
| 12-21 04:17 | +15 | NEAR | UP | 0.70 | 0.86 | 1.36 |
| 12-21 04:17 | +10 | NEAR | UP | 0.70 | 0.80 | 0.73 |
| 12-21 04:17 | +5 | NEAR | UP | 0.70 | 0.80 | 0.73 |
| 12-21 04:17 | +10 stop | BNB | DOWN | 0.57 | 0.36 | -2.45 |
| 12-21 04:17 | +20 | BNB | DOWN | 0.57 | open |  |
| 12-21 04:17 | +15 | BNB | DOWN | 0.57 | open |  |
| 12-21 04:17 | +10 | BNB | DOWN | 0.57 | open |  |
| 12-21 04:17 | +5 | BNB | DOWN | 0.57 | open |  |
| 12-21 04:16 | +10 stop | DOGE | UP | 0.68 | 0.53 | -1.87 |
| 12-21 04:16 | +20 | DOGE | UP | 0.68 | open |  |
| 12-21 04:16 | +15 | DOGE | UP | 0.68 | 0.87 | 1.63 |
| 12-21 04:16 | +10 | DOGE | UP | 0.68 | 0.79 | 0.79 |
| 12-21 04:16 | +5 | DOGE | UP | 0.68 | 0.79 | 0.79 |
| 12-21 04:16 | +5 | XRP | UP | 0.63 | 0.69 | 0.28 |
| 12-21 04:16 | +5 | ETH | UP | 0.58 | 0.68 | 0.66 |
| 12-21 04:16 | +10 stop | XRP | UP | 0.62 | 0.74 | 0.89 |
| 12-21 04:16 | +20 | XRP | UP | 0.62 | 0.87 | 2.25 |
| 12-21 04:16 | +15 | XRP | UP | 0.62 | 0.77 | 1.20 |
| 12-21 04:16 | +10 | XRP | UP | 0.62 | 0.74 | 0.89 |

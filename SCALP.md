# Range-Scalp Bot

*Updated Sun Dec 27 15:40 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 103388 | 90249 | 13139 (270) | 4 | $-27412.60 | -4.2% |
| **+10¢** | 76415 | 61006 | 15409 (329) | 5 | $-26184.40 | -5.5% |
| **+15¢** | 63917 | 47361 | 16556 (413) | 5 | $-23351.17 | -5.8% |
| **+20¢** | 56864 | 39436 | 17428 (513) | 5 | $-21042.86 | -5.9% |
| **+10¢ (15¢ stop)** | 124363 | 123997 | 366 (219) | 1 | $-44143.54 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-27 15:38 | +10 stop | SOL | DOWN | 0.58 | 0.70 | 0.87 |
| 12-27 15:38 | +10 stop | HYPE | DOWN | 0.57 | open |  |
| 12-27 15:37 | +10 stop | ETH | DOWN | 0.69 | 0.83 | 1.15 |
| 12-27 15:37 | +10 stop | SOL | DOWN | 0.62 | 0.42 | -2.35 |
| 12-27 15:36 | +20 | SOL | UP | 0.54 | open |  |
| 12-27 15:36 | +15 | SOL | UP | 0.64 | open |  |
| 12-27 15:36 | +10 | SOL | UP | 0.64 | open |  |
| 12-27 15:35 | +10 stop | SOL | UP | 0.70 | 0.51 | -2.23 |
| 12-27 15:35 | +10 stop | DOGE | DOWN | 0.56 | 0.75 | 1.58 |
| 12-27 15:35 | +20 | DOGE | DOWN | 0.56 | 0.80 | 2.10 |
| 12-27 15:35 | +5 | XRP | DOWN | 0.59 | 0.74 | 1.19 |
| 12-27 15:35 | +10 stop | XRP | DOWN | 0.60 | 0.74 | 1.09 |
| 12-27 15:35 | +10 | XRP | DOWN | 0.60 | 0.74 | 1.09 |
| 12-27 15:35 | +10 stop | HYPE | UP | 0.69 | 0.42 | -3.03 |
| 12-27 15:34 | +5 | XRP | DOWN | 0.59 | 0.67 | 0.47 |
| 12-27 15:34 | +5 | BNB | DOWN | 0.60 | 0.65 | 0.17 |
| 12-27 15:33 | +10 stop | BNB | DOWN | 0.66 | 0.79 | 1.02 |
| 12-27 15:33 | +15 | DOGE | DOWN | 0.60 | 0.75 | 1.19 |
| 12-27 15:33 | +5 | XRP | DOWN | 0.54 | 0.66 | 0.86 |
| 12-27 15:33 | +10 stop | ETH | DOWN | 0.54 | 0.70 | 1.27 |
| 12-27 15:33 | +5 | BNB | DOWN | 0.64 | 0.71 | 0.38 |
| 12-27 15:32 | +5 | ZEC | DOWN | 0.68 | 0.74 | 0.30 |
| 12-27 15:32 | +10 stop | DOGE | DOWN | 0.68 | 0.53 | -1.84 |
| 12-27 15:32 | +10 | DOGE | DOWN | 0.68 | 0.80 | 0.92 |
| 12-27 15:32 | +10 stop | BTC | DOWN | 0.68 | 0.51 | -2.04 |
| 12-27 15:32 | +20 | BTC | DOWN | 0.68 | 0.89 | 1.87 |
| 12-27 15:32 | +15 | BTC | DOWN | 0.68 | 0.89 | 1.87 |
| 12-27 15:32 | +10 | BTC | DOWN | 0.67 | 0.82 | 1.23 |
| 12-27 15:32 | +5 | BTC | DOWN | 0.69 | 0.82 | 1.04 |
| 12-27 15:32 | +5 | DOGE | DOWN | 0.68 | 0.75 | 0.40 |
| 12-27 15:32 | +10 stop | HYPE | DOWN | 0.68 | 0.51 | -2.04 |
| 12-27 15:32 | +20 | HYPE | DOWN | 0.68 | open |  |
| 12-27 15:32 | +15 | HYPE | DOWN | 0.68 | open |  |
| 12-27 15:32 | +10 | HYPE | DOWN | 0.69 | open |  |
| 12-27 15:32 | +5 | HYPE | DOWN | 0.69 | open |  |
| 12-27 15:32 | +5 | SOL | DOWN | 0.69 | open |  |
| 12-27 15:32 | +10 stop | XRP | DOWN | 0.57 | 0.67 | 0.66 |
| 12-27 15:32 | +20 | XRP | DOWN | 0.57 | 0.82 | 2.21 |
| 12-27 15:32 | +15 | XRP | DOWN | 0.57 | 0.74 | 1.38 |
| 12-27 15:32 | +10 | XRP | DOWN | 0.57 | 0.67 | 0.66 |

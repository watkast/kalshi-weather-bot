# Range-Scalp Bot

*Updated Mon Dec 07 06:14 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 81499 | 71077 | 10422 (192) | 5 | $-22136.33 | -4.3% |
| **+10¢** | 60572 | 48376 | 12196 (240) | 7 | $-20947.57 | -5.5% |
| **+15¢** | 50746 | 37619 | 13127 (302) | 7 | $-18872.76 | -5.9% |
| **+20¢** | 45166 | 31354 | 13812 (376) | 7 | $-17089.52 | -6.0% |
| **+10¢ (15¢ stop)** | 98990 | 98735 | 255 (151) | 0 | $-36491.86 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-07 06:10 | +10 stop | HYPE | UP | 0.68 | 0.84 | 1.34 |
| 12-07 06:10 | +10 stop | NEAR | UP | 0.70 | 0.88 | 1.57 |
| 12-07 06:09 | +10 stop | HYPE | DOWN | 0.53 | 0.63 | 0.65 |
| 12-07 06:08 | +10 stop | SOL | UP | 0.69 | 0.82 | 1.04 |
| 12-07 06:08 | +10 stop | HYPE | UP | 0.69 | 0.40 | -3.22 |
| 12-07 06:08 | +10 stop | BNB | UP | 0.69 | 0.53 | -1.93 |
| 12-07 06:08 | +10 stop | HYPE | DOWN | 0.43 | 0.53 | 0.64 |
| 12-07 06:08 | +15 | SOL | DOWN | 0.52 | open |  |
| 12-07 06:08 | +10 stop | XRP | UP | 0.61 | 0.76 | 1.20 |
| 12-07 06:08 | +5 | XRP | UP | 0.61 | 0.69 | 0.48 |
| 12-07 06:07 | +10 stop | BTC | UP | 0.63 | 0.80 | 1.41 |
| 12-07 06:07 | +10 stop | NEAR | UP | 0.55 | 0.72 | 1.37 |
| 12-07 06:07 | +10 stop | SOL | DOWN | 0.68 | 0.50 | -2.14 |
| 12-07 06:07 | +10 | SOL | DOWN | 0.68 | open |  |
| 12-07 06:07 | +5 | SOL | DOWN | 0.68 | open |  |
| 12-07 06:06 | +5 | XRP | DOWN | 0.55 | 0.62 | 0.32 |
| 12-07 06:06 | +5 | XRP | DOWN | 0.46 | 0.63 | 1.33 |
| 12-07 06:06 | +10 stop | HYPE | UP | 0.58 | 0.68 | 0.66 |
| 12-07 06:05 | +10 stop | XRP | DOWN | 0.61 | 0.42 | -2.25 |
| 12-07 06:05 | +5 | SOL | DOWN | 0.56 | 0.64 | 0.45 |
| 12-07 06:05 | +10 stop | NEAR | UP | 0.65 | 0.75 | 0.70 |
| 12-07 06:04 | +5 | ETH | UP | 0.61 | 0.78 | 1.40 |
| 12-07 06:04 | +5 | SOL | UP | 0.50 | 0.55 | 0.14 |
| 12-07 06:03 | +10 stop | BTC | UP | 0.66 | 0.76 | 0.71 |
| 12-07 06:03 | +10 stop | BNB | UP | 0.63 | 0.47 | -1.93 |
| 12-07 06:03 | +5 | DOGE | UP | 0.57 | 0.71 | 1.07 |
| 12-07 06:03 | +10 stop | HYPE | UP | 0.67 | 0.52 | -1.84 |
| 12-07 06:03 | +20 | HYPE | UP | 0.67 | 0.93 | 2.42 |
| 12-07 06:03 | +15 | HYPE | UP | 0.68 | 0.84 | 1.34 |
| 12-07 06:03 | +10 | HYPE | UP | 0.68 | 0.84 | 1.34 |
| 12-07 06:03 | +5 | HYPE | UP | 0.68 | 0.84 | 1.37 |
| 12-07 06:03 | +10 stop | ZEC | UP | 0.62 | 0.75 | 0.99 |
| 12-07 06:02 | +10 stop | BTC | UP | 0.52 | 0.63 | 0.75 |
| 12-07 06:02 | +10 stop | XRP | UP | 0.64 | 0.39 | -2.84 |
| 12-07 06:02 | +10 stop | ETH | UP | 0.59 | 0.78 | 1.60 |
| 12-07 06:02 | +20 | ETH | UP | 0.59 | 0.81 | 1.92 |
| 12-07 06:02 | +15 | ETH | UP | 0.59 | 0.78 | 1.60 |
| 12-07 06:02 | +10 | ETH | UP | 0.59 | 0.78 | 1.60 |
| 12-07 06:02 | +5 | ETH | UP | 0.59 | 0.65 | 0.27 |
| 12-07 06:02 | +10 stop | DOGE | DOWN | 0.50 | 0.28 | -2.53 |

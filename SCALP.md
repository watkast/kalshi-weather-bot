# Range-Scalp Bot

*Updated Wed Dec 23 05:11 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 96976 | 84588 | 12388 (251) | 1 | $-26148.08 | -4.3% |
| **+10¢** | 71794 | 57301 | 14493 (307) | 1 | $-24768.48 | -5.5% |
| **+15¢** | 60098 | 44507 | 15591 (391) | 1 | $-22217.26 | -5.9% |
| **+20¢** | 53435 | 37034 | 16401 (482) | 1 | $-20079.05 | -6.0% |
| **+10¢ (15¢ stop)** | 117011 | 116669 | 342 (203) | 0 | $-42178.27 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-23 05:09 | +10 stop | DOGE | DOWN | 0.57 | 0.87 | 2.74 |
| 12-23 05:09 | +10 | DOGE | DOWN | 0.57 | 0.87 | 2.74 |
| 12-23 05:09 | +5 | DOGE | DOWN | 0.57 | 0.87 | 2.74 |
| 12-23 05:08 | +10 stop | ETH | DOWN | 0.54 | 0.69 | 1.17 |
| 12-23 05:08 | +5 | HYPE | DOWN | 0.60 | 0.98 | 3.63 |
| 12-23 05:08 | +10 stop | HYPE | DOWN | 0.59 | 0.98 | 3.73 |
| 12-23 05:06 | +10 stop | ETH | UP | 0.53 | 0.37 | -1.95 |
| 12-23 05:05 | +10 stop | BTC | DOWN | 0.60 | 0.71 | 0.78 |
| 12-23 05:04 | +10 stop | HYPE | UP | 0.64 | 0.49 | -1.85 |
| 12-23 05:04 | +10 stop | DOGE | UP | 0.63 | 0.46 | -2.05 |
| 12-23 05:03 | +10 stop | SOL | DOWN | 0.68 | 0.78 | 0.71 |
| 12-23 05:03 | +10 | SOL | DOWN | 0.68 | 0.78 | 0.71 |
| 12-23 05:03 | +5 | SOL | DOWN | 0.68 | 0.74 | 0.30 |
| 12-23 05:02 | +5 | ETH | DOWN | 0.61 | 0.69 | 0.48 |
| 12-23 05:02 | +5 | XRP | DOWN | 0.68 | 0.74 | 0.30 |
| 12-23 05:02 | +10 stop | ETH | DOWN | 0.56 | 0.39 | -2.05 |
| 12-23 05:02 | +20 | ETH | DOWN | 0.56 | 0.89 | 3.05 |
| 12-23 05:02 | +15 | ETH | DOWN | 0.56 | 0.75 | 1.58 |
| 12-23 05:02 | +10 | ETH | DOWN | 0.56 | 0.69 | 0.97 |
| 12-23 05:02 | +5 | ETH | DOWN | 0.56 | 0.61 | 0.15 |
| 12-23 05:02 | +10 stop | SOL | DOWN | 0.59 | 0.70 | 0.78 |
| 12-23 05:02 | +20 | SOL | DOWN | 0.59 | 0.86 | 2.44 |
| 12-23 05:02 | +15 | SOL | DOWN | 0.60 | 0.78 | 1.50 |
| 12-23 05:02 | +10 | SOL | DOWN | 0.60 | 0.70 | 0.68 |
| 12-23 05:02 | +5 | SOL | DOWN | 0.60 | 0.66 | 0.27 |
| 12-23 05:02 | +10 stop | NEAR | UP | 0.66 | 0.47 | -2.24 |
| 12-23 05:02 | +20 | NEAR | UP | 0.66 | open |  |
| 12-23 05:02 | +15 | NEAR | UP | 0.66 | open |  |
| 12-23 05:02 | +10 | NEAR | UP | 0.66 | open |  |
| 12-23 05:02 | +5 | NEAR | UP | 0.66 | open |  |
| 12-23 05:02 | +10 stop | XRP | DOWN | 0.60 | 0.74 | 1.09 |
| 12-23 05:02 | +20 | XRP | DOWN | 0.60 | 0.84 | 2.13 |
| 12-23 05:02 | +15 | XRP | DOWN | 0.61 | 0.79 | 1.51 |
| 12-23 05:02 | +10 | XRP | DOWN | 0.61 | 0.74 | 0.99 |
| 12-23 05:02 | +5 | XRP | DOWN | 0.61 | 0.66 | 0.17 |
| 12-23 05:01 | +10 stop | DOGE | DOWN | 0.56 | 0.38 | -2.15 |
| 12-23 05:01 | +20 | DOGE | DOWN | 0.56 | 0.87 | 2.84 |
| 12-23 05:01 | +15 | DOGE | DOWN | 0.56 | 0.87 | 2.84 |
| 12-23 05:01 | +10 | DOGE | DOWN | 0.56 | 0.69 | 0.97 |
| 12-23 05:01 | +5 | DOGE | DOWN | 0.56 | 0.69 | 0.97 |

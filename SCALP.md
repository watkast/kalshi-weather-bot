# Range-Scalp Bot

*Updated Sun Dec 06 17:15 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 80793 | 70465 | 10328 (184) | 3 | $-21954.46 | -4.3% |
| **+10¢** | 60070 | 47978 | 12092 (229) | 3 | $-20823.73 | -5.5% |
| **+15¢** | 50328 | 37313 | 13015 (291) | 3 | $-18765.10 | -5.9% |
| **+20¢** | 44790 | 31098 | 13692 (365) | 3 | $-16982.12 | -6.0% |
| **+10¢ (15¢ stop)** | 98164 | 97919 | 245 (146) | 0 | $-36280.74 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-06 17:13 | +10 stop | XRP | DOWN | 0.46 | 0.64 | 1.45 |
| 12-06 17:13 | +10 stop | XRP | UP | 0.30 | 0.64 | 3.08 |
| 12-06 17:12 | +10 stop | BTC | DOWN | 0.68 | 0.36 | -3.53 |
| 12-06 17:11 | +10 stop | BTC | UP | 0.62 | 0.46 | -1.95 |
| 12-06 17:10 | +10 stop | SOL | DOWN | 0.58 | 0.84 | 2.32 |
| 12-06 17:10 | +10 | SOL | DOWN | 0.58 | 0.84 | 2.32 |
| 12-06 17:10 | +5 | SOL | DOWN | 0.58 | 0.67 | 0.56 |
| 12-06 17:08 | +10 stop | HYPE | DOWN | 0.58 | 0.68 | 0.66 |
| 12-06 17:08 | +10 stop | DOGE | UP | 0.58 | 0.70 | 0.87 |
| 12-06 17:08 | +10 stop | ETH | UP | 0.51 | 0.24 | -3.01 |
| 12-06 17:08 | +10 stop | BTC | UP | 0.71 | 0.82 | 0.84 |
| 12-06 17:07 | +10 stop | ETH | DOWN | 0.68 | 0.46 | -2.54 |
| 12-06 17:07 | +10 stop | DOGE | DOWN | 0.58 | 0.40 | -2.15 |
| 12-06 17:06 | +10 stop | DOGE | DOWN | 0.46 | 0.57 | 0.74 |
| 12-06 17:06 | +10 stop | SOL | UP | 0.51 | 0.34 | -2.04 |
| 12-06 17:05 | +10 stop | HYPE | UP | 0.56 | 0.41 | -1.85 |
| 12-06 17:05 | +15 | NEAR | DOWN | 0.70 | 0.87 | 1.47 |
| 12-06 17:05 | +5 | NEAR | DOWN | 0.70 | 0.75 | 0.21 |
| 12-06 17:05 | +10 stop | BNB | UP | 0.57 | 0.71 | 1.07 |
| 12-06 17:05 | +10 stop | XRP | UP | 0.65 | 0.80 | 1.22 |
| 12-06 17:05 | +5 | BTC | DOWN | 0.67 | open |  |
| 12-06 17:03 | +10 stop | ZEC | DOWN | 0.70 | 0.80 | 0.73 |
| 12-06 17:03 | +20 | ZEC | DOWN | 0.70 | 0.90 | 1.78 |
| 12-06 17:03 | +15 | ZEC | DOWN | 0.70 | 0.88 | 1.57 |
| 12-06 17:03 | +10 | ZEC | DOWN | 0.70 | 0.80 | 0.73 |
| 12-06 17:03 | +5 | ZEC | DOWN | 0.70 | 0.80 | 0.73 |
| 12-06 17:03 | +10 stop | XRP | DOWN | 0.57 | 0.41 | -1.95 |
| 12-06 17:03 | +10 stop | BTC | DOWN | 0.68 | 0.45 | -2.64 |
| 12-06 17:03 | +20 | BTC | DOWN | 0.68 | open |  |
| 12-06 17:03 | +15 | BTC | DOWN | 0.68 | open |  |
| 12-06 17:03 | +10 | BTC | DOWN | 0.67 | open |  |
| 12-06 17:03 | +5 | BTC | DOWN | 0.67 | 0.73 | 0.30 |
| 12-06 17:02 | +5 | BNB | DOWN | 0.63 | open |  |
| 12-06 17:02 | +10 stop | DOGE | DOWN | 0.69 | 0.51 | -2.13 |
| 12-06 17:02 | +10 | DOGE | DOWN | 0.69 | 0.80 | 0.83 |
| 12-06 17:02 | +5 | DOGE | DOWN | 0.69 | 0.74 | 0.21 |
| 12-06 17:02 | +10 stop | HYPE | DOWN | 0.64 | 0.48 | -1.95 |
| 12-06 17:02 | +10 | HYPE | DOWN | 0.64 | 0.74 | 0.69 |
| 12-06 17:02 | +10 stop | NEAR | DOWN | 0.71 | 0.81 | 0.74 |
| 12-06 17:02 | +10 | NEAR | DOWN | 0.71 | 0.81 | 0.74 |

# Range-Scalp Bot

*Updated Sun Dec 06 15:23 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 80643 | 70329 | 10314 (184) | 4 | $-21949.49 | -4.3% |
| **+10¢** | 59959 | 47883 | 12076 (229) | 4 | $-20818.20 | -5.5% |
| **+15¢** | 50239 | 37243 | 12996 (290) | 4 | $-18753.17 | -5.9% |
| **+20¢** | 44718 | 31044 | 13674 (365) | 4 | $-16977.38 | -6.1% |
| **+10¢ (15¢ stop)** | 97976 | 97731 | 245 (146) | 0 | $-36200.14 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-06 15:22 | +10 stop | NEAR | DOWN | 0.57 | 0.41 | -1.95 |
| 12-06 15:22 | +20 | NEAR | DOWN | 0.57 | open |  |
| 12-06 15:22 | +15 | NEAR | DOWN | 0.57 | open |  |
| 12-06 15:22 | +10 | NEAR | DOWN | 0.57 | open |  |
| 12-06 15:22 | +5 | NEAR | DOWN | 0.57 | open |  |
| 12-06 15:21 | +10 stop | HYPE | DOWN | 0.70 | 0.55 | -1.83 |
| 12-06 15:21 | +10 | HYPE | DOWN | 0.70 | open |  |
| 12-06 15:21 | +5 | HYPE | DOWN | 0.70 | open |  |
| 12-06 15:19 | +10 stop | ZEC | DOWN | 0.64 | 0.47 | -2.05 |
| 12-06 15:19 | +10 stop | SOL | UP | 0.53 | 0.74 | 1.78 |
| 12-06 15:19 | +10 stop | ETH | UP | 0.70 | 0.82 | 0.94 |
| 12-06 15:19 | +10 | ETH | UP | 0.70 | 0.82 | 0.94 |
| 12-06 15:18 | +5 | ETH | UP | 0.67 | 0.74 | 0.40 |
| 12-06 15:18 | +10 stop | BNB | UP | 0.69 | 0.79 | 0.74 |
| 12-06 15:18 | +20 | BNB | UP | 0.68 | 0.89 | 1.87 |
| 12-06 15:18 | +15 | BNB | UP | 0.68 | 0.83 | 1.24 |
| 12-06 15:18 | +10 | BNB | UP | 0.68 | 0.78 | 0.71 |
| 12-06 15:18 | +5 | BNB | UP | 0.68 | 0.78 | 0.71 |
| 12-06 15:18 | +10 | NEAR | DOWN | 0.62 | 0.78 | 1.30 |
| 12-06 15:17 | +10 stop | NEAR | DOWN | 0.64 | 0.78 | 1.10 |
| 12-06 15:17 | +5 | NEAR | DOWN | 0.64 | 0.78 | 1.10 |
| 12-06 15:17 | +10 stop | ZEC | DOWN | 0.64 | 0.46 | -2.15 |
| 12-06 15:17 | +20 | ZEC | DOWN | 0.64 | open |  |
| 12-06 15:17 | +15 | ZEC | DOWN | 0.64 | open |  |
| 12-06 15:17 | +10 | ZEC | DOWN | 0.64 | open |  |
| 12-06 15:17 | +5 | ZEC | DOWN | 0.64 | open |  |
| 12-06 15:17 | +10 stop | SOL | DOWN | 0.62 | 0.44 | -2.13 |
| 12-06 15:17 | +20 | SOL | DOWN | 0.62 | open |  |
| 12-06 15:17 | +15 | SOL | DOWN | 0.62 | open |  |
| 12-06 15:17 | +10 | SOL | DOWN | 0.62 | open |  |
| 12-06 15:17 | +5 | SOL | DOWN | 0.62 | open |  |
| 12-06 15:17 | +20 | XRP | UP | 0.71 | 0.92 | 1.85 |
| 12-06 15:16 | +10 stop | DOGE | UP | 0.69 | 0.79 | 0.73 |
| 12-06 15:16 | +20 | DOGE | UP | 0.69 | 0.95 | 2.45 |
| 12-06 15:16 | +15 | DOGE | UP | 0.69 | 0.86 | 1.46 |
| 12-06 15:16 | +10 | DOGE | UP | 0.69 | 0.79 | 0.73 |
| 12-06 15:16 | +5 | DOGE | UP | 0.69 | 0.76 | 0.42 |
| 12-06 15:16 | +10 stop | BTC | UP | 0.66 | 0.84 | 1.54 |
| 12-06 15:16 | +20 | BTC | UP | 0.66 | 0.86 | 1.75 |
| 12-06 15:16 | +15 | BTC | UP | 0.66 | 0.84 | 1.54 |

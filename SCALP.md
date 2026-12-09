# Range-Scalp Bot

*Updated Wed Dec 09 22:30 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 83407 | 72730 | 10677 (200) | 2 | $-22737.01 | -4.3% |
| **+10¢** | 61928 | 49426 | 12502 (252) | 2 | $-21585.07 | -5.5% |
| **+15¢** | 51862 | 38405 | 13457 (316) | 2 | $-19530.13 | -6.0% |
| **+20¢** | 46172 | 32017 | 14155 (391) | 2 | $-17681.45 | -6.1% |
| **+10¢ (15¢ stop)** | 101264 | 100994 | 270 (162) | 0 | $-37505.08 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-09 22:28 | +10 stop | SOL | DOWN | 0.71 | 0.81 | 0.74 |
| 12-09 22:26 | +10 stop | SOL | UP | 0.67 | 0.48 | -2.24 |
| 12-09 22:26 | +5 | SOL | UP | 0.68 | 0.98 | 2.79 |
| 12-09 22:26 | +5 | XRP | UP | 0.55 | open |  |
| 12-09 22:26 | +10 stop | BNB | UP | 0.57 | 0.27 | -3.31 |
| 12-09 22:26 | +10 stop | XRP | UP | 0.57 | 0.29 | -3.13 |
| 12-09 22:26 | +5 | XRP | UP | 0.54 | 0.64 | 0.65 |
| 12-09 22:25 | +10 stop | DOGE | UP | 0.56 | 0.32 | -2.76 |
| 12-09 22:24 | +5 | XRP | UP | 0.55 | 0.63 | 0.45 |
| 12-09 22:24 | +10 stop | XRP | UP | 0.61 | 0.72 | 0.78 |
| 12-09 22:23 | +10 stop | DOGE | DOWN | 0.56 | 0.40 | -1.95 |
| 12-09 22:23 | +15 | DOGE | DOWN | 0.56 | 0.88 | 2.94 |
| 12-09 22:23 | +10 | DOGE | DOWN | 0.56 | 0.66 | 0.66 |
| 12-09 22:23 | +5 | DOGE | DOWN | 0.56 | 0.66 | 0.66 |
| 12-09 22:22 | +10 stop | BNB | DOWN | 0.62 | 0.46 | -1.94 |
| 12-09 22:22 | +5 | BNB | DOWN | 0.62 | 0.71 | 0.58 |
| 12-09 22:22 | +10 stop | BTC | UP | 0.63 | 0.73 | 0.69 |
| 12-09 22:21 | +10 stop | XRP | DOWN | 0.61 | 0.46 | -1.85 |
| 12-09 22:20 | +10 stop | SOL | UP | 0.66 | 0.79 | 1.02 |
| 12-09 22:20 | +5 | SOL | UP | 0.66 | 0.72 | 0.29 |
| 12-09 22:20 | +10 stop | BNB | DOWN | 0.60 | 0.70 | 0.68 |
| 12-09 22:20 | +5 | HYPE | UP | 0.63 | 0.70 | 0.38 |
| 12-09 22:20 | +10 stop | ETH | UP | 0.68 | 0.78 | 0.71 |
| 12-09 22:20 | +5 | ETH | UP | 0.68 | 0.73 | 0.20 |
| 12-09 22:20 | +10 stop | BTC | UP | 0.65 | 0.49 | -1.94 |
| 12-09 22:20 | +10 stop | XRP | UP | 0.58 | 0.42 | -1.95 |
| 12-09 22:20 | +5 | XRP | UP | 0.62 | 0.67 | 0.18 |
| 12-09 22:19 | +10 stop | NEAR | UP | 0.59 | 0.40 | -2.24 |
| 12-09 22:19 | +5 | NEAR | UP | 0.60 | open |  |
| 12-09 22:18 | +10 stop | XRP | UP | 0.54 | 0.66 | 0.86 |
| 12-09 22:18 | +5 | XRP | UP | 0.54 | 0.66 | 0.86 |
| 12-09 22:18 | +10 stop | BNB | DOWN | 0.61 | 0.37 | -2.70 |
| 12-09 22:18 | +5 | SOL | UP | 0.55 | 0.60 | 0.15 |
| 12-09 22:17 | +10 stop | BTC | UP | 0.56 | 0.73 | 1.38 |
| 12-09 22:17 | +10 stop | ZEC | UP | 0.70 | 0.81 | 0.84 |
| 12-09 22:17 | +20 | ZEC | UP | 0.70 | 0.92 | 1.94 |
| 12-09 22:17 | +15 | ZEC | UP | 0.70 | 0.88 | 1.57 |
| 12-09 22:17 | +10 | ZEC | UP | 0.70 | 0.81 | 0.84 |
| 12-09 22:17 | +5 | ZEC | UP | 0.70 | 0.81 | 0.84 |
| 12-09 22:17 | +10 stop | SOL | UP | 0.60 | 0.72 | 0.88 |

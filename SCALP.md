# Range-Scalp Bot

*Updated Tue Dec 29 03:29 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 105191 | 91774 | 13417 (277) | 1 | $-28222.45 | -4.3% |
| **+10¢** | 77752 | 62027 | 15725 (343) | 1 | $-26934.27 | -5.5% |
| **+15¢** | 65032 | 48134 | 16898 (427) | 1 | $-24114.36 | -5.9% |
| **+20¢** | 57884 | 40108 | 17776 (528) | 1 | $-21683.70 | -6.0% |
| **+10¢ (15¢ stop)** | 126560 | 126186 | 374 (222) | 0 | $-44778.21 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-29 03:28 | +10 stop | DOGE | UP | 0.66 | 0.47 | -2.24 |
| 12-29 03:28 | +20 | DOGE | UP | 0.66 | open |  |
| 12-29 03:28 | +15 | DOGE | UP | 0.66 | open |  |
| 12-29 03:28 | +10 | DOGE | UP | 0.66 | open |  |
| 12-29 03:28 | +5 | DOGE | UP | 0.65 | open |  |
| 12-29 03:27 | +5 | HYPE | UP | 0.64 | 0.71 | 0.38 |
| 12-29 03:27 | +5 | ETH | UP | 0.38 | 0.57 | 1.55 |
| 12-29 03:26 | +10 stop | ETH | UP | 0.61 | 0.25 | -3.91 |
| 12-29 03:26 | +20 | ETH | UP | 0.61 | 0.98 | 3.55 |
| 12-29 03:26 | +15 | ETH | UP | 0.62 | 0.98 | 3.45 |
| 12-29 03:26 | +10 | ETH | UP | 0.63 | 0.76 | 1.00 |
| 12-29 03:26 | +5 | ETH | UP | 0.63 | 0.69 | 0.28 |
| 12-29 03:21 | +10 | HYPE | UP | 0.61 | 0.72 | 0.78 |
| 12-29 03:21 | +10 stop | SOL | UP | 0.55 | 0.73 | 1.49 |
| 12-29 03:21 | +10 | SOL | UP | 0.55 | 0.73 | 1.50 |
| 12-29 03:21 | +5 | SOL | UP | 0.54 | 0.60 | 0.25 |
| 12-29 03:20 | +5 | HYPE | UP | 0.65 | 0.72 | 0.39 |
| 12-29 03:20 | +10 stop | ETH | UP | 0.68 | 0.82 | 1.15 |
| 12-29 03:20 | +20 | ETH | UP | 0.68 | 0.92 | 2.19 |
| 12-29 03:20 | +15 | ETH | UP | 0.68 | 0.83 | 1.26 |
| 12-29 03:20 | +10 | ETH | UP | 0.68 | 0.82 | 1.15 |
| 12-29 03:20 | +5 | ETH | UP | 0.68 | 0.75 | 0.42 |
| 12-29 03:20 | +10 stop | SOL | UP | 0.60 | 0.71 | 0.78 |
| 12-29 03:20 | +20 | SOL | UP | 0.60 | 0.82 | 1.92 |
| 12-29 03:20 | +15 | SOL | UP | 0.60 | 0.75 | 1.19 |
| 12-29 03:20 | +10 | SOL | UP | 0.60 | 0.71 | 0.78 |
| 12-29 03:20 | +5 | SOL | UP | 0.61 | 0.71 | 0.69 |
| 12-29 03:20 | +10 stop | HYPE | UP | 0.58 | 0.72 | 1.07 |
| 12-29 03:20 | +20 | HYPE | UP | 0.58 | 0.78 | 1.69 |
| 12-29 03:20 | +15 | HYPE | UP | 0.57 | 0.72 | 1.17 |
| 12-29 03:20 | +10 | HYPE | UP | 0.57 | 0.67 | 0.66 |
| 12-29 03:20 | +5 | HYPE | UP | 0.57 | 0.64 | 0.35 |
| 12-29 01:03 | +10 stop | BNB | DOWN | 0.66 | 0.76 | 0.71 |
| 12-29 01:03 | +10 stop | ETH | DOWN | 0.54 | 0.67 | 0.96 |
| 12-29 01:03 | +10 stop | NEAR | DOWN | 0.56 | yes | -5.78 |
| 12-29 01:03 | +10 stop | ZEC | DOWN | 0.58 | yes | -5.98 |
| 12-29 01:02 | +5 | BNB | DOWN | 0.67 | 0.76 | 0.61 |
| 12-29 01:02 | +5 | HYPE | DOWN | 0.58 | yes | -5.98 |
| 12-29 01:02 | +5 | NEAR | DOWN | 0.61 | yes | -6.27 |
| 12-29 01:02 | +10 | BTC | DOWN | 0.67 | yes | -6.86 |

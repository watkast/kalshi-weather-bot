# Range-Scalp Bot

*Updated Mon Dec 28 01:44 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 104040 | 90794 | 13246 (270) | 6 | $-27786.27 | -4.2% |
| **+10¢** | 76893 | 61364 | 15529 (329) | 7 | $-26550.00 | -5.5% |
| **+15¢** | 64314 | 47633 | 16681 (413) | 7 | $-23685.48 | -5.9% |
| **+20¢** | 57226 | 39675 | 17551 (513) | 8 | $-21316.72 | -5.9% |
| **+10¢ (15¢ stop)** | 125198 | 124831 | 367 (219) | 0 | $-44442.90 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-28 01:44 | +10 stop | DOGE | UP | 0.10 | 0.60 | 4.80 |
| 12-28 01:41 | +10 stop | NEAR | DOWN | 0.69 | 0.50 | -2.19 |
| 12-28 01:40 | +10 stop | DOGE | DOWN | 0.71 | 0.82 | 0.84 |
| 12-28 01:39 | +5 | BTC | DOWN | 0.67 | 0.78 | 0.81 |
| 12-28 01:39 | +10 stop | NEAR | UP | 0.54 | 0.23 | -3.41 |
| 12-28 01:39 | +5 | NEAR | UP | 0.57 | 0.87 | 2.74 |
| 12-28 01:38 | +10 stop | ETH | DOWN | 0.59 | 0.74 | 1.19 |
| 12-28 01:38 | +10 stop | DOGE | DOWN | 0.49 | 0.65 | 1.26 |
| 12-28 01:38 | +10 stop | HYPE | DOWN | 0.58 | 0.71 | 0.97 |
| 12-28 01:38 | +10 stop | SOL | DOWN | 0.50 | 0.60 | 0.65 |
| 12-28 01:38 | +10 stop | XRP | DOWN | 0.61 | 0.75 | 1.11 |
| 12-28 01:38 | +15 | XRP | DOWN | 0.60 | 0.75 | 1.19 |
| 12-28 01:38 | +10 | XRP | DOWN | 0.60 | 0.75 | 1.19 |
| 12-28 01:38 | +5 | XRP | DOWN | 0.60 | 0.65 | 0.17 |
| 12-28 01:38 | +10 stop | ZEC | DOWN | 0.57 | 0.74 | 1.38 |
| 12-28 01:38 | +10 stop | BTC | DOWN | 0.71 | 0.82 | 0.84 |
| 12-28 01:38 | +10 stop | HYPE | UP | 0.38 | 0.55 | 1.35 |
| 12-28 01:38 | +10 stop | SOL | UP | 0.41 | 0.53 | 0.85 |
| 12-28 01:38 | +10 stop | ETH | UP | 0.54 | 0.37 | -2.05 |
| 12-28 01:37 | +5 | XRP | DOWN | 0.42 | 0.54 | 0.84 |
| 12-28 01:37 | +10 stop | NEAR | UP | 0.55 | 0.73 | 1.48 |
| 12-28 01:37 | +5 | NEAR | UP | 0.55 | 0.73 | 1.48 |
| 12-28 01:37 | +10 stop | XRP | DOWN | 0.55 | 0.31 | -2.73 |
| 12-28 01:37 | +5 | XRP | DOWN | 0.55 | 0.60 | 0.15 |
| 12-28 01:37 | +10 stop | ZEC | DOWN | 0.60 | 0.74 | 1.09 |
| 12-28 01:36 | +10 stop | BNB | DOWN | 0.70 | 0.82 | 0.94 |
| 12-28 01:36 | +10 stop | BTC | DOWN | 0.60 | 0.43 | -2.05 |
| 12-28 01:36 | +5 | BTC | DOWN | 0.60 | 0.67 | 0.37 |
| 12-28 01:36 | +10 stop | DOGE | UP | 0.59 | 0.72 | 0.98 |
| 12-28 01:36 | +10 stop | DOGE | DOWN | 0.45 | 0.68 | 1.96 |
| 12-28 01:34 | +10 stop | NEAR | UP | 0.53 | 0.38 | -1.85 |
| 12-28 01:34 | +10 stop | DOGE | DOWN | 0.57 | 0.71 | 1.07 |
| 12-28 01:34 | +10 stop | HYPE | UP | 0.59 | 0.42 | -2.05 |
| 12-28 01:33 | +5 | XRP | UP | 0.49 | 0.55 | 0.24 |
| 12-28 01:33 | +10 stop | NEAR | UP | 0.56 | 0.68 | 0.86 |
| 12-28 01:33 | +10 stop | BTC | DOWN | 0.59 | 0.77 | 1.50 |
| 12-28 01:33 | +5 | XRP | UP | 0.54 | 0.61 | 0.35 |
| 12-28 01:32 | +10 stop | XRP | UP | 0.53 | 0.25 | -3.12 |
| 12-28 01:32 | +10 | XRP | UP | 0.53 | 0.68 | 1.16 |
| 12-28 01:32 | +10 stop | ETH | UP | 0.50 | 0.30 | -2.33 |

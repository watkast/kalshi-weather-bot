# Range-Scalp Bot

*Updated Mon Nov 30 04:26 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 76236 | 66485 | 9751 (172) | 6 | $-20727.65 | -4.3% |
| **+10¢** | 56778 | 45392 | 11386 (219) | 6 | $-19344.50 | -5.4% |
| **+15¢** | 47549 | 35292 | 12257 (278) | 6 | $-17340.59 | -5.8% |
| **+20¢** | 42311 | 29413 | 12898 (347) | 6 | $-15682.23 | -5.9% |
| **+10¢ (15¢ stop)** | 92854 | 92630 | 224 (136) | 0 | $-34475.51 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 11-30 04:26 | +10 stop | NEAR | DOWN | 0.55 | 0.73 | 1.48 |
| 11-30 04:24 | +10 stop | NEAR | UP | 0.68 | 0.50 | -2.14 |
| 11-30 04:24 | +5 | NEAR | UP | 0.68 | open |  |
| 11-30 04:24 | +10 stop | SOL | DOWN | 0.63 | 0.76 | 0.98 |
| 11-30 04:22 | +10 stop | DOGE | DOWN | 0.64 | 0.81 | 1.42 |
| 11-30 04:22 | +10 stop | ETH | DOWN | 0.55 | 0.74 | 1.58 |
| 11-30 04:21 | +10 stop | XRP | DOWN | 0.62 | 0.73 | 0.79 |
| 11-30 04:20 | +10 stop | SOL | DOWN | 0.69 | 0.52 | -2.03 |
| 11-30 04:20 | +10 stop | NEAR | DOWN | 0.61 | 0.32 | -3.23 |
| 11-30 04:19 | +10 stop | SOL | UP | 0.49 | 0.34 | -1.84 |
| 11-30 04:19 | +20 | ZEC | DOWN | 0.69 | 0.89 | 1.78 |
| 11-30 04:19 | +15 | ZEC | DOWN | 0.69 | 0.84 | 1.25 |
| 11-30 04:19 | +5 | ZEC | DOWN | 0.69 | 0.76 | 0.42 |
| 11-30 04:19 | +5 | BTC | DOWN | 0.71 | 0.84 | 1.05 |
| 11-30 04:19 | +10 stop | DOGE | DOWN | 0.64 | 0.81 | 1.42 |
| 11-30 04:19 | +10 stop | HYPE | UP | 0.60 | 0.17 | -4.57 |
| 11-30 04:19 | +10 | HYPE | UP | 0.60 | open |  |
| 11-30 04:19 | +5 | HYPE | UP | 0.60 | open |  |
| 11-30 04:18 | +15 | ZEC | DOWN | 0.58 | 0.73 | 1.18 |
| 11-30 04:18 | +10 stop | DOGE | DOWN | 0.54 | 0.65 | 0.76 |
| 11-30 04:18 | +5 | BNB | DOWN | 0.70 | 0.76 | 0.32 |
| 11-30 04:18 | +10 stop | ETH | DOWN | 0.65 | 0.76 | 0.81 |
| 11-30 04:17 | +10 stop | BTC | DOWN | 0.63 | 0.84 | 1.83 |
| 11-30 04:17 | +20 | BTC | DOWN | 0.63 | 0.84 | 1.83 |
| 11-30 04:17 | +15 | BTC | DOWN | 0.63 | 0.84 | 1.83 |
| 11-30 04:17 | +10 | BTC | DOWN | 0.63 | 0.84 | 1.83 |
| 11-30 04:17 | +5 | BTC | DOWN | 0.63 | 0.69 | 0.28 |
| 11-30 04:17 | +10 stop | ZEC | DOWN | 0.64 | 0.76 | 0.90 |
| 11-30 04:17 | +10 | ZEC | DOWN | 0.64 | 0.76 | 0.90 |
| 11-30 04:17 | +5 | ZEC | DOWN | 0.64 | 0.73 | 0.59 |
| 11-30 04:17 | +10 stop | BNB | DOWN | 0.59 | 0.69 | 0.68 |
| 11-30 04:17 | +20 | BNB | DOWN | 0.59 | 0.79 | 1.71 |
| 11-30 04:17 | +15 | BNB | DOWN | 0.59 | 0.76 | 1.40 |
| 11-30 04:17 | +10 | BNB | DOWN | 0.59 | 0.69 | 0.68 |
| 11-30 04:17 | +5 | BNB | DOWN | 0.58 | 0.67 | 0.52 |
| 11-30 04:16 | +10 stop | NEAR | UP | 0.65 | 0.50 | -1.84 |
| 11-30 04:16 | +20 | NEAR | UP | 0.65 | open |  |
| 11-30 04:16 | +15 | NEAR | UP | 0.65 | open |  |
| 11-30 04:16 | +10 | NEAR | UP | 0.65 | open |  |
| 11-30 04:16 | +5 | NEAR | UP | 0.65 | 0.72 | 0.39 |

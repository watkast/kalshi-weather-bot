# Range-Scalp Bot

*Updated Mon Nov 30 05:28 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 76303 | 66538 | 9765 (172) | 0 | $-20791.91 | -4.3% |
| **+10¢** | 56826 | 45424 | 11402 (219) | 0 | $-19414.86 | -5.4% |
| **+15¢** | 47586 | 35313 | 12273 (279) | 0 | $-17402.26 | -5.8% |
| **+20¢** | 42344 | 29431 | 12913 (348) | 0 | $-15734.66 | -5.9% |
| **+10¢ (15¢ stop)** | 92929 | 92705 | 224 (136) | 0 | $-34498.63 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 11-30 05:25 | +10 stop | NEAR | DOWN | 0.67 | 0.82 | 1.23 |
| 11-30 05:25 | +15 | NEAR | DOWN | 0.68 | 0.88 | 1.76 |
| 11-30 05:25 | +10 | NEAR | DOWN | 0.67 | 0.82 | 1.23 |
| 11-30 05:25 | +5 | NEAR | DOWN | 0.67 | 0.75 | 0.50 |
| 11-30 05:23 | +10 | XRP | DOWN | 0.71 | 0.82 | 0.84 |
| 11-30 05:23 | +5 | NEAR | DOWN | 0.70 | 0.76 | 0.32 |
| 11-30 05:22 | +10 stop | HYPE | DOWN | 0.64 | 0.83 | 1.63 |
| 11-30 05:22 | +15 | HYPE | DOWN | 0.64 | 0.83 | 1.63 |
| 11-30 05:22 | +10 | HYPE | DOWN | 0.64 | 0.83 | 1.63 |
| 11-30 05:22 | +5 | HYPE | DOWN | 0.64 | 0.70 | 0.28 |
| 11-30 05:22 | +5 | NEAR | DOWN | 0.58 | 0.67 | 0.56 |
| 11-30 05:21 | +5 | NEAR | DOWN | 0.58 | 0.63 | 0.15 |
| 11-30 05:21 | +10 stop | NEAR | DOWN | 0.61 | 0.73 | 0.89 |
| 11-30 05:21 | +10 | NEAR | DOWN | 0.61 | 0.73 | 0.89 |
| 11-30 05:21 | +5 | NEAR | DOWN | 0.61 | 0.66 | 0.17 |
| 11-30 05:20 | +10 stop | HYPE | DOWN | 0.63 | 0.74 | 0.79 |
| 11-30 05:20 | +10 | HYPE | DOWN | 0.63 | 0.74 | 0.79 |
| 11-30 05:20 | +5 | HYPE | DOWN | 0.63 | 0.68 | 0.17 |
| 11-30 05:20 | +10 | XRP | DOWN | 0.52 | 0.68 | 1.26 |
| 11-30 05:20 | +5 | XRP | DOWN | 0.64 | 0.69 | 0.18 |
| 11-30 05:20 | +10 stop | XRP | DOWN | 0.63 | 0.77 | 1.10 |
| 11-30 05:18 | +10 stop | NEAR | DOWN | 0.58 | 0.72 | 1.07 |
| 11-30 05:16 | +10 stop | DOGE | DOWN | 0.63 | 0.74 | 0.79 |
| 11-30 05:16 | +20 | DOGE | DOWN | 0.63 | 0.85 | 1.94 |
| 11-30 05:16 | +15 | DOGE | DOWN | 0.63 | 0.85 | 1.94 |
| 11-30 05:16 | +10 | DOGE | DOWN | 0.63 | 0.74 | 0.79 |
| 11-30 05:16 | +5 | DOGE | DOWN | 0.63 | 0.72 | 0.58 |
| 11-30 05:16 | +10 stop | ETH | DOWN | 0.65 | 0.76 | 0.81 |
| 11-30 05:16 | +20 | ETH | DOWN | 0.65 | 0.87 | 1.96 |
| 11-30 05:16 | +15 | ETH | DOWN | 0.64 | 0.81 | 1.42 |
| 11-30 05:16 | +10 | ETH | DOWN | 0.64 | 0.74 | 0.69 |
| 11-30 05:16 | +5 | ETH | DOWN | 0.64 | 0.74 | 0.69 |
| 11-30 05:16 | +10 stop | HYPE | DOWN | 0.55 | 0.67 | 0.86 |
| 11-30 05:16 | +20 | HYPE | DOWN | 0.55 | 0.83 | 2.52 |
| 11-30 05:16 | +15 | HYPE | DOWN | 0.55 | 0.74 | 1.58 |
| 11-30 05:16 | +10 | HYPE | DOWN | 0.55 | 0.67 | 0.86 |
| 11-30 05:16 | +5 | HYPE | DOWN | 0.55 | 0.67 | 0.86 |
| 11-30 05:16 | +10 stop | BTC | DOWN | 0.63 | 0.77 | 1.10 |
| 11-30 05:16 | +20 | BTC | DOWN | 0.63 | 0.84 | 1.83 |
| 11-30 05:16 | +15 | BTC | DOWN | 0.63 | 0.80 | 1.41 |

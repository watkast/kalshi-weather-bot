# Range-Scalp Bot

*Updated Mon Nov 30 13:55 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 76504 | 66711 | 9793 (172) | 1 | $-20862.38 | -4.3% |
| **+10¢** | 56966 | 45529 | 11437 (219) | 1 | $-19517.92 | -5.5% |
| **+15¢** | 47707 | 35398 | 12309 (279) | 1 | $-17502.51 | -5.8% |
| **+20¢** | 42452 | 29502 | 12950 (348) | 1 | $-15828.99 | -5.9% |
| **+10¢ (15¢ stop)** | 93170 | 92941 | 229 (138) | 1 | $-34587.96 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 11-30 13:54 | +5 | DOGE | DOWN | 0.58 | open |  |
| 11-30 13:54 | +10 stop | DOGE | DOWN | 0.53 | open |  |
| 11-30 13:54 | +5 | DOGE | DOWN | 0.51 | 0.57 | 0.24 |
| 11-30 13:53 | +5 | DOGE | UP | 0.57 | 0.63 | 0.25 |
| 11-30 13:52 | +5 | BNB | DOWN | 0.62 | 0.76 | 1.10 |
| 11-30 13:52 | +10 stop | DOGE | UP | 0.70 | 0.55 | -1.83 |
| 11-30 13:52 | +10 stop | BTC | UP | 0.60 | 0.41 | -2.24 |
| 11-30 13:52 | +5 | BNB | DOWN | 0.52 | 0.63 | 0.75 |
| 11-30 13:51 | +10 stop | BNB | DOWN | 0.62 | 0.76 | 1.10 |
| 11-30 13:51 | +10 | BNB | DOWN | 0.62 | 0.76 | 1.10 |
| 11-30 13:51 | +5 | BNB | DOWN | 0.62 | 0.67 | 0.17 |
| 11-30 13:51 | +10 stop | ETH | DOWN | 0.67 | 0.51 | -1.94 |
| 11-30 13:51 | +10 | ETH | DOWN | 0.68 | 0.79 | 0.82 |
| 11-30 13:51 | +5 | ETH | DOWN | 0.68 | 0.79 | 0.82 |
| 11-30 13:51 | +20 | DOGE | DOWN | 0.60 | open |  |
| 11-30 13:51 | +15 | DOGE | DOWN | 0.60 | open |  |
| 11-30 13:50 | +10 stop | BTC | DOWN | 0.64 | 0.43 | -2.45 |
| 11-30 13:50 | +10 stop | DOGE | DOWN | 0.70 | 0.51 | -2.23 |
| 11-30 13:50 | +10 | DOGE | DOWN | 0.70 | open |  |
| 11-30 13:49 | +10 stop | ETH | UP | 0.57 | 0.29 | -3.13 |
| 11-30 13:49 | +5 | DOGE | UP | 0.68 | 0.74 | 0.30 |
| 11-30 13:49 | +10 stop | BNB | UP | 0.58 | 0.32 | -2.94 |
| 11-30 13:49 | +10 stop | BTC | UP | 0.61 | 0.37 | -2.74 |
| 11-30 13:48 | +10 stop | DOGE | UP | 0.70 | 0.39 | -3.42 |
| 11-30 13:48 | +5 | HYPE | DOWN | 0.57 | 0.73 | 1.28 |
| 11-30 13:47 | +10 stop | NEAR | DOWN | 0.65 | 0.75 | 0.70 |
| 11-30 13:47 | +10 | NEAR | DOWN | 0.65 | 0.75 | 0.70 |
| 11-30 13:47 | +5 | NEAR | DOWN | 0.65 | 0.75 | 0.70 |
| 11-30 13:47 | +5 | HYPE | DOWN | 0.54 | 0.61 | 0.35 |
| 11-30 13:47 | +5 | DOGE | UP | 0.62 | 0.68 | 0.28 |
| 11-30 13:47 | +5 | HYPE | DOWN | 0.55 | 0.61 | 0.25 |
| 11-30 13:47 | +10 stop | DOGE | DOWN | 0.50 | 0.35 | -1.84 |
| 11-30 13:47 | +20 | DOGE | DOWN | 0.50 | 0.72 | 1.87 |
| 11-30 13:47 | +15 | DOGE | DOWN | 0.50 | 0.69 | 1.57 |
| 11-30 13:47 | +10 | DOGE | DOWN | 0.50 | 0.60 | 0.65 |
| 11-30 13:47 | +5 | DOGE | DOWN | 0.50 | 0.55 | 0.14 |
| 11-30 13:46 | +5 | NEAR | DOWN | 0.67 | 0.72 | 0.19 |
| 11-30 13:46 | +10 stop | SOL | DOWN | 0.60 | 0.82 | 1.92 |
| 11-30 13:46 | +20 | SOL | DOWN | 0.60 | 0.82 | 1.92 |
| 11-30 13:46 | +15 | SOL | DOWN | 0.60 | 0.82 | 1.92 |

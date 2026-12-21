# Range-Scalp Bot

*Updated Mon Dec 21 04:44 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 94313 | 82270 | 12043 (246) | 2 | $-25301.61 | -4.3% |
| **+10¢** | 69886 | 55794 | 14092 (303) | 1 | $-23945.85 | -5.5% |
| **+15¢** | 58479 | 43323 | 15156 (385) | 2 | $-21451.82 | -5.8% |
| **+20¢** | 52017 | 36084 | 15933 (470) | 3 | $-19299.02 | -5.9% |
| **+10¢ (15¢ stop)** | 113958 | 113630 | 328 (198) | 0 | $-41290.74 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-21 04:44 | +10 stop | HYPE | UP | 0.46 | 0.64 | 1.47 |
| 12-21 04:44 | +20 | HYPE | UP | 0.46 | open |  |
| 12-21 04:44 | +15 | HYPE | UP | 0.46 | 0.64 | 1.47 |
| 12-21 04:44 | +10 | HYPE | UP | 0.46 | 0.64 | 1.46 |
| 12-21 04:43 | +5 | BTC | UP | 0.55 | 0.81 | 2.31 |
| 12-21 04:43 | +10 stop | BTC | UP | 0.53 | 0.69 | 1.27 |
| 12-21 04:39 | +10 | HYPE | DOWN | 0.70 | 0.84 | 1.15 |
| 12-21 04:38 | +10 stop | HYPE | DOWN | 0.68 | 0.84 | 1.34 |
| 12-21 04:36 | +10 stop | SOL | DOWN | 0.68 | 0.80 | 0.92 |
| 12-21 04:36 | +10 stop | HYPE | UP | 0.69 | 0.52 | -1.99 |
| 12-21 04:36 | +5 | HYPE | UP | 0.69 | open |  |
| 12-21 04:35 | +10 stop | SOL | UP | 0.61 | 0.39 | -2.54 |
| 12-21 04:35 | +10 | SOL | UP | 0.61 | open |  |
| 12-21 04:35 | +5 | SOL | UP | 0.61 | open |  |
| 12-21 04:35 | +10 stop | XRP | DOWN | 0.67 | 0.80 | 1.02 |
| 12-21 04:35 | +10 | XRP | DOWN | 0.67 | 0.80 | 1.02 |
| 12-21 04:35 | +5 | XRP | DOWN | 0.67 | 0.76 | 0.61 |
| 12-21 04:33 | +5 | BNB | DOWN | 0.59 | 0.64 | 0.19 |
| 12-21 04:33 | +5 | HYPE | UP | 0.62 | 0.73 | 0.79 |
| 12-21 04:33 | +10 stop | NEAR | DOWN | 0.62 | 0.76 | 1.10 |
| 12-21 04:33 | +10 | NEAR | DOWN | 0.62 | 0.76 | 1.10 |
| 12-21 04:33 | +5 | NEAR | DOWN | 0.62 | 0.69 | 0.38 |
| 12-21 04:33 | +10 stop | BTC | DOWN | 0.56 | 0.71 | 1.17 |
| 12-21 04:33 | +5 | DOGE | DOWN | 0.64 | 0.69 | 0.18 |
| 12-21 04:33 | +5 | BNB | DOWN | 0.53 | 0.59 | 0.25 |
| 12-21 04:32 | +10 stop | ETH | DOWN | 0.62 | 0.72 | 0.68 |
| 12-21 04:32 | +20 | ETH | DOWN | 0.62 | 0.83 | 1.83 |
| 12-21 04:32 | +15 | ETH | DOWN | 0.62 | 0.78 | 1.30 |
| 12-21 04:32 | +10 | ETH | DOWN | 0.62 | 0.72 | 0.68 |
| 12-21 04:32 | +5 | ETH | DOWN | 0.62 | 0.70 | 0.48 |
| 12-21 04:32 | +5 | SOL | UP | 0.60 | 0.66 | 0.27 |
| 12-21 04:32 | +10 stop | BTC | UP | 0.53 | 0.35 | -2.14 |
| 12-21 04:32 | +20 | BTC | UP | 0.53 | 0.81 | 2.51 |
| 12-21 04:32 | +15 | BTC | UP | 0.53 | 0.69 | 1.27 |
| 12-21 04:32 | +10 | BTC | UP | 0.53 | 0.69 | 1.27 |
| 12-21 04:32 | +5 | BTC | UP | 0.53 | 0.58 | 0.14 |
| 12-21 04:31 | +10 stop | HYPE | DOWN | 0.52 | 0.26 | -2.92 |
| 12-21 04:31 | +20 | HYPE | DOWN | 0.52 | 0.84 | 2.92 |
| 12-21 04:31 | +15 | HYPE | DOWN | 0.52 | 0.69 | 1.37 |
| 12-21 04:31 | +10 | HYPE | DOWN | 0.52 | 0.63 | 0.75 |

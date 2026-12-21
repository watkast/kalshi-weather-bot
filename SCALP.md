# Range-Scalp Bot

*Updated Mon Dec 21 02:42 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 94164 | 82137 | 12027 (246) | 1 | $-25271.73 | -4.3% |
| **+10¢** | 69780 | 55705 | 14075 (303) | 1 | $-23929.63 | -5.5% |
| **+15¢** | 58395 | 43257 | 15138 (385) | 1 | $-21445.10 | -5.9% |
| **+20¢** | 51939 | 36026 | 15913 (470) | 1 | $-19296.52 | -5.9% |
| **+10¢ (15¢ stop)** | 113786 | 113458 | 328 (198) | 0 | $-41219.63 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-21 02:40 | +10 stop | NEAR | DOWN | 0.60 | 0.71 | 0.82 |
| 12-21 02:38 | +10 stop | NEAR | DOWN | 0.65 | 0.49 | -1.94 |
| 12-21 02:38 | +5 | NEAR | DOWN | 0.67 | 0.84 | 1.44 |
| 12-21 02:35 | +10 stop | SOL | DOWN | 0.69 | 0.82 | 1.04 |
| 12-21 02:34 | +10 stop | NEAR | UP | 0.46 | 0.31 | -1.83 |
| 12-21 02:34 | +5 | BNB | DOWN | 0.68 | 0.74 | 0.30 |
| 12-21 02:33 | +5 | DOGE | DOWN | 0.68 | 0.82 | 1.17 |
| 12-21 02:33 | +10 stop | ETH | DOWN | 0.60 | 0.77 | 1.40 |
| 12-21 02:33 | +20 | ETH | DOWN | 0.60 | 0.80 | 1.71 |
| 12-21 02:33 | +15 | ETH | DOWN | 0.60 | 0.77 | 1.40 |
| 12-21 02:33 | +10 | ETH | DOWN | 0.60 | 0.77 | 1.40 |
| 12-21 02:33 | +5 | ETH | DOWN | 0.60 | 0.77 | 1.40 |
| 12-21 02:33 | +10 stop | HYPE | DOWN | 0.63 | 0.75 | 0.89 |
| 12-21 02:33 | +5 | XRP | DOWN | 0.70 | 0.77 | 0.42 |
| 12-21 02:32 | +5 | SOL | UP | 0.57 | open |  |
| 12-21 02:32 | +10 stop | HYPE | DOWN | 0.70 | 0.55 | -1.83 |
| 12-21 02:32 | +20 | HYPE | DOWN | 0.70 | 0.91 | 1.89 |
| 12-21 02:32 | +15 | HYPE | DOWN | 0.70 | 0.86 | 1.36 |
| 12-21 02:32 | +10 | HYPE | DOWN | 0.70 | 0.81 | 0.84 |
| 12-21 02:32 | +5 | HYPE | DOWN | 0.70 | 0.75 | 0.21 |
| 12-21 02:31 | +5 | SOL | DOWN | 0.49 | 0.56 | 0.34 |
| 12-21 02:31 | +10 stop | DOGE | DOWN | 0.66 | 0.82 | 1.33 |
| 12-21 02:31 | +20 | DOGE | DOWN | 0.65 | 0.85 | 1.79 |
| 12-21 02:31 | +15 | DOGE | DOWN | 0.64 | 0.82 | 1.53 |
| 12-21 02:31 | +10 | DOGE | DOWN | 0.63 | 0.82 | 1.62 |
| 12-21 02:31 | +5 | DOGE | DOWN | 0.63 | 0.69 | 0.28 |
| 12-21 02:31 | +10 stop | NEAR | DOWN | 0.60 | 0.40 | -2.31 |
| 12-21 02:31 | +20 | NEAR | DOWN | 0.60 | 0.84 | 2.16 |
| 12-21 02:31 | +15 | NEAR | DOWN | 0.60 | 0.84 | 2.16 |
| 12-21 02:31 | +10 | NEAR | DOWN | 0.60 | 0.71 | 0.81 |
| 12-21 02:31 | +5 | NEAR | DOWN | 0.60 | 0.66 | 0.30 |
| 12-21 02:31 | +10 stop | SOL | UP | 0.52 | 0.35 | -2.04 |
| 12-21 02:31 | +20 | SOL | UP | 0.52 | open |  |
| 12-21 02:31 | +15 | SOL | UP | 0.52 | open |  |
| 12-21 02:31 | +10 | SOL | UP | 0.52 | open |  |
| 12-21 02:31 | +5 | SOL | UP | 0.52 | 0.58 | 0.24 |
| 12-21 02:31 | +10 stop | BNB | DOWN | 0.66 | 0.81 | 1.23 |
| 12-21 02:31 | +20 | BNB | DOWN | 0.66 | 0.86 | 1.75 |
| 12-21 02:31 | +15 | BNB | DOWN | 0.66 | 0.81 | 1.23 |
| 12-21 02:31 | +10 | BNB | DOWN | 0.66 | 0.81 | 1.19 |

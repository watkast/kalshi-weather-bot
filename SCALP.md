# Range-Scalp Bot

*Updated Sat Dec 26 03:58 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 101010 | 88149 | 12861 (263) | 5 | $-26912.62 | -4.2% |
| **+10¢** | 74695 | 59623 | 15072 (321) | 5 | $-25674.38 | -5.5% |
| **+15¢** | 62494 | 46297 | 16197 (405) | 5 | $-22927.89 | -5.9% |
| **+20¢** | 55584 | 38531 | 17053 (504) | 5 | $-20707.17 | -5.9% |
| **+10¢ (15¢ stop)** | 121613 | 121253 | 360 (214) | 0 | $-43405.24 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-26 03:48 | +10 stop | HYPE | DOWN | 0.62 | 0.72 | 0.68 |
| 12-26 03:48 | +10 | HYPE | DOWN | 0.62 | 0.72 | 0.68 |
| 12-26 03:48 | +10 stop | SOL | DOWN | 0.62 | 0.72 | 0.68 |
| 12-26 03:48 | +20 | SOL | DOWN | 0.62 | 0.83 | 1.83 |
| 12-26 03:48 | +15 | SOL | DOWN | 0.62 | 0.83 | 1.83 |
| 12-26 03:48 | +10 | SOL | DOWN | 0.62 | 0.72 | 0.68 |
| 12-26 03:48 | +5 | SOL | DOWN | 0.62 | 0.72 | 0.68 |
| 12-26 03:48 | +10 stop | ETH | DOWN | 0.65 | 0.82 | 1.43 |
| 12-26 03:48 | +5 | HYPE | DOWN | 0.64 | 0.70 | 0.28 |
| 12-26 03:47 | +10 stop | NEAR | DOWN | 0.70 | 0.81 | 0.80 |
| 12-26 03:47 | +20 | NEAR | DOWN | 0.70 | 0.91 | 1.85 |
| 12-26 03:47 | +15 | NEAR | DOWN | 0.70 | 0.87 | 1.46 |
| 12-26 03:47 | +10 | NEAR | DOWN | 0.70 | 0.81 | 0.84 |
| 12-26 03:47 | +5 | NEAR | DOWN | 0.70 | 0.81 | 0.84 |
| 12-26 03:47 | +10 stop | DOGE | DOWN | 0.64 | 0.80 | 1.31 |
| 12-26 03:47 | +20 | DOGE | DOWN | 0.64 | 0.91 | 2.50 |
| 12-26 03:47 | +15 | DOGE | DOWN | 0.64 | 0.80 | 1.31 |
| 12-26 03:47 | +10 | DOGE | DOWN | 0.64 | 0.80 | 1.31 |
| 12-26 03:47 | +5 | DOGE | DOWN | 0.64 | 0.80 | 1.31 |
| 12-26 03:47 | +10 stop | HYPE | DOWN | 0.56 | 0.68 | 0.86 |
| 12-26 03:47 | +20 | HYPE | DOWN | 0.56 | 0.84 | 2.52 |
| 12-26 03:47 | +15 | HYPE | DOWN | 0.56 | 0.72 | 1.27 |
| 12-26 03:47 | +10 | HYPE | DOWN | 0.56 | 0.68 | 0.86 |
| 12-26 03:47 | +5 | HYPE | DOWN | 0.56 | 0.62 | 0.25 |
| 12-26 03:46 | +10 stop | BNB | UP | 0.61 | 0.28 | -3.62 |
| 12-26 03:46 | +20 | BNB | UP | 0.61 | open |  |
| 12-26 03:46 | +15 | BNB | UP | 0.61 | open |  |
| 12-26 03:46 | +10 | BNB | UP | 0.61 | open |  |
| 12-26 03:46 | +5 | BNB | UP | 0.61 | open |  |
| 12-26 03:46 | +10 stop | BTC | UP | 0.64 | 0.49 | -1.85 |
| 12-26 03:46 | +20 | BTC | UP | 0.64 | open |  |
| 12-26 03:46 | +15 | BTC | UP | 0.64 | open |  |
| 12-26 03:46 | +10 | BTC | UP | 0.64 | open |  |
| 12-26 03:46 | +5 | BTC | UP | 0.64 | open |  |
| 12-26 03:46 | +10 stop | ETH | UP | 0.58 | 0.40 | -2.15 |
| 12-26 03:46 | +20 | ETH | UP | 0.58 | open |  |
| 12-26 03:46 | +15 | ETH | UP | 0.58 | open |  |
| 12-26 03:46 | +10 | ETH | UP | 0.58 | open |  |
| 12-26 03:46 | +5 | ETH | UP | 0.58 | open |  |
| 12-26 03:46 | +10 stop | XRP | UP | 0.56 | 0.39 | -2.05 |

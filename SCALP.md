# Range-Scalp Bot

*Updated Sat Dec 19 07:59 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 91286 | 79641 | 11645 (235) | 2 | $-24448.78 | -4.3% |
| **+10¢** | 67683 | 54061 | 13622 (292) | 3 | $-22987.68 | -5.4% |
| **+15¢** | 56661 | 41997 | 14664 (373) | 3 | $-20648.79 | -5.8% |
| **+20¢** | 50409 | 34997 | 15412 (457) | 3 | $-18492.94 | -5.9% |
| **+10¢ (15¢ stop)** | 110371 | 110061 | 310 (188) | 0 | $-39996.35 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-19 07:57 | +5 | NEAR | DOWN | 0.68 | 0.92 | 2.18 |
| 12-19 07:56 | +10 stop | ZEC | UP | 0.68 | 0.83 | 1.24 |
| 12-19 07:56 | +10 stop | NEAR | DOWN | 0.59 | 0.69 | 0.68 |
| 12-19 07:56 | +5 | NEAR | DOWN | 0.57 | 0.63 | 0.27 |
| 12-19 07:55 | +10 stop | SOL | DOWN | 0.68 | 0.92 | 2.17 |
| 12-19 07:55 | +10 stop | NEAR | UP | 0.69 | 0.54 | -1.83 |
| 12-19 07:55 | +20 | NEAR | UP | 0.70 | open |  |
| 12-19 07:55 | +15 | NEAR | UP | 0.70 | open |  |
| 12-19 07:55 | +10 | NEAR | UP | 0.70 | open |  |
| 12-19 07:55 | +5 | NEAR | UP | 0.70 | 0.79 | 0.63 |
| 12-19 07:54 | +10 stop | SOL | UP | 0.57 | 0.41 | -1.95 |
| 12-19 07:50 | +5 | NEAR | UP | 0.60 | 0.79 | 1.61 |
| 12-19 07:50 | +10 stop | SOL | UP | 0.66 | 0.82 | 1.33 |
| 12-19 07:50 | +10 stop | NEAR | UP | 0.61 | 0.79 | 1.51 |
| 12-19 07:49 | +10 stop | ZEC | UP | 0.63 | 0.84 | 1.83 |
| 12-19 07:48 | +5 | ETH | UP | 0.67 | 0.73 | 0.30 |
| 12-19 07:48 | +10 stop | NEAR | DOWN | 0.55 | 0.65 | 0.66 |
| 12-19 07:48 | +10 stop | SOL | DOWN | 0.46 | 0.56 | 0.64 |
| 12-19 07:48 | +10 stop | ETH | UP | 0.58 | 0.69 | 0.77 |
| 12-19 07:48 | +20 | ETH | UP | 0.59 | 0.96 | 3.55 |
| 12-19 07:48 | +15 | ETH | UP | 0.59 | 0.74 | 1.22 |
| 12-19 07:48 | +10 | ETH | UP | 0.59 | 0.69 | 0.71 |
| 12-19 07:48 | +5 | ETH | UP | 0.59 | 0.67 | 0.50 |
| 12-19 07:48 | +10 stop | ZEC | UP | 0.48 | 0.62 | 1.05 |
| 12-19 07:48 | +10 stop | DOGE | UP | 0.67 | 0.78 | 0.81 |
| 12-19 07:48 | +10 | DOGE | UP | 0.67 | 0.78 | 0.81 |
| 12-19 07:48 | +10 stop | HYPE | UP | 0.49 | 0.59 | 0.65 |
| 12-19 07:47 | +10 stop | BTC | UP | 0.62 | 0.72 | 0.68 |
| 12-19 07:47 | +20 | BTC | UP | 0.62 | 0.82 | 1.72 |
| 12-19 07:47 | +15 | BTC | UP | 0.62 | 0.79 | 1.41 |
| 12-19 07:47 | +10 | BTC | UP | 0.62 | 0.72 | 0.68 |
| 12-19 07:47 | +5 | BTC | UP | 0.62 | 0.67 | 0.17 |
| 12-19 07:47 | +5 | DOGE | UP | 0.69 | 0.75 | 0.31 |
| 12-19 07:47 | +10 stop | BNB | UP | 0.68 | 0.83 | 1.24 |
| 12-19 07:47 | +20 | BNB | UP | 0.68 | 0.92 | 2.15 |
| 12-19 07:47 | +15 | BNB | UP | 0.68 | 0.83 | 1.24 |
| 12-19 07:47 | +10 | BNB | UP | 0.68 | 0.83 | 1.24 |
| 12-19 07:47 | +5 | BNB | UP | 0.68 | 0.75 | 0.40 |
| 12-19 07:46 | +10 stop | DOGE | UP | 0.58 | 0.68 | 0.66 |
| 12-19 07:46 | +20 | DOGE | UP | 0.58 | 0.78 | 1.69 |

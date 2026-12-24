# Range-Scalp Bot

*Updated Thu Dec 24 14:45 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 98865 | 86257 | 12608 (253) | 1 | $-26547.14 | -4.3% |
| **+10¢** | 73157 | 58389 | 14768 (309) | 3 | $-25255.30 | -5.5% |
| **+15¢** | 61240 | 45367 | 15873 (393) | 3 | $-22551.96 | -5.9% |
| **+20¢** | 54454 | 37754 | 16700 (487) | 5 | $-20358.50 | -6.0% |
| **+10¢ (15¢ stop)** | 119194 | 118851 | 343 (203) | 0 | $-42829.21 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-24 14:43 | +10 stop | SOL | UP | 0.29 | 0.68 | 3.59 |
| 12-24 14:42 | +10 stop | ZEC | UP | 0.68 | 0.81 | 1.03 |
| 12-24 14:42 | +10 | ZEC | UP | 0.65 | 0.75 | 0.70 |
| 12-24 14:42 | +5 | ZEC | UP | 0.63 | 0.75 | 0.89 |
| 12-24 14:42 | +10 stop | ZEC | DOWN | 0.44 | 0.65 | 1.76 |
| 12-24 14:42 | +10 | ZEC | DOWN | 0.43 | 0.65 | 1.86 |
| 12-24 14:42 | +5 | ZEC | DOWN | 0.43 | 0.65 | 1.86 |
| 12-24 14:41 | +5 | ETH | DOWN | 0.63 | 0.72 | 0.58 |
| 12-24 14:40 | +10 stop | SOL | DOWN | 0.62 | 0.45 | -2.01 |
| 12-24 14:40 | +20 | SOL | DOWN | 0.62 | open |  |
| 12-24 14:40 | +15 | SOL | DOWN | 0.58 | 0.79 | 1.76 |
| 12-24 14:40 | +10 | SOL | DOWN | 0.58 | 0.79 | 1.76 |
| 12-24 14:40 | +5 | SOL | DOWN | 0.57 | 0.79 | 1.90 |
| 12-24 14:40 | +5 | ETH | DOWN | 0.56 | 0.63 | 0.39 |
| 12-24 14:40 | +10 stop | ZEC | DOWN | 0.52 | 0.62 | 0.65 |
| 12-24 14:40 | +20 | ZEC | DOWN | 0.52 | open |  |
| 12-24 14:40 | +15 | ZEC | DOWN | 0.52 | open |  |
| 12-24 14:40 | +10 | ZEC | DOWN | 0.52 | 0.62 | 0.65 |
| 12-24 14:40 | +5 | ZEC | DOWN | 0.52 | 0.62 | 0.65 |
| 12-24 14:40 | +5 | BTC | DOWN | 0.45 | 0.58 | 0.94 |
| 12-24 14:38 | +10 stop | BTC | DOWN | 0.59 | 0.40 | -2.24 |
| 12-24 14:38 | +5 | BTC | DOWN | 0.58 | 0.63 | 0.15 |
| 12-24 14:38 | +10 stop | ETH | DOWN | 0.68 | 0.49 | -2.24 |
| 12-24 14:38 | +15 | ETH | DOWN | 0.68 | 0.98 | 2.81 |
| 12-24 14:38 | +10 | ETH | DOWN | 0.68 | 0.98 | 2.81 |
| 12-24 14:38 | +5 | ETH | DOWN | 0.68 | 0.73 | 0.20 |
| 12-24 14:37 | +5 | DOGE | DOWN | 0.65 | 0.77 | 0.91 |
| 12-24 14:37 | +5 | SOL | DOWN | 0.59 | 0.74 | 1.19 |
| 12-24 14:36 | +5 | DOGE | DOWN | 0.61 | 0.66 | 0.17 |
| 12-24 14:36 | +10 stop | DOGE | DOWN | 0.58 | 0.77 | 1.59 |
| 12-24 14:36 | +20 | DOGE | DOWN | 0.58 | 0.78 | 1.69 |
| 12-24 14:36 | +15 | DOGE | DOWN | 0.58 | 0.77 | 1.59 |
| 12-24 14:36 | +10 | DOGE | DOWN | 0.58 | 0.77 | 1.59 |
| 12-24 14:36 | +5 | DOGE | DOWN | 0.57 | 0.64 | 0.35 |
| 12-24 14:36 | +5 | ZEC | DOWN | 0.54 | 0.64 | 0.65 |
| 12-24 14:36 | +10 stop | BNB | DOWN | 0.66 | 0.80 | 1.12 |
| 12-24 14:36 | +10 | BNB | DOWN | 0.66 | 0.80 | 1.12 |
| 12-24 14:36 | +5 | BNB | DOWN | 0.66 | 0.80 | 1.12 |
| 12-24 14:36 | +10 stop | BTC | DOWN | 0.54 | 0.39 | -1.85 |
| 12-24 14:36 | +20 | BTC | DOWN | 0.56 | open |  |

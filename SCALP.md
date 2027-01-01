# Range-Scalp Bot

*Updated Fri Jan 01 21:27 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 109905 | 95893 | 14012 (291) | 2 | $-29445.88 | -4.3% |
| **+10¢** | 81258 | 64836 | 16422 (362) | 2 | $-28003.40 | -5.5% |
| **+15¢** | 67937 | 50278 | 17659 (457) | 2 | $-25146.55 | -5.9% |
| **+20¢** | 60453 | 41893 | 18560 (560) | 3 | $-22477.83 | -5.9% |
| **+10¢ (15¢ stop)** | 132068 | 131672 | 396 (239) | 0 | $-46417.94 | -5.6% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 01-01 21:16 | +5 | DOGE | DOWN | 0.68 | 0.73 | 0.20 |
| 01-01 21:16 | +10 stop | ETH | DOWN | 0.64 | 0.77 | 1.00 |
| 01-01 21:16 | +10 stop | NEAR | DOWN | 0.59 | 0.69 | 0.68 |
| 01-01 21:16 | +10 | NEAR | DOWN | 0.59 | 0.69 | 0.68 |
| 01-01 21:16 | +5 | NEAR | DOWN | 0.59 | 0.64 | 0.16 |
| 01-01 21:16 | +10 stop | BNB | DOWN | 0.63 | 0.75 | 0.89 |
| 01-01 21:16 | +20 | BNB | DOWN | 0.63 | 0.93 | 2.82 |
| 01-01 21:16 | +15 | BNB | DOWN | 0.63 | 0.93 | 2.82 |
| 01-01 21:16 | +10 | BNB | DOWN | 0.63 | 0.75 | 0.89 |
| 01-01 21:16 | +5 | BNB | DOWN | 0.63 | 0.69 | 0.28 |
| 01-01 21:16 | +10 stop | BTC | DOWN | 0.61 | 0.74 | 0.99 |
| 01-01 21:16 | +20 | BTC | DOWN | 0.62 | 0.94 | 2.97 |
| 01-01 21:16 | +15 | BTC | DOWN | 0.63 | 0.94 | 2.87 |
| 01-01 21:16 | +10 | BTC | DOWN | 0.63 | 0.74 | 0.79 |
| 01-01 21:16 | +5 | BTC | DOWN | 0.63 | 0.74 | 0.79 |
| 01-01 21:16 | +10 stop | XRP | DOWN | 0.66 | 0.78 | 0.91 |
| 01-01 21:16 | +20 | XRP | DOWN | 0.66 | 0.87 | 1.86 |
| 01-01 21:16 | +15 | XRP | DOWN | 0.66 | 0.87 | 1.86 |
| 01-01 21:16 | +10 | XRP | DOWN | 0.66 | 0.78 | 0.91 |
| 01-01 21:16 | +5 | XRP | DOWN | 0.66 | 0.71 | 0.19 |
| 01-01 21:16 | +10 stop | ZEC | DOWN | 0.61 | 0.72 | 0.78 |
| 01-01 21:16 | +15 | ZEC | DOWN | 0.61 | 0.80 | 1.61 |
| 01-01 21:16 | +10 | ZEC | DOWN | 0.61 | 0.72 | 0.78 |
| 01-01 21:16 | +5 | ZEC | DOWN | 0.61 | 0.72 | 0.78 |
| 01-01 21:16 | +10 stop | SOL | DOWN | 0.66 | 0.93 | 2.46 |
| 01-01 21:16 | +20 | SOL | DOWN | 0.64 | 0.93 | 2.65 |
| 01-01 21:16 | +15 | SOL | DOWN | 0.64 | 0.93 | 2.65 |
| 01-01 21:16 | +10 | SOL | DOWN | 0.64 | 0.93 | 2.65 |
| 01-01 21:16 | +5 | SOL | DOWN | 0.64 | 0.69 | 0.18 |
| 01-01 21:16 | +10 stop | ZEC | UP | 0.44 | 0.58 | 1.05 |
| 01-01 21:16 | +20 | ZEC | UP | 0.44 | open |  |
| 01-01 21:16 | +15 | ZEC | UP | 0.43 | 0.58 | 1.14 |
| 01-01 21:16 | +10 | ZEC | UP | 0.43 | 0.58 | 1.14 |
| 01-01 21:16 | +5 | ZEC | UP | 0.42 | 0.58 | 1.24 |
| 01-01 21:15 | +10 stop | DOGE | DOWN | 0.58 | 0.69 | 0.77 |
| 01-01 21:15 | +20 | DOGE | DOWN | 0.58 | 0.79 | 1.80 |
| 01-01 21:15 | +15 | DOGE | DOWN | 0.58 | 0.73 | 1.18 |
| 01-01 21:15 | +10 | DOGE | DOWN | 0.58 | 0.69 | 0.77 |
| 01-01 21:15 | +5 | DOGE | DOWN | 0.57 | 0.64 | 0.35 |
| 01-01 21:15 | +10 stop | ETH | UP | 0.57 | 0.41 | -1.95 |

# Range-Scalp Bot

*Updated Thu Dec 17 21:31 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 88912 | 77538 | 11374 (229) | 0 | $-24024.02 | -4.3% |
| **+10¢** | 65962 | 52663 | 13299 (285) | 0 | $-22600.63 | -5.5% |
| **+15¢** | 55220 | 40912 | 14308 (362) | 0 | $-20298.95 | -5.9% |
| **+20¢** | 49143 | 34096 | 15047 (443) | 0 | $-18284.42 | -5.9% |
| **+10¢ (15¢ stop)** | 107634 | 107330 | 304 (185) | 0 | $-39174.31 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-17 21:28 | +5 | SOL | DOWN | 0.69 | 0.79 | 0.73 |
| 12-17 21:27 | +10 stop | SOL | UP | 0.50 | 0.34 | -1.94 |
| 12-17 21:27 | +15 | SOL | UP | 0.50 | 0.75 | 2.18 |
| 12-17 21:27 | +10 | SOL | UP | 0.50 | 0.75 | 2.18 |
| 12-17 21:27 | +5 | SOL | UP | 0.50 | 0.58 | 0.44 |
| 12-17 21:27 | +10 stop | DOGE | UP | 0.37 | 0.59 | 1.86 |
| 12-17 21:24 | +10 stop | SOL | DOWN | 0.58 | 0.80 | 1.90 |
| 12-17 21:24 | +10 stop | DOGE | DOWN | 0.67 | 0.78 | 0.77 |
| 12-17 21:23 | +5 | SOL | DOWN | 0.60 | 0.65 | 0.17 |
| 12-17 21:20 | +10 stop | BNB | DOWN | 0.61 | 0.82 | 1.82 |
| 12-17 21:20 | +10 | BNB | DOWN | 0.61 | 0.82 | 1.82 |
| 12-17 21:20 | +5 | BNB | DOWN | 0.61 | 0.69 | 0.48 |
| 12-17 21:19 | +5 | ZEC | DOWN | 0.66 | 0.72 | 0.29 |
| 12-17 21:19 | +5 | SOL | DOWN | 0.65 | 0.71 | 0.29 |
| 12-17 21:18 | +10 stop | BNB | DOWN | 0.69 | 0.79 | 0.73 |
| 12-17 21:18 | +20 | BNB | DOWN | 0.69 | 0.91 | 2.01 |
| 12-17 21:18 | +15 | BNB | DOWN | 0.69 | 0.91 | 2.01 |
| 12-17 21:18 | +10 | BNB | DOWN | 0.69 | 0.79 | 0.73 |
| 12-17 21:18 | +5 | BNB | DOWN | 0.69 | 0.75 | 0.31 |
| 12-17 21:17 | +10 stop | ETH | DOWN | 0.66 | 0.76 | 0.71 |
| 12-17 21:17 | +20 | ETH | DOWN | 0.66 | 0.88 | 1.96 |
| 12-17 21:17 | +15 | ETH | DOWN | 0.66 | 0.81 | 1.23 |
| 12-17 21:17 | +10 | ETH | DOWN | 0.66 | 0.76 | 0.71 |
| 12-17 21:17 | +5 | ETH | DOWN | 0.66 | 0.76 | 0.71 |
| 12-17 21:17 | +10 stop | BTC | DOWN | 0.65 | 0.75 | 0.70 |
| 12-17 21:17 | +20 | BTC | DOWN | 0.65 | 0.89 | 2.17 |
| 12-17 21:17 | +15 | BTC | DOWN | 0.65 | 0.82 | 1.43 |
| 12-17 21:17 | +10 | BTC | DOWN | 0.65 | 0.75 | 0.70 |
| 12-17 21:17 | +5 | BTC | DOWN | 0.65 | 0.74 | 0.60 |
| 12-17 21:17 | +10 stop | DOGE | DOWN | 0.67 | 0.77 | 0.71 |
| 12-17 21:17 | +10 stop | SOL | DOWN | 0.68 | 0.50 | -2.14 |
| 12-17 21:17 | +20 | SOL | DOWN | 0.68 | yes | -6.96 |
| 12-17 21:17 | +15 | SOL | DOWN | 0.68 | 0.83 | 1.24 |
| 12-17 21:17 | +10 | SOL | DOWN | 0.68 | 0.80 | 0.92 |
| 12-17 21:17 | +5 | SOL | DOWN | 0.68 | 0.74 | 0.30 |
| 12-17 21:16 | +10 stop | NEAR | DOWN | 0.69 | 0.84 | 1.25 |
| 12-17 21:16 | +20 | NEAR | DOWN | 0.69 | 0.91 | 2.01 |
| 12-17 21:16 | +15 | NEAR | DOWN | 0.69 | 0.84 | 1.25 |
| 12-17 21:16 | +10 | NEAR | DOWN | 0.69 | 0.84 | 1.25 |
| 12-17 21:16 | +5 | NEAR | DOWN | 0.69 | 0.84 | 1.25 |

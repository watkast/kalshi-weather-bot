# Range-Scalp Bot

*Updated Thu Dec 31 14:24 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 108316 | 94502 | 13814 (284) | 0 | $-29073.73 | -4.3% |
| **+10¢** | 80071 | 63874 | 16197 (354) | 0 | $-27729.57 | -5.5% |
| **+15¢** | 66958 | 49548 | 17410 (446) | 0 | $-24869.68 | -5.9% |
| **+20¢** | 59576 | 41267 | 18309 (548) | 0 | $-22353.61 | -6.0% |
| **+10¢ (15¢ stop)** | 130191 | 129801 | 390 (235) | 0 | $-45977.35 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-31 14:18 | +10 stop | NEAR | UP | 0.70 | 0.81 | 0.84 |
| 12-31 14:18 | +10 | NEAR | UP | 0.70 | 0.81 | 0.84 |
| 12-31 14:18 | +5 | NEAR | UP | 0.70 | 0.77 | 0.42 |
| 12-31 14:18 | +5 | ZEC | DOWN | 0.68 | 0.73 | 0.22 |
| 12-31 14:17 | +10 stop | BTC | DOWN | 0.64 | 0.82 | 1.52 |
| 12-31 14:17 | +10 | BTC | DOWN | 0.64 | 0.82 | 1.52 |
| 12-31 14:17 | +10 stop | BNB | DOWN | 0.69 | 0.83 | 1.15 |
| 12-31 14:17 | +10 | BNB | DOWN | 0.69 | 0.83 | 1.15 |
| 12-31 14:17 | +5 | ETH | DOWN | 0.71 | 0.79 | 0.53 |
| 12-31 14:17 | +10 stop | DOGE | DOWN | 0.62 | 0.75 | 0.99 |
| 12-31 14:17 | +20 | DOGE | DOWN | 0.62 | 0.84 | 1.93 |
| 12-31 14:17 | +15 | DOGE | DOWN | 0.62 | 0.79 | 1.41 |
| 12-31 14:17 | +10 | DOGE | DOWN | 0.62 | 0.75 | 0.99 |
| 12-31 14:17 | +5 | DOGE | DOWN | 0.62 | 0.70 | 0.48 |
| 12-31 14:17 | +10 stop | NEAR | UP | 0.56 | 0.67 | 0.76 |
| 12-31 14:17 | +20 | NEAR | UP | 0.56 | 0.77 | 1.79 |
| 12-31 14:17 | +15 | NEAR | UP | 0.56 | 0.74 | 1.48 |
| 12-31 14:17 | +10 | NEAR | UP | 0.56 | 0.67 | 0.76 |
| 12-31 14:17 | +5 | NEAR | UP | 0.56 | 0.67 | 0.76 |
| 12-31 14:17 | +10 stop | SOL | DOWN | 0.65 | 0.76 | 0.81 |
| 12-31 14:17 | +20 | SOL | DOWN | 0.65 | 0.86 | 1.85 |
| 12-31 14:17 | +15 | SOL | DOWN | 0.65 | 0.82 | 1.43 |
| 12-31 14:17 | +10 | SOL | DOWN | 0.65 | 0.76 | 0.81 |
| 12-31 14:17 | +5 | SOL | DOWN | 0.65 | 0.73 | 0.50 |
| 12-31 14:17 | +10 stop | XRP | DOWN | 0.62 | 0.72 | 0.68 |
| 12-31 14:17 | +20 | XRP | DOWN | 0.62 | 0.82 | 1.72 |
| 12-31 14:17 | +15 | XRP | DOWN | 0.62 | 0.82 | 1.72 |
| 12-31 14:17 | +10 | XRP | DOWN | 0.62 | 0.72 | 0.68 |
| 12-31 14:17 | +5 | XRP | DOWN | 0.62 | 0.67 | 0.17 |
| 12-31 14:16 | +5 | BTC | DOWN | 0.62 | 0.71 | 0.58 |
| 12-31 14:16 | +5 | BNB | DOWN | 0.64 | 0.71 | 0.38 |
| 12-31 14:16 | +10 stop | BNB | DOWN | 0.52 | 0.63 | 0.75 |
| 12-31 14:16 | +20 | BNB | DOWN | 0.53 | 0.77 | 2.10 |
| 12-31 14:16 | +15 | BNB | DOWN | 0.53 | 0.71 | 1.48 |
| 12-31 14:16 | +10 | BNB | DOWN | 0.53 | 0.63 | 0.66 |
| 12-31 14:16 | +5 | BNB | DOWN | 0.53 | 0.58 | 0.15 |
| 12-31 14:16 | +10 stop | BTC | DOWN | 0.56 | 0.66 | 0.66 |
| 12-31 14:16 | +20 | BTC | DOWN | 0.56 | 0.82 | 2.31 |
| 12-31 14:16 | +15 | BTC | DOWN | 0.56 | 0.71 | 1.17 |
| 12-31 14:16 | +10 | BTC | DOWN | 0.55 | 0.66 | 0.76 |

# Range-Scalp Bot

*Updated Sat Dec 05 14:41 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 79474 | 69310 | 10164 (183) | 0 | $-21629.53 | -4.3% |
| **+10¢** | 59092 | 47195 | 11897 (229) | 0 | $-20479.92 | -5.5% |
| **+15¢** | 49498 | 36693 | 12805 (290) | 0 | $-18436.78 | -5.9% |
| **+20¢** | 44060 | 30584 | 13476 (364) | 0 | $-16709.06 | -6.0% |
| **+10¢ (15¢ stop)** | 96586 | 96344 | 242 (145) | 0 | $-35753.17 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-05 14:38 | +5 | NEAR | DOWN | 0.53 | 0.60 | 0.35 |
| 12-05 14:36 | +10 stop | NEAR | DOWN | 0.67 | 0.41 | -2.93 |
| 12-05 14:35 | +5 | ETH | DOWN | 0.71 | 0.78 | 0.42 |
| 12-05 14:34 | +10 stop | BTC | DOWN | 0.65 | 0.79 | 1.12 |
| 12-05 14:32 | +10 stop | NEAR | DOWN | 0.65 | 0.50 | -1.84 |
| 12-05 14:32 | +20 | NEAR | DOWN | 0.65 | 0.85 | 1.75 |
| 12-05 14:32 | +15 | NEAR | DOWN | 0.65 | 0.84 | 1.64 |
| 12-05 14:32 | +10 | NEAR | DOWN | 0.65 | 0.84 | 1.64 |
| 12-05 14:32 | +5 | NEAR | DOWN | 0.65 | 0.72 | 0.39 |
| 12-05 14:32 | +10 stop | ETH | DOWN | 0.58 | 0.74 | 1.28 |
| 12-05 14:32 | +20 | ETH | DOWN | 0.58 | 0.78 | 1.69 |
| 12-05 14:32 | +15 | ETH | DOWN | 0.56 | 0.74 | 1.48 |
| 12-05 14:32 | +10 | ETH | DOWN | 0.56 | 0.74 | 1.48 |
| 12-05 14:32 | +5 | ETH | DOWN | 0.56 | 0.62 | 0.25 |
| 12-05 14:31 | +5 | SOL | DOWN | 0.68 | 0.83 | 1.24 |
| 12-05 14:31 | +10 stop | SOL | DOWN | 0.70 | 0.83 | 1.05 |
| 12-05 14:31 | +20 | SOL | DOWN | 0.71 | 0.91 | 1.81 |
| 12-05 14:31 | +15 | SOL | DOWN | 0.71 | 0.90 | 1.68 |
| 12-05 14:31 | +10 | SOL | DOWN | 0.71 | 0.83 | 0.95 |
| 12-05 14:31 | +10 stop | BNB | DOWN | 0.66 | 0.84 | 1.54 |
| 12-05 14:31 | +20 | BNB | DOWN | 0.66 | 0.86 | 1.75 |
| 12-05 14:31 | +15 | BNB | DOWN | 0.66 | 0.84 | 1.54 |
| 12-05 14:31 | +10 | BNB | DOWN | 0.66 | 0.84 | 1.54 |
| 12-05 14:31 | +5 | BNB | DOWN | 0.66 | 0.73 | 0.40 |
| 12-05 14:31 | +10 stop | BTC | DOWN | 0.66 | 0.50 | -1.94 |
| 12-05 14:31 | +20 | BTC | DOWN | 0.65 | 0.85 | 1.75 |
| 12-05 14:31 | +15 | BTC | DOWN | 0.65 | 0.80 | 1.22 |
| 12-05 14:31 | +10 | BTC | DOWN | 0.66 | 0.79 | 1.02 |
| 12-05 14:31 | +5 | BTC | DOWN | 0.67 | 0.79 | 0.92 |
| 12-05 14:31 | +10 stop | XRP | DOWN | 0.64 | 0.78 | 1.10 |
| 12-05 14:31 | +20 | XRP | DOWN | 0.64 | 0.89 | 2.26 |
| 12-05 14:31 | +15 | XRP | DOWN | 0.64 | 0.82 | 1.52 |
| 12-05 14:31 | +10 | XRP | DOWN | 0.64 | 0.78 | 1.10 |
| 12-05 14:31 | +5 | XRP | DOWN | 0.64 | 0.71 | 0.38 |
| 12-05 14:31 | +10 stop | DOGE | DOWN | 0.68 | 0.82 | 1.13 |
| 12-05 14:31 | +20 | DOGE | DOWN | 0.68 | 0.88 | 1.76 |
| 12-05 14:31 | +15 | DOGE | DOWN | 0.68 | 0.83 | 1.24 |
| 12-05 14:31 | +10 | DOGE | DOWN | 0.68 | 0.82 | 1.13 |
| 12-05 14:31 | +5 | DOGE | DOWN | 0.68 | 0.77 | 0.61 |
| 12-05 14:24 | +10 | ZEC | UP | 0.59 | 0.78 | 1.60 |

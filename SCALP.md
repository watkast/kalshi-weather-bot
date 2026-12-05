# Range-Scalp Bot

*Updated Sat Dec 05 22:24 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 79771 | 69559 | 10212 (183) | 0 | $-21797.68 | -4.3% |
| **+10¢** | 59325 | 47368 | 11957 (229) | 0 | $-20666.85 | -5.5% |
| **+15¢** | 49694 | 36829 | 12865 (290) | 1 | $-18585.44 | -6.0% |
| **+20¢** | 44243 | 30705 | 13538 (364) | 2 | $-16842.96 | -6.1% |
| **+10¢ (15¢ stop)** | 96987 | 96745 | 242 (145) | 0 | $-35929.04 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-05 22:22 | +10 stop | SOL | DOWN | 0.67 | 0.78 | 0.81 |
| 12-05 22:22 | +15 | SOL | DOWN | 0.67 | open |  |
| 12-05 22:22 | +10 | SOL | DOWN | 0.67 | 0.78 | 0.81 |
| 12-05 22:22 | +5 | SOL | DOWN | 0.67 | 0.76 | 0.61 |
| 12-05 22:22 | +5 | XRP | DOWN | 0.69 | 0.79 | 0.74 |
| 12-05 22:17 | +10 stop | XRP | DOWN | 0.68 | 0.79 | 0.82 |
| 12-05 22:17 | +20 | XRP | DOWN | 0.68 | open |  |
| 12-05 22:17 | +15 | XRP | DOWN | 0.68 | 0.83 | 1.24 |
| 12-05 22:17 | +10 | XRP | DOWN | 0.68 | 0.79 | 0.82 |
| 12-05 22:17 | +5 | XRP | DOWN | 0.69 | 0.75 | 0.31 |
| 12-05 22:16 | +10 stop | ZEC | DOWN | 0.68 | 0.84 | 1.34 |
| 12-05 22:16 | +20 | ZEC | DOWN | 0.68 | 0.88 | 1.76 |
| 12-05 22:16 | +15 | ZEC | DOWN | 0.67 | 0.84 | 1.44 |
| 12-05 22:16 | +10 | ZEC | DOWN | 0.67 | 0.84 | 1.44 |
| 12-05 22:16 | +5 | ZEC | DOWN | 0.67 | 0.84 | 1.44 |
| 12-05 22:16 | +10 stop | BTC | DOWN | 0.59 | 0.70 | 0.78 |
| 12-05 22:16 | +20 | BTC | DOWN | 0.59 | 0.80 | 1.81 |
| 12-05 22:16 | +15 | BTC | DOWN | 0.59 | 0.75 | 1.29 |
| 12-05 22:16 | +10 | BTC | DOWN | 0.59 | 0.70 | 0.78 |
| 12-05 22:16 | +5 | BTC | DOWN | 0.58 | 0.66 | 0.46 |
| 12-05 22:16 | +10 stop | BNB | DOWN | 0.61 | 0.73 | 0.89 |
| 12-05 22:16 | +20 | BNB | DOWN | 0.60 | 0.80 | 1.71 |
| 12-05 22:16 | +15 | BNB | DOWN | 0.59 | 0.77 | 1.50 |
| 12-05 22:16 | +10 | BNB | DOWN | 0.59 | 0.73 | 1.09 |
| 12-05 22:16 | +5 | BNB | DOWN | 0.59 | 0.66 | 0.37 |
| 12-05 22:16 | +10 stop | NEAR | DOWN | 0.56 | 0.69 | 0.97 |
| 12-05 22:16 | +20 | NEAR | DOWN | 0.56 | 0.76 | 1.69 |
| 12-05 22:16 | +15 | NEAR | DOWN | 0.56 | 0.75 | 1.58 |
| 12-05 22:16 | +10 | NEAR | DOWN | 0.57 | 0.69 | 0.87 |
| 12-05 22:16 | +5 | NEAR | DOWN | 0.57 | 0.63 | 0.25 |
| 12-05 22:16 | +10 stop | DOGE | DOWN | 0.54 | 0.64 | 0.65 |
| 12-05 22:16 | +20 | DOGE | DOWN | 0.55 | 0.76 | 1.79 |
| 12-05 22:16 | +15 | DOGE | DOWN | 0.55 | 0.76 | 1.79 |
| 12-05 22:16 | +10 | DOGE | DOWN | 0.56 | 0.69 | 1.02 |
| 12-05 22:16 | +5 | DOGE | DOWN | 0.56 | 0.64 | 0.50 |
| 12-05 22:16 | +10 stop | SOL | DOWN | 0.64 | 0.79 | 1.20 |
| 12-05 22:16 | +20 | SOL | DOWN | 0.64 | open |  |
| 12-05 22:16 | +15 | SOL | DOWN | 0.63 | 0.79 | 1.31 |
| 12-05 22:16 | +10 | SOL | DOWN | 0.64 | 0.79 | 1.21 |
| 12-05 22:16 | +5 | SOL | DOWN | 0.64 | 0.71 | 0.38 |

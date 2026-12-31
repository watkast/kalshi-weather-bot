# Range-Scalp Bot

*Updated Thu Dec 31 14:55 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 108344 | 94527 | 13817 (284) | 4 | $-29073.90 | -4.3% |
| **+10¢** | 80095 | 63895 | 16200 (354) | 3 | $-27723.27 | -5.5% |
| **+15¢** | 66976 | 49562 | 17414 (446) | 3 | $-24872.08 | -5.9% |
| **+20¢** | 59591 | 41278 | 18313 (548) | 3 | $-22354.47 | -6.0% |
| **+10¢ (15¢ stop)** | 130234 | 129844 | 390 (235) | 0 | $-45987.68 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-31 14:49 | +10 stop | HYPE | DOWN | 0.71 | 0.82 | 0.85 |
| 12-31 14:49 | +10 stop | ZEC | DOWN | 0.69 | 0.89 | 1.78 |
| 12-31 14:49 | +10 | ZEC | DOWN | 0.69 | 0.89 | 1.78 |
| 12-31 14:49 | +5 | ZEC | DOWN | 0.69 | 0.89 | 1.78 |
| 12-31 14:48 | +10 stop | XRP | DOWN | 0.62 | 0.74 | 0.89 |
| 12-31 14:48 | +10 stop | DOGE | DOWN | 0.63 | 0.76 | 1.00 |
| 12-31 14:48 | +10 stop | ETH | DOWN | 0.63 | 0.79 | 1.31 |
| 12-31 14:48 | +10 | ETH | DOWN | 0.63 | 0.79 | 1.31 |
| 12-31 14:48 | +5 | ETH | DOWN | 0.63 | 0.79 | 1.31 |
| 12-31 14:48 | +10 stop | NEAR | DOWN | 0.67 | 0.80 | 1.02 |
| 12-31 14:48 | +10 | NEAR | DOWN | 0.67 | 0.80 | 1.02 |
| 12-31 14:48 | +5 | NEAR | DOWN | 0.67 | 0.80 | 1.02 |
| 12-31 14:48 | +10 | BNB | DOWN | 0.47 | 0.69 | 1.87 |
| 12-31 14:48 | +10 stop | BNB | DOWN | 0.62 | 0.73 | 0.79 |
| 12-31 14:48 | +10 stop | XRP | DOWN | 0.71 | 0.56 | -1.83 |
| 12-31 14:47 | +10 stop | DOGE | DOWN | 0.65 | 0.75 | 0.70 |
| 12-31 14:47 | +10 stop | BTC | DOWN | 0.66 | 0.50 | -1.94 |
| 12-31 14:47 | +20 | BTC | DOWN | 0.67 | 0.95 | 2.59 |
| 12-31 14:47 | +15 | BTC | DOWN | 0.68 | 0.83 | 1.24 |
| 12-31 14:47 | +10 | BTC | DOWN | 0.68 | 0.79 | 0.82 |
| 12-31 14:47 | +5 | BTC | DOWN | 0.68 | 0.77 | 0.61 |
| 12-31 14:47 | +10 stop | NEAR | DOWN | 0.63 | 0.77 | 1.10 |
| 12-31 14:47 | +20 | NEAR | DOWN | 0.63 | 0.86 | 2.04 |
| 12-31 14:47 | +15 | NEAR | DOWN | 0.63 | 0.80 | 1.41 |
| 12-31 14:47 | +10 | NEAR | DOWN | 0.63 | 0.77 | 1.10 |
| 12-31 14:47 | +5 | NEAR | DOWN | 0.63 | 0.77 | 1.10 |
| 12-31 14:47 | +10 stop | HYPE | DOWN | 0.70 | 0.55 | -1.83 |
| 12-31 14:47 | +20 | DOGE | UP | 0.42 | open |  |
| 12-31 14:47 | +15 | DOGE | UP | 0.58 | open |  |
| 12-31 14:46 | +5 | BNB | UP | 0.68 | open |  |
| 12-31 14:46 | +10 stop | DOGE | UP | 0.66 | 0.43 | -2.64 |
| 12-31 14:46 | +10 | DOGE | UP | 0.66 | open |  |
| 12-31 14:46 | +5 | DOGE | UP | 0.66 | open |  |
| 12-31 14:46 | +10 stop | XRP | UP | 0.69 | 0.50 | -2.23 |
| 12-31 14:46 | +20 | XRP | UP | 0.69 | open |  |
| 12-31 14:46 | +15 | XRP | UP | 0.70 | open |  |
| 12-31 14:46 | +10 | XRP | UP | 0.70 | open |  |
| 12-31 14:46 | +5 | XRP | UP | 0.70 | open |  |
| 12-31 14:46 | +5 | ETH | DOWN | 0.58 | 0.65 | 0.36 |
| 12-31 14:46 | +10 stop | BNB | DOWN | 0.45 | 0.55 | 0.64 |

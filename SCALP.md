# Range-Scalp Bot

*Updated Tue Dec 22 23:14 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 96545 | 84219 | 12326 (251) | 0 | $-25948.14 | -4.3% |
| **+10¢** | 71480 | 57053 | 14427 (307) | 0 | $-24611.91 | -5.5% |
| **+15¢** | 59835 | 44312 | 15523 (391) | 0 | $-22107.61 | -5.9% |
| **+20¢** | 53196 | 36866 | 16330 (481) | 0 | $-20004.29 | -6.0% |
| **+10¢ (15¢ stop)** | 116516 | 116174 | 342 (203) | 0 | $-42060.61 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-22 23:09 | +10 stop | ETH | DOWN | 0.66 | 0.76 | 0.71 |
| 12-22 23:09 | +5 | ETH | DOWN | 0.65 | 0.76 | 0.81 |
| 12-22 23:09 | +5 | ZEC | DOWN | 0.66 | 0.73 | 0.40 |
| 12-22 23:08 | +5 | DOGE | DOWN | 0.68 | 0.73 | 0.20 |
| 12-22 23:07 | +10 stop | ZEC | DOWN | 0.62 | 0.73 | 0.79 |
| 12-22 23:07 | +20 | ZEC | DOWN | 0.62 | 0.83 | 1.83 |
| 12-22 23:07 | +15 | ZEC | DOWN | 0.62 | 0.77 | 1.20 |
| 12-22 23:07 | +10 | ZEC | DOWN | 0.62 | 0.73 | 0.79 |
| 12-22 23:07 | +5 | ZEC | DOWN | 0.62 | 0.67 | 0.17 |
| 12-22 23:07 | +5 | ETH | DOWN | 0.54 | 0.61 | 0.35 |
| 12-22 23:07 | +10 stop | NEAR | DOWN | 0.66 | 0.78 | 0.92 |
| 12-22 23:07 | +20 | NEAR | DOWN | 0.66 | 0.91 | 2.33 |
| 12-22 23:07 | +15 | NEAR | DOWN | 0.66 | 0.81 | 1.24 |
| 12-22 23:07 | +10 | NEAR | DOWN | 0.66 | 0.78 | 0.92 |
| 12-22 23:07 | +5 | NEAR | DOWN | 0.66 | 0.74 | 0.51 |
| 12-22 23:06 | +10 stop | BTC | DOWN | 0.66 | 0.77 | 0.81 |
| 12-22 23:06 | +20 | BTC | DOWN | 0.66 | 0.87 | 1.86 |
| 12-22 23:06 | +15 | BTC | DOWN | 0.66 | 0.87 | 1.86 |
| 12-22 23:06 | +10 | BTC | DOWN | 0.65 | 0.77 | 0.91 |
| 12-22 23:06 | +5 | BTC | DOWN | 0.65 | 0.70 | 0.19 |
| 12-22 23:06 | +10 stop | ETH | DOWN | 0.64 | 0.41 | -2.64 |
| 12-22 23:06 | +20 | ETH | DOWN | 0.64 | 0.99 | 3.28 |
| 12-22 23:06 | +15 | ETH | DOWN | 0.64 | 0.82 | 1.52 |
| 12-22 23:06 | +10 | ETH | DOWN | 0.64 | 0.76 | 0.90 |
| 12-22 23:06 | +5 | ETH | DOWN | 0.64 | 0.70 | 0.28 |
| 12-22 23:06 | +10 stop | DOGE | DOWN | 0.66 | 0.76 | 0.71 |
| 12-22 23:06 | +15 | DOGE | DOWN | 0.66 | 0.84 | 1.54 |
| 12-22 23:06 | +10 | DOGE | DOWN | 0.66 | 0.76 | 0.71 |
| 12-22 23:06 | +5 | DOGE | DOWN | 0.66 | 0.71 | 0.19 |
| 12-22 23:01 | +10 stop | DOGE | DOWN | 0.68 | 0.83 | 1.24 |
| 12-22 23:01 | +20 | DOGE | DOWN | 0.69 | 0.89 | 1.78 |
| 12-22 23:01 | +15 | DOGE | DOWN | 0.69 | 0.85 | 1.36 |
| 12-22 23:01 | +10 | DOGE | DOWN | 0.69 | 0.83 | 1.15 |
| 12-22 23:01 | +5 | DOGE | DOWN | 0.69 | 0.75 | 0.31 |
| 12-22 23:01 | +5 | BTC | DOWN | 0.68 | 0.77 | 0.61 |
| 12-22 23:01 | +10 | SOL | DOWN | 0.64 | 0.74 | 0.69 |
| 12-22 23:01 | +5 | SOL | DOWN | 0.64 | 0.74 | 0.69 |
| 12-22 23:01 | +5 | ETH | DOWN | 0.63 | 0.68 | 0.17 |
| 12-22 23:01 | +5 | BNB | DOWN | 0.67 | 0.72 | 0.19 |
| 12-22 23:01 | +10 stop | BTC | DOWN | 0.61 | 0.71 | 0.68 |

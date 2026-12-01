# Range-Scalp Bot

*Updated Tue Dec 01 07:19 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 77155 | 67281 | 9874 (172) | 1 | $-21043.76 | -4.3% |
| **+10¢** | 57428 | 45886 | 11542 (219) | 2 | $-19762.05 | -5.5% |
| **+15¢** | 48091 | 35663 | 12428 (279) | 2 | $-17804.71 | -5.9% |
| **+20¢** | 42787 | 29710 | 13077 (348) | 3 | $-16158.61 | -6.0% |
| **+10¢ (15¢ stop)** | 93953 | 93724 | 229 (138) | 2 | $-34908.65 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-01 07:18 | +10 stop | XRP | DOWN | 0.65 | open |  |
| 12-01 07:18 | +10 stop | NEAR | DOWN | 0.69 | open |  |
| 12-01 07:18 | +10 | NEAR | DOWN | 0.69 | open |  |
| 12-01 07:18 | +5 | NEAR | DOWN | 0.69 | 0.75 | 0.31 |
| 12-01 07:17 | +10 stop | ZEC | DOWN | 0.71 | 0.55 | -1.93 |
| 12-01 07:17 | +5 | ZEC | DOWN | 0.59 | 0.71 | 0.88 |
| 12-01 07:17 | +5 | SOL | DOWN | 0.69 | 0.74 | 0.21 |
| 12-01 07:17 | +10 stop | ETH | DOWN | 0.67 | 0.79 | 0.92 |
| 12-01 07:17 | +10 | ETH | DOWN | 0.67 | 0.79 | 0.92 |
| 12-01 07:16 | +10 stop | SOL | DOWN | 0.56 | 0.68 | 0.86 |
| 12-01 07:16 | +20 | SOL | DOWN | 0.56 | 0.79 | 2.00 |
| 12-01 07:16 | +15 | SOL | DOWN | 0.56 | 0.74 | 1.48 |
| 12-01 07:16 | +10 | SOL | DOWN | 0.57 | 0.68 | 0.76 |
| 12-01 07:16 | +5 | SOL | DOWN | 0.57 | 0.63 | 0.25 |
| 12-01 07:16 | +10 stop | NEAR | DOWN | 0.60 | 0.71 | 0.79 |
| 12-01 07:16 | +20 | NEAR | DOWN | 0.59 | open |  |
| 12-01 07:16 | +15 | NEAR | DOWN | 0.59 | 0.75 | 1.29 |
| 12-01 07:16 | +10 | NEAR | DOWN | 0.60 | 0.71 | 0.78 |
| 12-01 07:16 | +5 | NEAR | DOWN | 0.60 | 0.66 | 0.27 |
| 12-01 07:16 | +5 | ETH | DOWN | 0.68 | 0.79 | 0.82 |
| 12-01 07:16 | +10 stop | BNB | DOWN | 0.68 | 0.78 | 0.71 |
| 12-01 07:16 | +10 | BNB | DOWN | 0.68 | 0.78 | 0.71 |
| 12-01 07:16 | +5 | BNB | DOWN | 0.68 | 0.77 | 0.61 |
| 12-01 07:16 | +10 stop | DOGE | DOWN | 0.62 | 0.73 | 0.79 |
| 12-01 07:16 | +20 | DOGE | DOWN | 0.62 | open |  |
| 12-01 07:16 | +15 | DOGE | DOWN | 0.62 | open |  |
| 12-01 07:16 | +10 | DOGE | DOWN | 0.62 | 0.73 | 0.79 |
| 12-01 07:16 | +5 | DOGE | DOWN | 0.62 | 0.67 | 0.17 |
| 12-01 07:16 | +10 stop | XRP | UP | 0.55 | 0.38 | -2.05 |
| 12-01 07:16 | +20 | XRP | UP | 0.55 | open |  |
| 12-01 07:16 | +15 | XRP | UP | 0.56 | open |  |
| 12-01 07:16 | +10 | XRP | UP | 0.57 | open |  |
| 12-01 07:16 | +5 | XRP | UP | 0.58 | open |  |
| 12-01 07:15 | +10 stop | ZEC | DOWN | 0.44 | 0.56 | 0.84 |
| 12-01 07:15 | +20 | ZEC | DOWN | 0.44 | 0.71 | 2.37 |
| 12-01 07:15 | +15 | ZEC | DOWN | 0.44 | 0.71 | 2.37 |
| 12-01 07:15 | +10 | ZEC | DOWN | 0.44 | 0.56 | 0.84 |
| 12-01 07:15 | +5 | ZEC | DOWN | 0.44 | 0.56 | 0.84 |
| 12-01 07:15 | +10 stop | ETH | DOWN | 0.54 | 0.65 | 0.76 |
| 12-01 07:15 | +20 | ETH | DOWN | 0.54 | 0.79 | 2.20 |

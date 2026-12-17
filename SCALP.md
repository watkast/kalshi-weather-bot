# Range-Scalp Bot

*Updated Thu Dec 17 07:23 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 88184 | 76903 | 11281 (228) | 2 | $-23811.29 | -4.3% |
| **+10¢** | 65449 | 52263 | 13186 (283) | 2 | $-22375.55 | -5.4% |
| **+15¢** | 54780 | 40587 | 14193 (359) | 3 | $-20139.99 | -5.9% |
| **+20¢** | 48750 | 33820 | 14930 (440) | 3 | $-18175.65 | -5.9% |
| **+10¢ (15¢ stop)** | 106738 | 106435 | 303 (185) | 0 | $-38798.68 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-17 07:20 | +5 | ETH | UP | 0.67 | 0.76 | 0.61 |
| 12-17 07:19 | +5 | ETH | UP | 0.58 | 0.64 | 0.25 |
| 12-17 07:19 | +10 stop | DOGE | UP | 0.71 | 0.81 | 0.74 |
| 12-17 07:19 | +10 | DOGE | UP | 0.71 | 0.81 | 0.74 |
| 12-17 07:19 | +5 | DOGE | UP | 0.71 | 0.81 | 0.74 |
| 12-17 07:19 | +10 stop | SOL | UP | 0.67 | 0.79 | 0.92 |
| 12-17 07:19 | +20 | SOL | UP | 0.67 | 0.87 | 1.76 |
| 12-17 07:19 | +15 | SOL | UP | 0.67 | 0.82 | 1.23 |
| 12-17 07:19 | +10 | SOL | UP | 0.67 | 0.79 | 0.92 |
| 12-17 07:19 | +5 | SOL | UP | 0.67 | 0.76 | 0.61 |
| 12-17 07:19 | +10 stop | ZEC | UP | 0.58 | 0.72 | 1.07 |
| 12-17 07:18 | +10 stop | XRP | UP | 0.69 | 0.79 | 0.73 |
| 12-17 07:18 | +15 | XRP | UP | 0.70 | 0.85 | 1.26 |
| 12-17 07:18 | +10 | XRP | UP | 0.71 | 0.82 | 0.84 |
| 12-17 07:18 | +5 | XRP | UP | 0.71 | 0.79 | 0.53 |
| 12-17 07:18 | +5 | DOGE | UP | 0.56 | 0.65 | 0.56 |
| 12-17 07:17 | +10 stop | BTC | UP | 0.63 | 0.74 | 0.79 |
| 12-17 07:17 | +10 stop | BNB | UP | 0.56 | 0.67 | 0.76 |
| 12-17 07:17 | +10 stop | ETH | UP | 0.63 | 0.76 | 1.01 |
| 12-17 07:17 | +20 | ETH | UP | 0.63 | 0.87 | 2.16 |
| 12-17 07:17 | +15 | ETH | UP | 0.62 | 0.87 | 2.25 |
| 12-17 07:17 | +10 | ETH | UP | 0.62 | 0.76 | 1.10 |
| 12-17 07:17 | +5 | ETH | UP | 0.62 | 0.68 | 0.27 |
| 12-17 07:16 | +5 | XRP | UP | 0.69 | 0.74 | 0.21 |
| 12-17 07:16 | +5 | ZEC | UP | 0.68 | 0.77 | 0.61 |
| 12-17 07:16 | +10 stop | NEAR | UP | 0.64 | 0.76 | 0.90 |
| 12-17 07:16 | +20 | NEAR | UP | 0.64 | 0.85 | 1.84 |
| 12-17 07:16 | +15 | NEAR | UP | 0.64 | 0.81 | 1.42 |
| 12-17 07:16 | +10 | NEAR | UP | 0.64 | 0.76 | 0.90 |
| 12-17 07:16 | +5 | NEAR | UP | 0.64 | 0.72 | 0.48 |
| 12-17 07:16 | +10 stop | BNB | DOWN | 0.56 | 0.41 | -1.85 |
| 12-17 07:16 | +20 | BNB | DOWN | 0.56 | open |  |
| 12-17 07:16 | +15 | BNB | DOWN | 0.56 | open |  |
| 12-17 07:16 | +10 | BNB | DOWN | 0.56 | open |  |
| 12-17 07:16 | +5 | BNB | DOWN | 0.56 | open |  |
| 12-17 07:16 | +10 stop | BTC | DOWN | 0.52 | 0.36 | -1.95 |
| 12-17 07:16 | +20 | BTC | DOWN | 0.52 | open |  |
| 12-17 07:16 | +15 | BTC | DOWN | 0.52 | open |  |
| 12-17 07:16 | +10 | BTC | DOWN | 0.52 | open |  |
| 12-17 07:16 | +5 | BTC | DOWN | 0.52 | open |  |

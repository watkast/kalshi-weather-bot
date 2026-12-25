# Range-Scalp Bot

*Updated Fri Dec 25 02:44 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 99540 | 86827 | 12713 (258) | 2 | $-26820.20 | -4.3% |
| **+10¢** | 73663 | 58781 | 14882 (315) | 2 | $-25485.60 | -5.5% |
| **+15¢** | 61643 | 45652 | 15991 (399) | 2 | $-22753.44 | -5.9% |
| **+20¢** | 54818 | 37994 | 16824 (495) | 4 | $-20527.79 | -6.0% |
| **+10¢ (15¢ stop)** | 119961 | 119609 | 352 (209) | 0 | $-43037.05 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-25 02:43 | +10 stop | BTC | UP | 0.51 | 0.69 | 1.47 |
| 12-25 02:43 | +15 | BTC | UP | 0.52 | 0.69 | 1.37 |
| 12-25 02:43 | +10 | BTC | UP | 0.54 | 0.69 | 1.17 |
| 12-25 02:43 | +5 | BTC | UP | 0.54 | 0.69 | 1.17 |
| 12-25 02:40 | +10 stop | XRP | UP | 0.56 | 0.74 | 1.48 |
| 12-25 02:40 | +15 | XRP | UP | 0.56 | 0.74 | 1.48 |
| 12-25 02:40 | +10 | XRP | UP | 0.56 | 0.74 | 1.48 |
| 12-25 02:40 | +5 | XRP | UP | 0.56 | 0.64 | 0.45 |
| 12-25 02:39 | +5 | ETH | UP | 0.70 | open |  |
| 12-25 02:39 | +10 stop | ZEC | DOWN | 0.69 | 0.82 | 1.04 |
| 12-25 02:37 | +10 stop | ETH | UP | 0.66 | 0.49 | -2.04 |
| 12-25 02:37 | +5 | XRP | UP | 0.62 | 0.72 | 0.68 |
| 12-25 02:36 | +10 stop | BTC | UP | 0.71 | 0.86 | 1.26 |
| 12-25 02:36 | +10 | BTC | UP | 0.71 | 0.86 | 1.26 |
| 12-25 02:36 | +5 | BTC | UP | 0.71 | 0.86 | 1.26 |
| 12-25 02:35 | +10 stop | DOGE | UP | 0.67 | 0.78 | 0.81 |
| 12-25 02:35 | +15 | DOGE | UP | 0.67 | 0.83 | 1.34 |
| 12-25 02:35 | +10 | DOGE | UP | 0.67 | 0.78 | 0.81 |
| 12-25 02:35 | +5 | DOGE | UP | 0.67 | 0.74 | 0.40 |
| 12-25 02:35 | +10 stop | ETH | UP | 0.51 | 0.63 | 0.85 |
| 12-25 02:35 | +10 stop | XRP | UP | 0.65 | 0.78 | 1.01 |
| 12-25 02:35 | +10 | XRP | UP | 0.65 | 0.78 | 1.01 |
| 12-25 02:35 | +5 | XRP | UP | 0.65 | 0.70 | 0.19 |
| 12-25 02:35 | +10 stop | ZEC | DOWN | 0.62 | 0.72 | 0.68 |
| 12-25 02:34 | +5 | ETH | UP | 0.67 | 0.74 | 0.40 |
| 12-25 02:33 | +10 stop | ZEC | UP | 0.68 | 0.53 | -1.84 |
| 12-25 02:33 | +20 | ZEC | UP | 0.68 | open |  |
| 12-25 02:33 | +15 | ZEC | UP | 0.68 | open |  |
| 12-25 02:33 | +10 | ZEC | UP | 0.68 | open |  |
| 12-25 02:33 | +5 | ZEC | UP | 0.69 | open |  |
| 12-25 02:31 | +10 stop | ETH | UP | 0.67 | 0.52 | -1.84 |
| 12-25 02:31 | +20 | ETH | UP | 0.67 | open |  |
| 12-25 02:31 | +15 | ETH | UP | 0.67 | open |  |
| 12-25 02:31 | +10 | ETH | UP | 0.67 | open |  |
| 12-25 02:31 | +5 | ETH | UP | 0.67 | 0.73 | 0.30 |
| 12-25 02:31 | +10 stop | SOL | UP | 0.67 | 0.77 | 0.71 |
| 12-25 02:31 | +20 | SOL | UP | 0.67 | 0.89 | 1.97 |
| 12-25 02:31 | +15 | SOL | UP | 0.67 | 0.82 | 1.23 |
| 12-25 02:31 | +10 | SOL | UP | 0.67 | 0.77 | 0.71 |
| 12-25 02:31 | +5 | SOL | UP | 0.67 | 0.75 | 0.50 |

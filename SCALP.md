# Range-Scalp Bot

*Updated Thu Dec 03 00:39 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 77829 | 67875 | 9954 (173) | 1 | $-21215.66 | -4.3% |
| **+10¢** | 57904 | 46261 | 11643 (220) | 4 | $-19981.99 | -5.5% |
| **+15¢** | 48494 | 35957 | 12537 (280) | 4 | $-18007.03 | -5.9% |
| **+20¢** | 43149 | 29956 | 13193 (350) | 5 | $-16348.69 | -6.0% |
| **+10¢ (15¢ stop)** | 94765 | 94536 | 229 (138) | 0 | $-35231.50 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-03 00:37 | +10 stop | SOL | UP | 0.57 | 0.69 | 0.87 |
| 12-03 00:37 | +10 stop | BTC | UP | 0.48 | 0.69 | 1.77 |
| 12-03 00:37 | +5 | BTC | UP | 0.49 | 0.54 | 0.14 |
| 12-03 00:37 | +10 stop | ETH | UP | 0.64 | 0.74 | 0.69 |
| 12-03 00:36 | +10 stop | BNB | DOWN | 0.70 | 0.80 | 0.73 |
| 12-03 00:36 | +5 | BNB | DOWN | 0.70 | 0.78 | 0.52 |
| 12-03 00:35 | +10 stop | BTC | UP | 0.47 | 0.57 | 0.64 |
| 12-03 00:35 | +5 | BTC | UP | 0.47 | 0.57 | 0.64 |
| 12-03 00:35 | +10 stop | BNB | DOWN | 0.45 | 0.56 | 0.74 |
| 12-03 00:35 | +5 | BNB | DOWN | 0.48 | 0.56 | 0.44 |
| 12-03 00:34 | +10 stop | XRP | DOWN | 0.68 | 0.81 | 1.03 |
| 12-03 00:34 | +10 stop | ETH | UP | 0.61 | 0.46 | -1.85 |
| 12-03 00:34 | +10 stop | DOGE | DOWN | 0.69 | 0.79 | 0.73 |
| 12-03 00:34 | +10 | DOGE | DOWN | 0.69 | 0.79 | 0.73 |
| 12-03 00:33 | +10 stop | BTC | DOWN | 0.47 | 0.32 | -1.84 |
| 12-03 00:33 | +5 | DOGE | DOWN | 0.66 | 0.72 | 0.29 |
| 12-03 00:33 | +10 stop | SOL | DOWN | 0.64 | 0.41 | -2.64 |
| 12-03 00:32 | +10 stop | DOGE | DOWN | 0.56 | 0.68 | 0.86 |
| 12-03 00:32 | +20 | DOGE | DOWN | 0.56 | 0.79 | 2.00 |
| 12-03 00:32 | +15 | DOGE | DOWN | 0.56 | 0.72 | 1.27 |
| 12-03 00:32 | +10 | DOGE | DOWN | 0.56 | 0.68 | 0.86 |
| 12-03 00:32 | +5 | DOGE | DOWN | 0.56 | 0.62 | 0.22 |
| 12-03 00:32 | +5 | ZEC | DOWN | 0.62 | 0.69 | 0.38 |
| 12-03 00:32 | +5 | BNB | UP | 0.54 | 0.62 | 0.45 |
| 12-03 00:32 | +10 stop | ETH | UP | 0.65 | 0.50 | -1.84 |
| 12-03 00:32 | +20 | ETH | UP | 0.65 | open |  |
| 12-03 00:32 | +15 | ETH | UP | 0.65 | open |  |
| 12-03 00:32 | +10 | ETH | UP | 0.65 | open |  |
| 12-03 00:32 | +5 | ETH | UP | 0.66 | 0.73 | 0.40 |
| 12-03 00:32 | +10 stop | ZEC | DOWN | 0.59 | 0.69 | 0.68 |
| 12-03 00:32 | +20 | ZEC | DOWN | 0.61 | open |  |
| 12-03 00:32 | +15 | ZEC | DOWN | 0.61 | 0.76 | 1.20 |
| 12-03 00:32 | +10 | ZEC | DOWN | 0.61 | 0.76 | 1.20 |
| 12-03 00:32 | +5 | ZEC | DOWN | 0.61 | 0.67 | 0.27 |
| 12-03 00:32 | +10 stop | SOL | UP | 0.60 | 0.42 | -2.15 |
| 12-03 00:32 | +20 | SOL | UP | 0.60 | 0.81 | 1.82 |
| 12-03 00:32 | +15 | SOL | UP | 0.60 | 0.81 | 1.82 |
| 12-03 00:32 | +10 | SOL | UP | 0.60 | 0.81 | 1.82 |
| 12-03 00:32 | +5 | SOL | UP | 0.60 | 0.69 | 0.58 |
| 12-03 00:31 | +10 stop | XRP | UP | 0.53 | 0.27 | -2.92 |

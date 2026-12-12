# Range-Scalp Bot

*Updated Sat Dec 12 19:46 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 85344 | 74429 | 10915 (213) | 1 | $-23124.92 | -4.3% |
| **+10¢** | 63371 | 50600 | 12771 (266) | 1 | $-21826.52 | -5.5% |
| **+15¢** | 53036 | 39289 | 13747 (332) | 1 | $-19746.05 | -5.9% |
| **+20¢** | 47193 | 32733 | 14460 (408) | 1 | $-17876.85 | -6.0% |
| **+10¢ (15¢ stop)** | 103484 | 103201 | 283 (172) | 1 | $-38008.81 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-12 19:46 | +10 stop | NEAR | UP | 0.65 | open |  |
| 12-12 19:46 | +20 | NEAR | UP | 0.65 | open |  |
| 12-12 19:46 | +15 | NEAR | UP | 0.65 | open |  |
| 12-12 19:46 | +10 | NEAR | UP | 0.65 | open |  |
| 12-12 19:46 | +5 | NEAR | UP | 0.65 | open |  |
| 12-12 19:43 | +10 stop | BTC | DOWN | 0.44 | 0.63 | 1.55 |
| 12-12 19:42 | +10 stop | SOL | DOWN | 0.67 | 0.15 | -5.45 |
| 12-12 19:41 | +10 stop | BTC | DOWN | 0.70 | 0.48 | -2.53 |
| 12-12 19:40 | +10 stop | ETH | DOWN | 0.67 | 0.31 | -3.91 |
| 12-12 19:40 | +20 | ETH | DOWN | 0.67 | yes | -6.86 |
| 12-12 19:40 | +15 | ETH | DOWN | 0.67 | yes | -6.86 |
| 12-12 19:40 | +10 | ETH | DOWN | 0.67 | yes | -6.86 |
| 12-12 19:40 | +5 | ETH | DOWN | 0.67 | yes | -6.86 |
| 12-12 19:40 | +10 stop | BNB | DOWN | 0.62 | 0.72 | 0.68 |
| 12-12 19:40 | +10 | BNB | DOWN | 0.62 | 0.72 | 0.68 |
| 12-12 19:40 | +5 | BNB | DOWN | 0.62 | 0.71 | 0.58 |
| 12-12 19:39 | +10 stop | DOGE | DOWN | 0.65 | 0.41 | -2.75 |
| 12-12 19:39 | +10 stop | XRP | DOWN | 0.61 | 0.38 | -2.64 |
| 12-12 19:38 | +10 stop | BNB | DOWN | 0.63 | 0.76 | 1.00 |
| 12-12 19:38 | +15 | BNB | DOWN | 0.63 | 0.84 | 1.83 |
| 12-12 19:38 | +10 | BNB | DOWN | 0.63 | 0.76 | 1.00 |
| 12-12 19:38 | +5 | BNB | DOWN | 0.63 | 0.76 | 1.00 |
| 12-12 19:38 | +10 stop | DOGE | UP | 0.62 | 0.20 | -4.49 |
| 12-12 19:38 | +5 | DOGE | UP | 0.62 | 0.70 | 0.48 |
| 12-12 19:37 | +10 stop | XRP | UP | 0.58 | 0.23 | -3.81 |
| 12-12 19:37 | +10 stop | BTC | UP | 0.63 | 0.22 | -4.40 |
| 12-12 19:37 | +10 stop | SOL | DOWN | 0.56 | 0.87 | 2.84 |
| 12-12 19:35 | +5 | BNB | UP | 0.69 | 0.81 | 0.94 |
| 12-12 19:34 | +10 stop | XRP | DOWN | 0.54 | 0.36 | -2.14 |
| 12-12 19:33 | +10 stop | DOGE | DOWN | 0.56 | 0.34 | -2.54 |
| 12-12 19:33 | +15 | ZEC | DOWN | 0.62 | 0.87 | 2.25 |
| 12-12 19:33 | +10 stop | ETH | UP | 0.61 | 0.73 | 0.89 |
| 12-12 19:33 | +15 | ETH | UP | 0.61 | 0.79 | 1.51 |
| 12-12 19:33 | +10 | ETH | UP | 0.61 | 0.73 | 0.89 |
| 12-12 19:33 | +5 | ETH | UP | 0.61 | 0.66 | 0.17 |
| 12-12 19:33 | +10 stop | NEAR | DOWN | 0.60 | 0.81 | 1.82 |
| 12-12 19:33 | +10 stop | SOL | UP | 0.52 | 0.35 | -2.04 |
| 12-12 19:33 | +10 | SOL | UP | 0.52 | 0.84 | 2.92 |
| 12-12 19:33 | +5 | SOL | UP | 0.52 | 0.84 | 2.92 |
| 12-12 19:33 | +5 | BNB | UP | 0.60 | 0.69 | 0.58 |

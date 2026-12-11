# Range-Scalp Bot

*Updated Fri Dec 11 11:42 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 84562 | 73761 | 10801 (208) | 0 | $-22852.21 | -4.3% |
| **+10¢** | 62796 | 50151 | 12645 (261) | 0 | $-21585.30 | -5.5% |
| **+15¢** | 52561 | 38940 | 13621 (327) | 2 | $-19581.28 | -5.9% |
| **+20¢** | 46779 | 32455 | 14324 (404) | 3 | $-17660.89 | -6.0% |
| **+10¢ (15¢ stop)** | 102584 | 102307 | 277 (168) | 0 | $-37753.81 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-11 11:41 | +10 stop | DOGE | UP | 0.60 | 0.36 | -2.74 |
| 12-11 11:41 | +10 stop | ETH | DOWN | 0.69 | 0.84 | 1.25 |
| 12-11 11:41 | +20 | ETH | DOWN | 0.69 | open |  |
| 12-11 11:41 | +15 | ETH | DOWN | 0.69 | 0.84 | 1.25 |
| 12-11 11:41 | +10 | ETH | DOWN | 0.69 | 0.84 | 1.25 |
| 12-11 11:41 | +5 | ETH | DOWN | 0.69 | 0.76 | 0.42 |
| 12-11 11:41 | +10 stop | BTC | DOWN | 0.63 | 0.74 | 0.79 |
| 12-11 11:41 | +20 | BTC | DOWN | 0.63 | 0.89 | 2.36 |
| 12-11 11:41 | +15 | BTC | DOWN | 0.63 | 0.78 | 1.20 |
| 12-11 11:41 | +10 | BTC | DOWN | 0.63 | 0.74 | 0.79 |
| 12-11 11:41 | +5 | BTC | DOWN | 0.63 | 0.68 | 0.17 |
| 12-11 11:40 | +10 stop | ZEC | DOWN | 0.64 | 0.96 | 2.98 |
| 12-11 11:40 | +10 | ZEC | DOWN | 0.64 | 0.96 | 2.98 |
| 12-11 11:40 | +5 | ZEC | DOWN | 0.64 | 0.69 | 0.18 |
| 12-11 11:39 | +5 | BTC | DOWN | 0.61 | 0.66 | 0.17 |
| 12-11 11:38 | +10 stop | ZEC | UP | 0.59 | 0.26 | -3.61 |
| 12-11 11:38 | +10 stop | SOL | DOWN | 0.64 | 0.74 | 0.69 |
| 12-11 11:38 | +20 | SOL | DOWN | 0.64 | 0.85 | 1.84 |
| 12-11 11:38 | +15 | SOL | DOWN | 0.64 | 0.79 | 1.21 |
| 12-11 11:38 | +10 | SOL | DOWN | 0.64 | 0.74 | 0.69 |
| 12-11 11:38 | +5 | SOL | DOWN | 0.64 | 0.74 | 0.69 |
| 12-11 11:37 | +10 stop | DOGE | UP | 0.64 | 0.48 | -1.95 |
| 12-11 11:37 | +10 stop | BTC | DOWN | 0.55 | 0.66 | 0.76 |
| 12-11 11:37 | +20 | BTC | DOWN | 0.55 | 0.77 | 1.89 |
| 12-11 11:37 | +15 | BTC | DOWN | 0.55 | 0.74 | 1.58 |
| 12-11 11:37 | +10 | BTC | DOWN | 0.55 | 0.66 | 0.76 |
| 12-11 11:37 | +5 | BTC | DOWN | 0.55 | 0.64 | 0.55 |
| 12-11 11:37 | +10 stop | ZEC | DOWN | 0.55 | 0.38 | -2.05 |
| 12-11 11:37 | +10 | ZEC | DOWN | 0.55 | 0.73 | 1.48 |
| 12-11 11:37 | +5 | ZEC | DOWN | 0.55 | 0.73 | 1.48 |
| 12-11 11:37 | +10 stop | ETH | DOWN | 0.56 | 0.69 | 0.97 |
| 12-11 11:37 | +20 | ETH | DOWN | 0.56 | 0.82 | 2.31 |
| 12-11 11:37 | +15 | ETH | DOWN | 0.56 | 0.72 | 1.27 |
| 12-11 11:37 | +10 | ETH | DOWN | 0.56 | 0.69 | 0.97 |
| 12-11 11:37 | +5 | ETH | DOWN | 0.56 | 0.69 | 0.97 |
| 12-11 11:37 | +15 | BNB | DOWN | 0.61 | 0.77 | 1.30 |
| 12-11 11:37 | +10 | BNB | DOWN | 0.61 | 0.75 | 1.09 |
| 12-11 11:37 | +5 | BNB | DOWN | 0.61 | 0.66 | 0.17 |
| 12-11 11:37 | +10 stop | DOGE | DOWN | 0.41 | 0.55 | 1.05 |
| 12-11 11:36 | +5 | BNB | DOWN | 0.70 | 0.76 | 0.32 |

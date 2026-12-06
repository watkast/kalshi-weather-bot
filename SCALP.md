# Range-Scalp Bot

*Updated Sun Dec 06 18:57 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 80921 | 70583 | 10338 (184) | 4 | $-21956.54 | -4.3% |
| **+10¢** | 60156 | 48054 | 12102 (229) | 4 | $-20808.68 | -5.5% |
| **+15¢** | 50401 | 37375 | 13026 (291) | 3 | $-18737.39 | -5.9% |
| **+20¢** | 44853 | 31149 | 13704 (365) | 3 | $-16950.36 | -6.0% |
| **+10¢ (15¢ stop)** | 98284 | 98039 | 245 (146) | 1 | $-36286.70 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-06 18:57 | +5 | DOGE | UP | 0.67 | open |  |
| 12-06 18:57 | +10 stop | NEAR | UP | 0.65 | 0.17 | -5.06 |
| 12-06 18:57 | +10 | NEAR | UP | 0.65 | open |  |
| 12-06 18:57 | +5 | NEAR | UP | 0.66 | open |  |
| 12-06 18:56 | +10 stop | DOGE | UP | 0.67 | open |  |
| 12-06 18:56 | +5 | DOGE | UP | 0.60 | 0.67 | 0.37 |
| 12-06 18:56 | +10 stop | SOL | UP | 0.63 | 0.82 | 1.62 |
| 12-06 18:55 | +5 | DOGE | DOWN | 0.45 | 0.57 | 0.84 |
| 12-06 18:55 | +10 stop | DOGE | DOWN | 0.59 | 0.41 | -2.14 |
| 12-06 18:55 | +20 | DOGE | DOWN | 0.59 | open |  |
| 12-06 18:55 | +15 | DOGE | DOWN | 0.59 | open |  |
| 12-06 18:55 | +10 | DOGE | DOWN | 0.59 | open |  |
| 12-06 18:55 | +5 | DOGE | DOWN | 0.60 | 0.67 | 0.40 |
| 12-06 18:55 | +10 stop | NEAR | DOWN | 0.67 | 0.79 | 0.96 |
| 12-06 18:55 | +15 | NEAR | DOWN | 0.67 | open |  |
| 12-06 18:55 | +10 | NEAR | DOWN | 0.67 | 0.79 | 0.96 |
| 12-06 18:55 | +5 | NEAR | DOWN | 0.67 | 0.79 | 0.96 |
| 12-06 18:54 | +10 stop | SOL | DOWN | 0.59 | 0.43 | -1.95 |
| 12-06 18:53 | +10 stop | DOGE | DOWN | 0.67 | 0.80 | 1.02 |
| 12-06 18:53 | +10 | DOGE | DOWN | 0.67 | 0.80 | 1.02 |
| 12-06 18:53 | +5 | DOGE | DOWN | 0.67 | 0.80 | 1.02 |
| 12-06 18:52 | +10 stop | NEAR | DOWN | 0.64 | 0.78 | 1.06 |
| 12-06 18:52 | +15 | NEAR | DOWN | 0.64 | 0.80 | 1.31 |
| 12-06 18:52 | +10 | NEAR | DOWN | 0.64 | 0.78 | 1.10 |
| 12-06 18:52 | +5 | NEAR | DOWN | 0.64 | 0.69 | 0.18 |
| 12-06 18:51 | +10 stop | ETH | DOWN | 0.69 | 0.88 | 1.67 |
| 12-06 18:51 | +10 stop | HYPE | UP | 0.47 | 0.57 | 0.64 |
| 12-06 18:51 | +10 stop | SOL | UP | 0.67 | 0.47 | -2.34 |
| 12-06 18:51 | +10 stop | NEAR | DOWN | 0.62 | 0.73 | 0.79 |
| 12-06 18:51 | +15 | NEAR | DOWN | 0.62 | 0.78 | 1.30 |
| 12-06 18:51 | +10 | NEAR | DOWN | 0.62 | 0.73 | 0.79 |
| 12-06 18:51 | +5 | NEAR | DOWN | 0.62 | 0.73 | 0.79 |
| 12-06 18:51 | +5 | DOGE | DOWN | 0.67 | 0.74 | 0.40 |
| 12-06 18:51 | +5 | BNB | DOWN | 0.64 | 0.76 | 0.90 |
| 12-06 18:50 | +10 stop | BTC | DOWN | 0.69 | 0.81 | 0.94 |
| 12-06 18:50 | +10 | BTC | DOWN | 0.69 | 0.81 | 0.94 |
| 12-06 18:50 | +5 | BTC | DOWN | 0.69 | 0.74 | 0.21 |
| 12-06 18:50 | +5 | DOGE | DOWN | 0.65 | 0.72 | 0.39 |
| 12-06 18:49 | +5 | ETH | UP | 0.53 | open |  |
| 12-06 18:49 | +5 | BTC | DOWN | 0.65 | 0.71 | 0.29 |

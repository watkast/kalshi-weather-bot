# Range-Scalp Bot

*Updated Sun Dec 20 09:00 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 92975 | 81102 | 11873 (242) | 3 | $-24965.38 | -4.3% |
| **+10¢** | 68930 | 55038 | 13892 (299) | 2 | $-23574.06 | -5.4% |
| **+15¢** | 57694 | 42742 | 14952 (382) | 2 | $-21157.80 | -5.8% |
| **+20¢** | 51317 | 35597 | 15720 (466) | 3 | $-19069.56 | -5.9% |
| **+10¢ (15¢ stop)** | 112411 | 112088 | 323 (194) | 0 | $-40687.90 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-20 08:56 | +10 stop | HYPE | DOWN | 0.67 | 0.82 | 1.23 |
| 12-20 08:54 | +10 stop | ETH | UP | 0.59 | 0.75 | 1.29 |
| 12-20 08:53 | +10 stop | BTC | DOWN | 0.64 | 0.38 | -2.94 |
| 12-20 08:52 | +10 stop | XRP | DOWN | 0.61 | 0.32 | -3.23 |
| 12-20 08:52 | +10 stop | SOL | DOWN | 0.69 | 0.54 | -1.83 |
| 12-20 08:52 | +5 | XRP | DOWN | 0.61 | open |  |
| 12-20 08:52 | +10 stop | BNB | UP | 0.59 | 0.69 | 0.68 |
| 12-20 08:51 | +10 stop | DOGE | UP | 0.65 | 0.75 | 0.72 |
| 12-20 08:50 | +10 stop | SOL | DOWN | 0.69 | 0.52 | -2.03 |
| 12-20 08:49 | +10 stop | ETH | UP | 0.70 | 0.48 | -2.53 |
| 12-20 08:49 | +15 | ETH | UP | 0.70 | 0.87 | 1.47 |
| 12-20 08:49 | +10 | ETH | UP | 0.70 | 0.82 | 0.94 |
| 12-20 08:49 | +5 | ETH | UP | 0.69 | 0.75 | 0.31 |
| 12-20 08:49 | +10 stop | NEAR | UP | 0.56 | 0.27 | -3.22 |
| 12-20 08:49 | +10 stop | ZEC | DOWN | 0.61 | 0.79 | 1.51 |
| 12-20 08:48 | +10 stop | BNB | UP | 0.62 | 0.45 | -2.05 |
| 12-20 08:48 | +15 | BTC | UP | 0.66 | 0.86 | 1.75 |
| 12-20 08:48 | +5 | BTC | UP | 0.66 | 0.75 | 0.60 |
| 12-20 08:47 | +10 stop | BTC | UP | 0.54 | 0.38 | -1.95 |
| 12-20 08:47 | +10 | BTC | UP | 0.54 | 0.67 | 0.96 |
| 12-20 08:47 | +5 | BTC | UP | 0.54 | 0.63 | 0.55 |
| 12-20 08:47 | +10 stop | DOGE | UP | 0.58 | 0.71 | 0.97 |
| 12-20 08:47 | +10 stop | SOL | UP | 0.59 | 0.43 | -1.90 |
| 12-20 08:47 | +10 stop | ZEC | DOWN | 0.66 | 0.51 | -1.84 |
| 12-20 08:47 | +20 | ZEC | DOWN | 0.66 | open |  |
| 12-20 08:47 | +15 | ZEC | DOWN | 0.66 | 0.83 | 1.44 |
| 12-20 08:47 | +10 | ZEC | DOWN | 0.66 | 0.79 | 1.02 |
| 12-20 08:47 | +5 | ZEC | DOWN | 0.66 | 0.79 | 1.02 |
| 12-20 08:46 | +10 stop | BTC | UP | 0.45 | 0.58 | 0.94 |
| 12-20 08:46 | +20 | BTC | UP | 0.45 | 0.67 | 1.86 |
| 12-20 08:46 | +15 | BTC | UP | 0.45 | 0.63 | 1.45 |
| 12-20 08:46 | +10 | BTC | UP | 0.45 | 0.58 | 0.94 |
| 12-20 08:46 | +5 | BTC | UP | 0.45 | 0.58 | 0.94 |
| 12-20 08:46 | +10 stop | ETH | UP | 0.57 | 0.70 | 0.97 |
| 12-20 08:46 | +20 | ETH | UP | 0.57 | 0.82 | 2.21 |
| 12-20 08:46 | +15 | ETH | UP | 0.57 | 0.76 | 1.59 |
| 12-20 08:46 | +10 | ETH | UP | 0.57 | 0.70 | 0.97 |
| 12-20 08:46 | +5 | ETH | UP | 0.57 | 0.70 | 0.97 |
| 12-20 08:46 | +10 stop | BNB | DOWN | 0.58 | 0.39 | -2.25 |
| 12-20 08:46 | +20 | BNB | DOWN | 0.59 | open |  |

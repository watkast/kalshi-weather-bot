# Range-Scalp Bot

*Updated Sun Dec 27 00:44 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 102268 | 89249 | 13019 (268) | 4 | $-27240.89 | -4.2% |
| **+10¢** | 75630 | 60372 | 15258 (327) | 3 | $-25963.97 | -5.5% |
| **+15¢** | 63261 | 46871 | 16390 (410) | 3 | $-23162.96 | -5.8% |
| **+20¢** | 56279 | 39024 | 17255 (509) | 3 | $-20885.42 | -5.9% |
| **+10¢ (15¢ stop)** | 123111 | 122745 | 366 (219) | 0 | $-43792.15 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-27 00:39 | +10 stop | ETH | DOWN | 0.63 | 0.78 | 1.20 |
| 12-27 00:39 | +20 | ETH | DOWN | 0.63 | 0.87 | 2.15 |
| 12-27 00:39 | +10 | ETH | DOWN | 0.62 | 0.78 | 1.30 |
| 12-27 00:39 | +10 stop | BNB | DOWN | 0.57 | 0.73 | 1.28 |
| 12-27 00:39 | +20 | BNB | DOWN | 0.57 | 0.86 | 2.63 |
| 12-27 00:39 | +15 | BNB | DOWN | 0.57 | 0.73 | 1.28 |
| 12-27 00:39 | +10 | BNB | DOWN | 0.57 | 0.73 | 1.28 |
| 12-27 00:39 | +5 | BNB | DOWN | 0.57 | 0.64 | 0.35 |
| 12-27 00:35 | +20 | ETH | DOWN | 0.60 | 0.80 | 1.71 |
| 12-27 00:35 | +10 stop | SOL | DOWN | 0.60 | 0.73 | 0.99 |
| 12-27 00:35 | +10 | SOL | DOWN | 0.60 | 0.73 | 0.99 |
| 12-27 00:35 | +10 | BNB | DOWN | 0.66 | 0.76 | 0.71 |
| 12-27 00:35 | +5 | BNB | DOWN | 0.66 | 0.76 | 0.71 |
| 12-27 00:35 | +10 stop | ETH | DOWN | 0.69 | 0.80 | 0.83 |
| 12-27 00:35 | +15 | ETH | DOWN | 0.69 | 0.87 | 1.57 |
| 12-27 00:35 | +10 | ETH | DOWN | 0.69 | 0.80 | 0.83 |
| 12-27 00:35 | +5 | SOL | DOWN | 0.68 | 0.73 | 0.20 |
| 12-27 00:35 | +10 stop | XRP | DOWN | 0.68 | 0.80 | 0.92 |
| 12-27 00:34 | +10 stop | BNB | DOWN | 0.70 | 0.82 | 0.94 |
| 12-27 00:34 | +5 | DOGE | DOWN | 0.56 | 0.63 | 0.35 |
| 12-27 00:32 | +10 stop | BNB | UP | 0.62 | 0.44 | -2.11 |
| 12-27 00:32 | +10 stop | XRP | UP | 0.60 | 0.31 | -3.21 |
| 12-27 00:32 | +20 | XRP | UP | 0.60 | open |  |
| 12-27 00:32 | +15 | XRP | UP | 0.59 | open |  |
| 12-27 00:32 | +10 | XRP | UP | 0.60 | open |  |
| 12-27 00:32 | +5 | XRP | UP | 0.60 | open |  |
| 12-27 00:32 | +5 | ETH | UP | 0.62 | open |  |
| 12-27 00:32 | +10 stop | HYPE | UP | 0.56 | 0.37 | -2.25 |
| 12-27 00:32 | +10 | HYPE | UP | 0.56 | open |  |
| 12-27 00:32 | +5 | HYPE | UP | 0.56 | open |  |
| 12-27 00:32 | +5 | NEAR | UP | 0.69 | open |  |
| 12-27 00:32 | +10 stop | ETH | DOWN | 0.45 | 0.65 | 1.66 |
| 12-27 00:32 | +20 | ETH | DOWN | 0.46 | 0.70 | 2.07 |
| 12-27 00:32 | +15 | ETH | DOWN | 0.46 | 0.65 | 1.56 |
| 12-27 00:32 | +10 | ETH | DOWN | 0.46 | 0.65 | 1.56 |
| 12-27 00:32 | +5 | ETH | DOWN | 0.46 | 0.54 | 0.44 |
| 12-27 00:32 | +10 stop | HYPE | DOWN | 0.44 | 0.55 | 0.74 |
| 12-27 00:32 | +10 | HYPE | DOWN | 0.45 | 0.55 | 0.64 |
| 12-27 00:32 | +5 | HYPE | DOWN | 0.45 | 0.55 | 0.64 |
| 12-27 00:31 | +10 stop | BNB | DOWN | 0.57 | 0.38 | -2.25 |

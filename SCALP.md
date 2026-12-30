# Range-Scalp Bot

*Updated Wed Dec 30 05:01 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 106528 | 92947 | 13581 (281) | 1 | $-28521.98 | -4.3% |
| **+10¢** | 78753 | 62830 | 15923 (350) | 1 | $-27194.22 | -5.5% |
| **+15¢** | 65860 | 48742 | 17118 (440) | 1 | $-24394.39 | -5.9% |
| **+20¢** | 58610 | 40604 | 18006 (542) | 1 | $-21948.44 | -6.0% |
| **+10¢ (15¢ stop)** | 128160 | 127779 | 381 (229) | 1 | $-45311.15 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-30 05:01 | +10 stop | ZEC | UP | 0.70 | open |  |
| 12-30 05:01 | +20 | ZEC | UP | 0.67 | open |  |
| 12-30 05:01 | +15 | ZEC | UP | 0.67 | open |  |
| 12-30 05:01 | +10 | ZEC | UP | 0.67 | open |  |
| 12-30 05:01 | +5 | ZEC | UP | 0.67 | open |  |
| 12-30 04:59 | +10 stop | DOGE | UP | 0.59 | 0.26 | -3.61 |
| 12-30 04:57 | +10 stop | BNB | DOWN | 0.63 | 0.97 | 3.17 |
| 12-30 04:57 | +20 | BNB | DOWN | 0.62 | 0.97 | 3.27 |
| 12-30 04:57 | +15 | BNB | DOWN | 0.62 | 0.97 | 3.27 |
| 12-30 04:57 | +10 | BNB | DOWN | 0.63 | 0.97 | 3.18 |
| 12-30 04:57 | +5 | BNB | DOWN | 0.62 | 0.97 | 3.27 |
| 12-30 04:56 | +10 stop | ZEC | DOWN | 0.55 | 0.70 | 1.17 |
| 12-30 04:56 | +5 | ZEC | DOWN | 0.64 | 0.70 | 0.28 |
| 12-30 04:55 | +10 stop | ZEC | DOWN | 0.53 | 0.68 | 1.16 |
| 12-30 04:55 | +5 | ZEC | DOWN | 0.48 | 0.60 | 0.88 |
| 12-30 04:55 | +10 stop | ETH | DOWN | 0.65 | 0.45 | -2.34 |
| 12-30 04:55 | +10 | ETH | DOWN | 0.65 | 0.85 | 1.75 |
| 12-30 04:55 | +5 | ETH | DOWN | 0.65 | 0.85 | 1.75 |
| 12-30 04:55 | +10 stop | DOGE | UP | 0.66 | 0.76 | 0.71 |
| 12-30 04:54 | +10 stop | SOL | DOWN | 0.48 | 0.30 | -2.13 |
| 12-30 04:54 | +5 | SOL | DOWN | 0.48 | 0.56 | 0.44 |
| 12-30 04:53 | +10 stop | DOGE | DOWN | 0.56 | 0.38 | -2.15 |
| 12-30 04:53 | +10 stop | NEAR | UP | 0.71 | 0.83 | 0.95 |
| 12-30 04:53 | +20 | NEAR | UP | 0.71 | 0.93 | 1.98 |
| 12-30 04:53 | +15 | NEAR | UP | 0.71 | 0.91 | 1.78 |
| 12-30 04:53 | +10 | NEAR | UP | 0.71 | 0.83 | 0.95 |
| 12-30 04:53 | +5 | NEAR | UP | 0.71 | 0.83 | 0.95 |
| 12-30 04:53 | +10 stop | SOL | UP | 0.43 | 0.54 | 0.74 |
| 12-30 04:53 | +5 | SOL | UP | 0.43 | 0.54 | 0.74 |
| 12-30 04:52 | +10 stop | ETH | DOWN | 0.69 | 0.79 | 0.73 |
| 12-30 04:52 | +15 | ETH | DOWN | 0.69 | 0.85 | 1.36 |
| 12-30 04:52 | +10 | ETH | DOWN | 0.69 | 0.79 | 0.73 |
| 12-30 04:52 | +5 | ETH | DOWN | 0.69 | 0.76 | 0.42 |
| 12-30 04:52 | +10 stop | ZEC | UP | 0.59 | 0.39 | -2.33 |
| 12-30 04:52 | +10 stop | DOGE | UP | 0.69 | 0.47 | -2.53 |
| 12-30 04:52 | +10 stop | XRP | UP | 0.69 | 0.50 | -2.23 |
| 12-30 04:51 | +10 stop | BNB | DOWN | 0.57 | 0.75 | 1.48 |
| 12-30 04:51 | +15 | BNB | DOWN | 0.57 | 0.75 | 1.48 |
| 12-30 04:51 | +10 | BNB | DOWN | 0.59 | 0.75 | 1.29 |
| 12-30 04:51 | +5 | BNB | DOWN | 0.59 | 0.75 | 1.29 |

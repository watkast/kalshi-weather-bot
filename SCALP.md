# Range-Scalp Bot

*Updated Sun Dec 20 06:00 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 92765 | 80917 | 11848 (241) | 0 | $-24924.32 | -4.3% |
| **+10¢** | 68787 | 54927 | 13860 (298) | 0 | $-23511.62 | -5.4% |
| **+15¢** | 57577 | 42664 | 14913 (381) | 0 | $-21052.97 | -5.8% |
| **+20¢** | 51215 | 35536 | 15679 (465) | 0 | $-18953.52 | -5.9% |
| **+10¢ (15¢ stop)** | 112177 | 111854 | 323 (194) | 0 | $-40611.09 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-20 05:55 | +10 | SOL | UP | 0.71 | 0.83 | 0.95 |
| 12-20 05:55 | +5 | SOL | UP | 0.71 | 0.83 | 0.95 |
| 12-20 05:55 | +10 stop | SOL | UP | 0.71 | 0.83 | 0.95 |
| 12-20 05:55 | +15 | SOL | UP | 0.71 | 0.86 | 1.26 |
| 12-20 05:54 | +10 stop | BNB | UP | 0.64 | 0.75 | 0.75 |
| 12-20 05:54 | +20 | BNB | UP | 0.64 | 0.90 | 2.44 |
| 12-20 05:54 | +15 | BNB | UP | 0.64 | 0.90 | 2.44 |
| 12-20 05:54 | +10 | BNB | UP | 0.64 | 0.75 | 0.83 |
| 12-20 05:54 | +5 | BNB | UP | 0.64 | 0.72 | 0.52 |
| 12-20 05:54 | +10 stop | BTC | UP | 0.66 | 0.77 | 0.81 |
| 12-20 05:54 | +10 stop | NEAR | DOWN | 0.57 | 0.42 | -1.86 |
| 12-20 05:54 | +10 | NEAR | DOWN | 0.57 | yes | -5.88 |
| 12-20 05:54 | +5 | NEAR | DOWN | 0.56 | yes | -5.78 |
| 12-20 05:54 | +5 | ETH | DOWN | 0.50 | 0.67 | 1.36 |
| 12-20 05:54 | +10 stop | DOGE | DOWN | 0.54 | 0.64 | 0.65 |
| 12-20 05:54 | +10 stop | BTC | DOWN | 0.62 | 0.44 | -2.15 |
| 12-20 05:53 | +10 stop | SOL | DOWN | 0.70 | 0.46 | -2.73 |
| 12-20 05:52 | +10 stop | SOL | DOWN | 0.51 | 0.62 | 0.75 |
| 12-20 05:52 | +5 | NEAR | DOWN | 0.64 | 0.69 | 0.19 |
| 12-20 05:52 | +10 stop | DOGE | UP | 0.59 | 0.40 | -2.24 |
| 12-20 05:52 | +20 | BTC | DOWN | 0.60 | yes | -6.17 |
| 12-20 05:52 | +15 | BTC | DOWN | 0.60 | yes | -6.17 |
| 12-20 05:52 | +10 | ETH | DOWN | 0.57 | 0.67 | 0.66 |
| 12-20 05:51 | +10 stop | XRP | DOWN | 0.58 | 0.68 | 0.66 |
| 12-20 05:51 | +10 stop | ETH | DOWN | 0.63 | 0.31 | -3.52 |
| 12-20 05:51 | +10 stop | BNB | DOWN | 0.57 | 0.70 | 0.97 |
| 12-20 05:51 | +10 stop | BTC | DOWN | 0.65 | 0.45 | -2.34 |
| 12-20 05:51 | +10 | BTC | DOWN | 0.66 | yes | -6.76 |
| 12-20 05:51 | +5 | BTC | DOWN | 0.68 | yes | -6.96 |
| 12-20 05:50 | +10 stop | DOGE | UP | 0.60 | 0.43 | -2.05 |
| 12-20 05:50 | +10 stop | XRP | UP | 0.58 | 0.37 | -2.45 |
| 12-20 05:50 | +10 stop | ETH | UP | 0.59 | 0.42 | -2.05 |
| 12-20 05:50 | +10 stop | SOL | UP | 0.67 | 0.51 | -1.94 |
| 12-20 05:48 | +10 stop | BNB | UP | 0.66 | 0.41 | -2.83 |
| 12-20 05:48 | +10 stop | DOGE | DOWN | 0.57 | 0.40 | -2.05 |
| 12-20 05:48 | +10 | DOGE | DOWN | 0.57 | yes | -5.88 |
| 12-20 05:48 | +5 | DOGE | DOWN | 0.57 | 0.64 | 0.35 |
| 12-20 05:47 | +10 stop | XRP | DOWN | 0.63 | 0.42 | -2.45 |
| 12-20 05:47 | +10 | XRP | DOWN | 0.63 | yes | -6.47 |
| 12-20 05:47 | +10 stop | SOL | DOWN | 0.58 | 0.38 | -2.35 |

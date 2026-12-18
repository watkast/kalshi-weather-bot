# Range-Scalp Bot

*Updated Fri Dec 18 16:44 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 90183 | 78671 | 11512 (233) | 1 | $-24190.71 | -4.3% |
| **+10¢** | 66890 | 53429 | 13461 (289) | 0 | $-22719.12 | -5.4% |
| **+15¢** | 56005 | 41524 | 14481 (366) | 0 | $-20350.35 | -5.8% |
| **+20¢** | 49832 | 34605 | 15227 (449) | 0 | $-18262.86 | -5.8% |
| **+10¢ (15¢ stop)** | 109089 | 108782 | 307 (187) | 0 | $-39530.49 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-18 16:42 | +10 stop | BTC | DOWN | 0.56 | 0.28 | -3.13 |
| 12-18 16:42 | +5 | BTC | DOWN | 0.56 | open |  |
| 12-18 16:42 | +10 stop | ETH | DOWN | 0.29 | 0.56 | 2.37 |
| 12-18 16:42 | +20 | ETH | DOWN | 0.29 | 0.56 | 2.37 |
| 12-18 16:42 | +15 | ETH | DOWN | 0.30 | 0.56 | 2.27 |
| 12-18 16:42 | +10 | ETH | DOWN | 0.30 | 0.56 | 2.27 |
| 12-18 16:42 | +5 | ETH | DOWN | 0.30 | 0.56 | 2.27 |
| 12-18 16:40 | +10 stop | ZEC | DOWN | 0.58 | 0.79 | 1.80 |
| 12-18 16:39 | +10 stop | ZEC | UP | 0.67 | 0.47 | -2.33 |
| 12-18 16:38 | +10 stop | ZEC | UP | 0.58 | 0.73 | 1.18 |
| 12-18 16:37 | +5 | SOL | DOWN | 0.62 | 0.70 | 0.48 |
| 12-18 16:37 | +5 | HYPE | DOWN | 0.71 | 0.77 | 0.32 |
| 12-18 16:37 | +5 | SOL | DOWN | 0.63 | 0.68 | 0.17 |
| 12-18 16:36 | +10 stop | ZEC | UP | 0.68 | 0.47 | -2.44 |
| 12-18 16:36 | +10 stop | HYPE | DOWN | 0.60 | 0.44 | -1.95 |
| 12-18 16:36 | +15 | HYPE | DOWN | 0.60 | 0.77 | 1.40 |
| 12-18 16:36 | +10 | HYPE | DOWN | 0.60 | 0.72 | 0.88 |
| 12-18 16:36 | +5 | HYPE | DOWN | 0.59 | 0.68 | 0.57 |
| 12-18 16:34 | +10 stop | NEAR | DOWN | 0.71 | 0.82 | 0.84 |
| 12-18 16:34 | +5 | NEAR | DOWN | 0.71 | 0.82 | 0.84 |
| 12-18 16:34 | +5 | ZEC | DOWN | 0.56 | 0.62 | 0.25 |
| 12-18 16:34 | +10 stop | DOGE | DOWN | 0.69 | 0.82 | 1.04 |
| 12-18 16:33 | +10 stop | SOL | DOWN | 0.64 | 0.75 | 0.79 |
| 12-18 16:33 | +5 | NEAR | DOWN | 0.61 | 0.66 | 0.17 |
| 12-18 16:32 | +10 stop | ZEC | UP | 0.55 | 0.66 | 0.76 |
| 12-18 16:32 | +5 | ZEC | UP | 0.57 | 0.63 | 0.25 |
| 12-18 16:32 | +10 stop | NEAR | UP | 0.49 | 0.33 | -1.94 |
| 12-18 16:32 | +20 | NEAR | UP | 0.50 | 0.83 | 3.03 |
| 12-18 16:32 | +15 | NEAR | UP | 0.50 | 0.83 | 3.03 |
| 12-18 16:32 | +10 | NEAR | UP | 0.50 | 0.60 | 0.66 |
| 12-18 16:32 | +5 | NEAR | UP | 0.49 | 0.55 | 0.24 |
| 12-18 16:32 | +10 stop | ETH | DOWN | 0.71 | 0.85 | 1.16 |
| 12-18 16:32 | +20 | ETH | DOWN | 0.71 | 0.93 | 1.98 |
| 12-18 16:32 | +15 | ETH | DOWN | 0.71 | 0.87 | 1.37 |
| 12-18 16:32 | +10 | ETH | DOWN | 0.71 | 0.85 | 1.16 |
| 12-18 16:32 | +5 | ETH | DOWN | 0.71 | 0.85 | 1.16 |
| 12-18 16:32 | +10 stop | DOGE | DOWN | 0.58 | 0.70 | 0.87 |
| 12-18 16:32 | +10 stop | BTC | DOWN | 0.70 | 0.81 | 0.84 |
| 12-18 16:32 | +10 stop | HYPE | DOWN | 0.62 | 0.74 | 0.89 |
| 12-18 16:32 | +20 | HYPE | DOWN | 0.62 | 0.86 | 2.14 |

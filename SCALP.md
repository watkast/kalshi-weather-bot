# Range-Scalp Bot

*Updated Thu Dec 17 02:54 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 87977 | 76713 | 11264 (224) | 2 | $-23854.49 | -4.3% |
| **+10¢** | 65300 | 52139 | 13161 (279) | 2 | $-22383.53 | -5.5% |
| **+15¢** | 54655 | 40489 | 14166 (353) | 3 | $-20182.99 | -5.9% |
| **+20¢** | 48641 | 33740 | 14901 (433) | 3 | $-18225.97 | -6.0% |
| **+10¢ (15¢ stop)** | 106527 | 106227 | 300 (182) | 0 | $-38809.56 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-17 02:53 | +10 stop | HYPE | UP | 0.68 | 0.79 | 0.82 |
| 12-17 02:53 | +20 | HYPE | UP | 0.68 | open |  |
| 12-17 02:53 | +15 | HYPE | UP | 0.68 | open |  |
| 12-17 02:53 | +10 | HYPE | UP | 0.68 | 0.79 | 0.82 |
| 12-17 02:53 | +5 | HYPE | UP | 0.68 | 0.79 | 0.82 |
| 12-17 02:51 | +10 | HYPE | UP | 0.59 | 0.72 | 0.98 |
| 12-17 02:51 | +5 | HYPE | UP | 0.59 | 0.68 | 0.57 |
| 12-17 02:51 | +10 stop | HYPE | UP | 0.61 | 0.72 | 0.78 |
| 12-17 02:49 | +10 stop | HYPE | DOWN | 0.62 | 0.47 | -1.85 |
| 12-17 02:48 | +10 stop | DOGE | DOWN | 0.64 | 0.79 | 1.21 |
| 12-17 02:48 | +5 | NEAR | DOWN | 0.71 | 0.85 | 1.16 |
| 12-17 02:48 | +10 stop | ZEC | DOWN | 0.58 | 0.78 | 1.69 |
| 12-17 02:47 | +10 stop | DOGE | UP | 0.55 | 0.38 | -2.05 |
| 12-17 02:47 | +20 | DOGE | UP | 0.55 | open |  |
| 12-17 02:47 | +15 | DOGE | UP | 0.55 | open |  |
| 12-17 02:47 | +10 | DOGE | UP | 0.55 | open |  |
| 12-17 02:47 | +5 | DOGE | UP | 0.55 | open |  |
| 12-17 02:46 | +10 stop | HYPE | UP | 0.54 | 0.34 | -2.34 |
| 12-17 02:46 | +20 | HYPE | UP | 0.53 | 0.74 | 1.78 |
| 12-17 02:46 | +15 | HYPE | UP | 0.53 | 0.68 | 1.16 |
| 12-17 02:46 | +10 | HYPE | UP | 0.53 | 0.66 | 0.96 |
| 12-17 02:46 | +5 | HYPE | UP | 0.53 | 0.66 | 0.96 |
| 12-17 02:46 | +10 stop | ZEC | UP | 0.62 | 0.43 | -2.25 |
| 12-17 02:46 | +20 | ZEC | UP | 0.62 | open |  |
| 12-17 02:46 | +15 | ZEC | UP | 0.62 | open |  |
| 12-17 02:46 | +10 | ZEC | UP | 0.62 | open |  |
| 12-17 02:46 | +5 | ZEC | UP | 0.62 | open |  |
| 12-17 02:46 | +10 stop | XRP | DOWN | 0.69 | 0.79 | 0.73 |
| 12-17 02:46 | +20 | XRP | DOWN | 0.69 | 0.91 | 1.98 |
| 12-17 02:46 | +15 | XRP | DOWN | 0.69 | 0.84 | 1.25 |
| 12-17 02:46 | +10 | XRP | DOWN | 0.69 | 0.79 | 0.73 |
| 12-17 02:46 | +5 | XRP | DOWN | 0.69 | 0.75 | 0.31 |
| 12-17 02:45 | +10 stop | BNB | DOWN | 0.70 | 0.80 | 0.73 |
| 12-17 02:45 | +20 | BNB | DOWN | 0.70 | 0.92 | 2.00 |
| 12-17 02:45 | +15 | BNB | DOWN | 0.70 | 0.87 | 1.47 |
| 12-17 02:45 | +10 | BNB | DOWN | 0.70 | 0.80 | 0.73 |
| 12-17 02:45 | +5 | BNB | DOWN | 0.70 | 0.76 | 0.32 |
| 12-17 02:45 | +10 stop | ETH | DOWN | 0.62 | 0.73 | 0.79 |
| 12-17 02:45 | +20 | ETH | DOWN | 0.62 | 0.84 | 1.93 |
| 12-17 02:45 | +15 | ETH | DOWN | 0.62 | 0.79 | 1.41 |

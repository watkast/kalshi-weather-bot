# Range-Scalp Bot

*Updated Tue Dec 22 11:44 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 95971 | 83718 | 12253 (251) | 4 | $-25773.61 | -4.3% |
| **+10¢** | 71057 | 56721 | 14336 (307) | 5 | $-24421.83 | -5.5% |
| **+15¢** | 59475 | 44052 | 15423 (391) | 5 | $-21898.98 | -5.9% |
| **+20¢** | 52883 | 36664 | 16219 (481) | 6 | $-19738.11 | -6.0% |
| **+10¢ (15¢ stop)** | 115866 | 115529 | 337 (202) | 0 | $-41861.81 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-22 11:42 | +10 stop | HYPE | UP | 0.59 | 0.92 | 2.99 |
| 12-22 11:41 | +10 stop | HYPE | DOWN | 0.40 | 0.57 | 1.35 |
| 12-22 11:40 | +10 stop | DOGE | UP | 0.70 | 0.45 | -2.84 |
| 12-22 11:40 | +5 | DOGE | UP | 0.70 | open |  |
| 12-22 11:40 | +10 stop | HYPE | UP | 0.66 | 0.38 | -3.13 |
| 12-22 11:40 | +15 | HYPE | UP | 0.66 | 0.92 | 2.34 |
| 12-22 11:40 | +10 | HYPE | UP | 0.67 | 0.92 | 2.24 |
| 12-22 11:40 | +5 | HYPE | UP | 0.67 | 0.92 | 2.24 |
| 12-22 11:40 | +10 stop | XRP | UP | 0.59 | 0.43 | -2.00 |
| 12-22 11:40 | +10 stop | SOL | DOWN | 0.64 | 0.83 | 1.63 |
| 12-22 11:39 | +10 stop | XRP | DOWN | 0.41 | 0.61 | 1.66 |
| 12-22 11:39 | +10 stop | BNB | UP | 0.55 | 0.72 | 1.37 |
| 12-22 11:39 | +15 | BNB | UP | 0.55 | 0.72 | 1.37 |
| 12-22 11:39 | +10 | BNB | UP | 0.55 | 0.72 | 1.37 |
| 12-22 11:39 | +5 | BNB | UP | 0.55 | 0.72 | 1.37 |
| 12-22 11:39 | +10 stop | BTC | UP | 0.51 | 0.32 | -2.24 |
| 12-22 11:39 | +5 | BTC | UP | 0.51 | 0.58 | 0.34 |
| 12-22 11:39 | +10 stop | DOGE | UP | 0.54 | 0.76 | 1.89 |
| 12-22 11:37 | +10 stop | BTC | DOWN | 0.47 | 0.31 | -1.93 |
| 12-22 11:37 | +10 stop | BNB | UP | 0.69 | 0.85 | 1.36 |
| 12-22 11:37 | +20 | BNB | UP | 0.69 | open |  |
| 12-22 11:37 | +10 | BNB | UP | 0.68 | 0.85 | 1.45 |
| 12-22 11:37 | +5 | BNB | UP | 0.68 | 0.85 | 1.45 |
| 12-22 11:35 | +10 stop | SOL | DOWN | 0.61 | 0.74 | 0.99 |
| 12-22 11:35 | +10 stop | XRP | DOWN | 0.60 | 0.45 | -1.85 |
| 12-22 11:35 | +10 stop | DOGE | DOWN | 0.56 | 0.41 | -1.85 |
| 12-22 11:35 | +5 | ETH | UP | 0.64 | 0.72 | 0.48 |
| 12-22 11:35 | +10 stop | BNB | UP | 0.70 | 0.81 | 0.84 |
| 12-22 11:35 | +15 | BNB | UP | 0.70 | 0.85 | 1.26 |
| 12-22 11:35 | +10 | BNB | UP | 0.70 | 0.81 | 0.84 |
| 12-22 11:35 | +5 | BNB | UP | 0.70 | 0.79 | 0.63 |
| 12-22 11:34 | +10 stop | XRP | UP | 0.54 | 0.33 | -2.44 |
| 12-22 11:34 | +10 stop | HYPE | UP | 0.64 | 0.76 | 0.90 |
| 12-22 11:34 | +10 stop | DOGE | UP | 0.58 | 0.43 | -1.86 |
| 12-22 11:33 | +10 stop | BTC | DOWN | 0.59 | 0.41 | -2.14 |
| 12-22 11:33 | +10 stop | NEAR | UP | 0.58 | 0.34 | -2.74 |
| 12-22 11:33 | +10 | BNB | UP | 0.57 | 0.71 | 1.07 |
| 12-22 11:33 | +5 | BNB | UP | 0.57 | 0.71 | 1.07 |
| 12-22 11:33 | +10 stop | XRP | DOWN | 0.56 | 0.40 | -1.91 |
| 12-22 11:32 | +5 | ETH | UP | 0.68 | 0.73 | 0.20 |

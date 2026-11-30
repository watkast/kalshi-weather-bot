# Range-Scalp Bot

*Updated Mon Nov 30 14:36 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 76534 | 66734 | 9800 (172) | 0 | $-20897.27 | -4.3% |
| **+10¢** | 56991 | 45547 | 11444 (219) | 0 | $-19542.89 | -5.5% |
| **+15¢** | 47728 | 35412 | 12316 (279) | 0 | $-17525.12 | -5.9% |
| **+20¢** | 42472 | 29515 | 12957 (348) | 0 | $-15847.42 | -5.9% |
| **+10¢ (15¢ stop)** | 93208 | 92979 | 229 (138) | 0 | $-34593.92 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 11-30 14:27 | +10 stop | BTC | UP | 0.54 | 0.64 | 0.65 |
| 11-30 14:26 | +10 stop | XRP | UP | 0.39 | 0.56 | 1.35 |
| 11-30 14:24 | +10 stop | BTC | UP | 0.68 | 0.84 | 1.34 |
| 11-30 14:21 | +10 stop | XRP | UP | 0.61 | 0.77 | 1.30 |
| 11-30 14:20 | +10 stop | HYPE | DOWN | 0.56 | 0.38 | -2.20 |
| 11-30 14:20 | +10 stop | NEAR | UP | 0.63 | 0.73 | 0.69 |
| 11-30 14:20 | +10 stop | BTC | UP | 0.60 | 0.71 | 0.78 |
| 11-30 14:20 | +10 stop | ETH | UP | 0.65 | 0.76 | 0.81 |
| 11-30 14:20 | +10 stop | ZEC | UP | 0.71 | 0.82 | 0.84 |
| 11-30 14:20 | +20 | ZEC | UP | 0.71 | 0.91 | 1.80 |
| 11-30 14:20 | +15 | ZEC | UP | 0.71 | 0.88 | 1.47 |
| 11-30 14:20 | +10 | ZEC | UP | 0.70 | 0.82 | 0.94 |
| 11-30 14:20 | +5 | ZEC | UP | 0.68 | 0.73 | 0.20 |
| 11-30 14:19 | +10 stop | SOL | UP | 0.70 | 0.82 | 0.94 |
| 11-30 14:19 | +10 stop | DOGE | UP | 0.69 | 0.79 | 0.73 |
| 11-30 14:19 | +10 stop | HYPE | DOWN | 0.66 | 0.41 | -2.83 |
| 11-30 14:19 | +20 | HYPE | DOWN | 0.66 | yes | -6.76 |
| 11-30 14:19 | +15 | HYPE | DOWN | 0.66 | yes | -6.76 |
| 11-30 14:19 | +10 | HYPE | DOWN | 0.66 | yes | -6.76 |
| 11-30 14:19 | +5 | HYPE | DOWN | 0.66 | yes | -6.76 |
| 11-30 14:17 | +10 stop | BTC | DOWN | 0.65 | 0.45 | -2.34 |
| 11-30 14:17 | +20 | BTC | DOWN | 0.65 | yes | -6.66 |
| 11-30 14:17 | +15 | BTC | DOWN | 0.65 | yes | -6.66 |
| 11-30 14:17 | +10 | BTC | DOWN | 0.65 | yes | -6.66 |
| 11-30 14:17 | +5 | BTC | DOWN | 0.65 | yes | -6.66 |
| 11-30 14:17 | +5 | XRP | DOWN | 0.70 | 0.85 | 1.26 |
| 11-30 14:17 | +10 stop | BNB | DOWN | 0.63 | 0.48 | -1.87 |
| 11-30 14:17 | +20 | BNB | DOWN | 0.64 | yes | -6.57 |
| 11-30 14:17 | +15 | BNB | DOWN | 0.64 | yes | -6.57 |
| 11-30 14:17 | +10 | BNB | DOWN | 0.61 | yes | -6.29 |
| 11-30 14:17 | +5 | BNB | DOWN | 0.61 | yes | -6.29 |
| 11-30 14:17 | +10 stop | DOGE | DOWN | 0.64 | 0.43 | -2.45 |
| 11-30 14:17 | +20 | DOGE | DOWN | 0.64 | yes | -6.57 |
| 11-30 14:17 | +15 | DOGE | DOWN | 0.64 | yes | -6.57 |
| 11-30 14:17 | +10 | DOGE | DOWN | 0.64 | yes | -6.57 |
| 11-30 14:17 | +5 | DOGE | DOWN | 0.64 | yes | -6.57 |
| 11-30 14:16 | +10 stop | ETH | DOWN | 0.67 | 0.52 | -1.84 |
| 11-30 14:16 | +20 | ETH | DOWN | 0.67 | yes | -6.86 |
| 11-30 14:16 | +15 | ETH | DOWN | 0.67 | yes | -6.86 |
| 11-30 14:16 | +10 | ETH | DOWN | 0.67 | yes | -6.86 |

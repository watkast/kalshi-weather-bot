# Range-Scalp Bot

*Updated Thu Dec 17 17:28 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 88601 | 77266 | 11335 (229) | 2 | $-23943.26 | -4.3% |
| **+10¢** | 65743 | 52499 | 13244 (284) | 4 | $-22465.66 | -5.4% |
| **+15¢** | 55034 | 40780 | 14254 (361) | 5 | $-20190.22 | -5.8% |
| **+20¢** | 48978 | 33988 | 14990 (442) | 5 | $-18180.48 | -5.9% |
| **+10¢ (15¢ stop)** | 107277 | 106973 | 304 (185) | 0 | $-39052.12 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-17 17:27 | +10 stop | DOGE | UP | 0.49 | 0.60 | 0.80 |
| 12-17 17:27 | +15 | DOGE | UP | 0.48 | open |  |
| 12-17 17:27 | +10 | DOGE | UP | 0.48 | 0.60 | 0.85 |
| 12-17 17:27 | +5 | DOGE | UP | 0.48 | 0.60 | 0.85 |
| 12-17 17:26 | +10 stop | ZEC | UP | 0.43 | 0.66 | 1.96 |
| 12-17 17:26 | +10 stop | SOL | UP | 0.61 | 0.45 | -1.95 |
| 12-17 17:26 | +5 | ZEC | DOWN | 0.34 | 0.58 | 2.06 |
| 12-17 17:25 | +10 stop | NEAR | DOWN | 0.43 | 0.64 | 1.75 |
| 12-17 17:25 | +5 | NEAR | DOWN | 0.45 | 0.64 | 1.55 |
| 12-17 17:25 | +10 stop | ZEC | DOWN | 0.61 | 0.33 | -3.12 |
| 12-17 17:25 | +10 stop | SOL | DOWN | 0.70 | 0.47 | -2.63 |
| 12-17 17:25 | +10 stop | DOGE | UP | 0.57 | 0.68 | 0.76 |
| 12-17 17:25 | +15 | DOGE | UP | 0.57 | 0.72 | 1.17 |
| 12-17 17:25 | +10 | DOGE | UP | 0.57 | 0.68 | 0.76 |
| 12-17 17:25 | +5 | DOGE | UP | 0.59 | 0.68 | 0.60 |
| 12-17 17:24 | +10 stop | XRP | UP | 0.67 | 0.51 | -1.94 |
| 12-17 17:24 | +20 | XRP | UP | 0.67 | 0.95 | 2.56 |
| 12-17 17:24 | +15 | XRP | UP | 0.67 | 0.82 | 1.23 |
| 12-17 17:24 | +10 | XRP | UP | 0.67 | 0.82 | 1.23 |
| 12-17 17:24 | +5 | XRP | UP | 0.67 | 0.82 | 1.23 |
| 12-17 17:24 | +10 stop | NEAR | UP | 0.50 | 0.65 | 1.16 |
| 12-17 17:24 | +5 | NEAR | UP | 0.50 | 0.65 | 1.16 |
| 12-17 17:24 | +10 stop | SOL | UP | 0.55 | 0.37 | -2.15 |
| 12-17 17:24 | +10 stop | ZEC | UP | 0.64 | 0.44 | -2.39 |
| 12-17 17:23 | +10 stop | HYPE | UP | 0.62 | 0.33 | -3.23 |
| 12-17 17:22 | +10 stop | HYPE | DOWN | 0.66 | 0.34 | -3.52 |
| 12-17 17:22 | +20 | HYPE | DOWN | 0.66 | open |  |
| 12-17 17:22 | +10 | HYPE | DOWN | 0.66 | open |  |
| 12-17 17:22 | +5 | HYPE | DOWN | 0.66 | open |  |
| 12-17 17:22 | +10 stop | DOGE | UP | 0.68 | 0.81 | 1.03 |
| 12-17 17:21 | +10 stop | BNB | UP | 0.67 | 0.80 | 1.02 |
| 12-17 17:21 | +5 | BNB | UP | 0.67 | 0.80 | 1.02 |
| 12-17 17:21 | +10 stop | XRP | UP | 0.60 | 0.77 | 1.40 |
| 12-17 17:21 | +5 | SOL | DOWN | 0.69 | 0.88 | 1.67 |
| 12-17 17:20 | +15 | HYPE | DOWN | 0.71 | open |  |
| 12-17 17:20 | +10 | HYPE | DOWN | 0.71 | 0.82 | 0.85 |
| 12-17 17:20 | +10 stop | ETH | DOWN | 0.57 | 0.34 | -2.64 |
| 12-17 17:20 | +10 stop | ZEC | DOWN | 0.47 | 0.32 | -1.84 |
| 12-17 17:20 | +10 stop | DOGE | DOWN | 0.49 | 0.34 | -1.84 |
| 12-17 17:20 | +5 | HYPE | DOWN | 0.71 | 0.77 | 0.32 |

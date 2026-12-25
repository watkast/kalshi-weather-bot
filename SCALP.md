# Range-Scalp Bot

*Updated Fri Dec 25 00:42 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 99392 | 86698 | 12694 (258) | 5 | $-26777.40 | -4.3% |
| **+10¢** | 73549 | 58686 | 14863 (315) | 6 | $-25464.64 | -5.5% |
| **+15¢** | 61549 | 45576 | 15973 (399) | 6 | $-22757.61 | -5.9% |
| **+20¢** | 54736 | 37931 | 16805 (495) | 6 | $-20542.66 | -6.0% |
| **+10¢ (15¢ stop)** | 119789 | 119437 | 352 (209) | 1 | $-43016.66 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-25 00:41 | +10 stop | DOGE | UP | 0.62 | open |  |
| 12-25 00:40 | +5 | BNB | DOWN | 0.55 | open |  |
| 12-25 00:40 | +10 | DOGE | DOWN | 0.66 | open |  |
| 12-25 00:40 | +10 stop | ZEC | DOWN | 0.58 | 0.29 | -3.23 |
| 12-25 00:40 | +10 stop | BNB | DOWN | 0.55 | 0.20 | -3.80 |
| 12-25 00:40 | +10 stop | DOGE | DOWN | 0.70 | 0.39 | -3.42 |
| 12-25 00:40 | +5 | DOGE | DOWN | 0.70 | open |  |
| 12-25 00:39 | +10 stop | HYPE | UP | 0.54 | 0.35 | -2.24 |
| 12-25 00:39 | +20 | HYPE | UP | 0.55 | 0.77 | 1.89 |
| 12-25 00:39 | +15 | HYPE | UP | 0.55 | 0.77 | 1.89 |
| 12-25 00:39 | +10 | HYPE | UP | 0.55 | 0.66 | 0.76 |
| 12-25 00:39 | +5 | HYPE | UP | 0.55 | 0.66 | 0.76 |
| 12-25 00:39 | +10 stop | ZEC | UP | 0.54 | 0.32 | -2.54 |
| 12-25 00:38 | +10 stop | DOGE | DOWN | 0.48 | 0.58 | 0.64 |
| 12-25 00:37 | +10 stop | DOGE | UP | 0.54 | 0.38 | -1.95 |
| 12-25 00:37 | +10 stop | HYPE | DOWN | 0.38 | 0.56 | 1.45 |
| 12-25 00:37 | +10 stop | NEAR | UP | 0.65 | 0.81 | 1.33 |
| 12-25 00:37 | +10 | NEAR | UP | 0.65 | 0.81 | 1.33 |
| 12-25 00:37 | +5 | NEAR | UP | 0.64 | 0.81 | 1.42 |
| 12-25 00:37 | +10 stop | ZEC | UP | 0.67 | 0.50 | -2.04 |
| 12-25 00:37 | +10 stop | BNB | UP | 0.70 | 0.41 | -3.22 |
| 12-25 00:36 | +10 stop | DOGE | DOWN | 0.61 | 0.43 | -2.15 |
| 12-25 00:36 | +10 stop | BTC | UP | 0.64 | 0.74 | 0.69 |
| 12-25 00:36 | +10 stop | HYPE | DOWN | 0.70 | 0.54 | -1.93 |
| 12-25 00:36 | +10 stop | NEAR | UP | 0.50 | 0.62 | 0.85 |
| 12-25 00:36 | +10 | NEAR | UP | 0.50 | 0.62 | 0.85 |
| 12-25 00:36 | +5 | NEAR | UP | 0.50 | 0.57 | 0.34 |
| 12-25 00:35 | +10 stop | ZEC | UP | 0.68 | 0.47 | -2.44 |
| 12-25 00:35 | +15 | ZEC | UP | 0.68 | open |  |
| 12-25 00:35 | +10 | ZEC | UP | 0.69 | open |  |
| 12-25 00:35 | +5 | ZEC | UP | 0.69 | 0.74 | 0.21 |
| 12-25 00:34 | +10 stop | DOGE | UP | 0.66 | 0.50 | -1.94 |
| 12-25 00:34 | +10 stop | HYPE | UP | 0.52 | 0.35 | -2.04 |
| 12-25 00:34 | +10 | HYPE | UP | 0.52 | 0.62 | 0.65 |
| 12-25 00:34 | +5 | NEAR | UP | 0.59 | 0.71 | 0.88 |
| 12-25 00:33 | +10 stop | NEAR | UP | 0.59 | 0.71 | 0.88 |
| 12-25 00:33 | +10 stop | HYPE | DOWN | 0.45 | 0.61 | 1.26 |
| 12-25 00:33 | +10 | HYPE | DOWN | 0.45 | 0.61 | 1.26 |
| 12-25 00:32 | +5 | HYPE | UP | 0.60 | 0.71 | 0.78 |
| 12-25 00:32 | +5 | NEAR | UP | 0.60 | 0.65 | 0.17 |

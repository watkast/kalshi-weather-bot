# Range-Scalp Bot

*Updated Mon Dec 21 11:43 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 94794 | 82685 | 12109 (247) | 3 | $-25467.01 | -4.3% |
| **+10¢** | 70228 | 56063 | 14165 (304) | 3 | $-24101.37 | -5.5% |
| **+15¢** | 58762 | 43527 | 15235 (385) | 3 | $-21616.98 | -5.9% |
| **+20¢** | 52270 | 36252 | 16018 (472) | 3 | $-19448.42 | -5.9% |
| **+10¢ (15¢ stop)** | 114516 | 114188 | 328 (198) | 0 | $-41407.09 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-21 11:43 | +15 | HYPE | DOWN | 0.56 | 0.74 | 1.48 |
| 12-21 11:43 | +10 | HYPE | DOWN | 0.56 | 0.69 | 0.97 |
| 12-21 11:43 | +10 stop | HYPE | DOWN | 0.57 | 0.69 | 0.87 |
| 12-21 11:43 | +5 | HYPE | DOWN | 0.57 | 0.69 | 0.87 |
| 12-21 11:42 | +10 stop | DOGE | DOWN | 0.63 | 0.76 | 1.00 |
| 12-21 11:42 | +10 stop | HYPE | UP | 0.38 | 0.57 | 1.55 |
| 12-21 11:42 | +5 | HYPE | UP | 0.38 | 0.57 | 1.55 |
| 12-21 11:42 | +10 stop | SOL | UP | 0.66 | 0.85 | 1.65 |
| 12-21 11:41 | +10 stop | ZEC | DOWN | 0.69 | 0.91 | 2.01 |
| 12-21 11:41 | +5 | DOGE | UP | 0.57 | open |  |
| 12-21 11:41 | +10 stop | ETH | DOWN | 0.69 | 0.84 | 1.25 |
| 12-21 11:41 | +10 stop | ZEC | DOWN | 0.48 | 0.58 | 0.64 |
| 12-21 11:40 | +5 | DOGE | UP | 0.61 | 0.67 | 0.27 |
| 12-21 11:40 | +10 stop | BTC | DOWN | 0.56 | 0.31 | -2.83 |
| 12-21 11:39 | +10 stop | ETH | UP | 0.61 | 0.32 | -3.23 |
| 12-21 11:39 | +10 stop | ZEC | UP | 0.49 | 0.61 | 0.85 |
| 12-21 11:39 | +10 stop | DOGE | UP | 0.64 | 0.46 | -2.12 |
| 12-21 11:39 | +5 | DOGE | UP | 0.63 | 0.68 | 0.17 |
| 12-21 11:39 | +5 | BNB | UP | 0.69 | 0.78 | 0.62 |
| 12-21 11:38 | +10 stop | BTC | DOWN | 0.63 | 0.48 | -1.85 |
| 12-21 11:38 | +10 | BTC | DOWN | 0.63 | open |  |
| 12-21 11:38 | +5 | BTC | DOWN | 0.63 | open |  |
| 12-21 11:38 | +5 | DOGE | DOWN | 0.48 | 0.59 | 0.75 |
| 12-21 11:38 | +5 | NEAR | DOWN | 0.50 | 0.64 | 1.05 |
| 12-21 11:38 | +10 stop | ETH | DOWN | 0.58 | 0.39 | -2.25 |
| 12-21 11:38 | +10 stop | HYPE | UP | 0.64 | 0.77 | 1.00 |
| 12-21 11:38 | +10 stop | ZEC | DOWN | 0.66 | 0.50 | -1.94 |
| 12-21 11:38 | +10 stop | SOL | DOWN | 0.62 | 0.47 | -1.85 |
| 12-21 11:38 | +20 | SOL | DOWN | 0.62 | open |  |
| 12-21 11:38 | +15 | SOL | DOWN | 0.62 | open |  |
| 12-21 11:38 | +10 | SOL | DOWN | 0.62 | open |  |
| 12-21 11:38 | +5 | SOL | DOWN | 0.62 | open |  |
| 12-21 11:38 | +10 stop | XRP | UP | 0.62 | 0.73 | 0.79 |
| 12-21 11:38 | +20 | XRP | UP | 0.62 | 0.86 | 2.14 |
| 12-21 11:38 | +15 | XRP | UP | 0.62 | 0.86 | 2.14 |
| 12-21 11:38 | +10 | XRP | UP | 0.62 | 0.73 | 0.79 |
| 12-21 11:38 | +5 | XRP | UP | 0.62 | 0.67 | 0.17 |
| 12-21 11:37 | +10 stop | DOGE | DOWN | 0.58 | 0.41 | -2.05 |
| 12-21 11:37 | +10 | DOGE | DOWN | 0.54 | 0.76 | 1.89 |
| 12-21 11:37 | +5 | DOGE | DOWN | 0.54 | 0.60 | 0.25 |

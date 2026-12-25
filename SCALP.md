# Range-Scalp Bot

*Updated Fri Dec 25 07:24 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 99713 | 86972 | 12741 (262) | 1 | $-26865.25 | -4.3% |
| **+10¢** | 73789 | 58875 | 14914 (319) | 1 | $-25538.72 | -5.5% |
| **+15¢** | 61749 | 45723 | 16026 (402) | 1 | $-22827.46 | -5.9% |
| **+20¢** | 54919 | 38057 | 16862 (498) | 2 | $-20611.05 | -6.0% |
| **+10¢ (15¢ stop)** | 120159 | 119804 | 355 (212) | 2 | $-43070.00 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-25 07:24 | +10 stop | ETH | DOWN | 0.71 | open |  |
| 12-25 07:24 | +10 stop | ZEC | UP | 0.68 | open |  |
| 12-25 07:24 | +20 | ZEC | UP | 0.68 | open |  |
| 12-25 07:24 | +15 | ZEC | UP | 0.68 | open |  |
| 12-25 07:24 | +10 | ZEC | UP | 0.68 | open |  |
| 12-25 07:24 | +5 | ZEC | UP | 0.68 | open |  |
| 12-25 07:23 | +10 stop | ETH | UP | 0.41 | 0.55 | 1.05 |
| 12-25 07:22 | +10 stop | SOL | DOWN | 0.60 | 0.70 | 0.68 |
| 12-25 07:22 | +5 | SOL | DOWN | 0.60 | 0.70 | 0.68 |
| 12-25 07:22 | +10 stop | BTC | DOWN | 0.49 | 0.59 | 0.65 |
| 12-25 07:22 | +10 stop | DOGE | UP | 0.55 | 0.31 | -2.73 |
| 12-25 07:20 | +10 stop | BTC | UP | 0.44 | 0.57 | 0.94 |
| 12-25 07:19 | +5 | BNB | DOWN | 0.63 | 0.69 | 0.28 |
| 12-25 07:18 | +10 stop | SOL | UP | 0.58 | 0.34 | -2.74 |
| 12-25 07:17 | +10 stop | BTC | DOWN | 0.60 | 0.42 | -2.15 |
| 12-25 07:17 | +20 | BTC | DOWN | 0.60 | 0.85 | 2.24 |
| 12-25 07:17 | +15 | BTC | DOWN | 0.60 | 0.76 | 1.30 |
| 12-25 07:17 | +10 | BTC | DOWN | 0.60 | 0.76 | 1.30 |
| 12-25 07:17 | +5 | BTC | DOWN | 0.60 | 0.65 | 0.17 |
| 12-25 07:17 | +10 stop | HYPE | UP | 0.56 | 0.37 | -2.25 |
| 12-25 07:17 | +10 stop | DOGE | UP | 0.54 | 0.68 | 1.06 |
| 12-25 07:16 | +10 stop | XRP | UP | 0.64 | 0.79 | 1.21 |
| 12-25 07:16 | +20 | XRP | UP | 0.64 | 0.84 | 1.73 |
| 12-25 07:16 | +15 | XRP | UP | 0.63 | 0.79 | 1.31 |
| 12-25 07:16 | +10 | XRP | UP | 0.62 | 0.79 | 1.41 |
| 12-25 07:16 | +5 | XRP | UP | 0.61 | 0.79 | 1.51 |
| 12-25 07:15 | +10 stop | BNB | DOWN | 0.55 | 0.40 | -1.85 |
| 12-25 07:15 | +20 | BNB | DOWN | 0.55 | 0.81 | 2.31 |
| 12-25 07:15 | +15 | BNB | DOWN | 0.55 | 0.81 | 2.31 |
| 12-25 07:15 | +10 | BNB | DOWN | 0.55 | 0.69 | 1.07 |
| 12-25 07:15 | +5 | BNB | DOWN | 0.55 | 0.63 | 0.45 |
| 12-25 07:15 | +10 stop | DOGE | DOWN | 0.58 | 0.43 | -1.86 |
| 12-25 07:15 | +20 | DOGE | DOWN | 0.58 | 0.78 | 1.69 |
| 12-25 07:15 | +15 | DOGE | DOWN | 0.58 | 0.77 | 1.59 |
| 12-25 07:15 | +10 | DOGE | DOWN | 0.58 | 0.68 | 0.66 |
| 12-25 07:15 | +5 | DOGE | DOWN | 0.58 | 0.68 | 0.66 |
| 12-25 07:15 | +10 stop | ETH | DOWN | 0.51 | 0.28 | -2.63 |
| 12-25 07:15 | +20 | ETH | DOWN | 0.51 | open |  |
| 12-25 07:15 | +15 | ETH | DOWN | 0.51 | 0.69 | 1.47 |
| 12-25 07:15 | +10 | ETH | DOWN | 0.51 | 0.65 | 1.06 |

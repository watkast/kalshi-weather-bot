# Range-Scalp Bot

*Updated Fri Jan 01 04:27 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 109184 | 95242 | 13942 (291) | 3 | $-29365.56 | -4.3% |
| **+10¢** | 80706 | 64366 | 16340 (362) | 3 | $-27996.97 | -5.5% |
| **+15¢** | 67465 | 49895 | 17570 (457) | 5 | $-25198.36 | -6.0% |
| **+20¢** | 60026 | 41558 | 18468 (560) | 6 | $-22605.00 | -6.0% |
| **+10¢ (15¢ stop)** | 131245 | 130849 | 396 (239) | 4 | $-46378.26 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 01-01 04:26 | +10 stop | ZEC | UP | 0.52 | open |  |
| 01-01 04:26 | +20 | ZEC | UP | 0.52 | open |  |
| 01-01 04:26 | +10 | ZEC | UP | 0.55 | open |  |
| 01-01 04:26 | +5 | ZEC | UP | 0.55 | open |  |
| 01-01 04:26 | +10 stop | BNB | DOWN | 0.68 | open |  |
| 01-01 04:26 | +10 stop | ETH | UP | 0.55 | open |  |
| 01-01 04:26 | +20 | ETH | UP | 0.52 | open |  |
| 01-01 04:26 | +15 | ETH | UP | 0.52 | open |  |
| 01-01 04:26 | +10 | ETH | UP | 0.52 | open |  |
| 01-01 04:26 | +5 | ETH | UP | 0.52 | 0.57 | 0.14 |
| 01-01 04:26 | +10 stop | SOL | DOWN | 0.67 | open |  |
| 01-01 04:26 | +5 | SOL | DOWN | 0.67 | open |  |
| 01-01 04:25 | +5 | BNB | UP | 0.67 | open |  |
| 01-01 04:25 | +10 stop | BNB | UP | 0.67 | 0.38 | -3.23 |
| 01-01 04:24 | +10 stop | ZEC | UP | 0.70 | 0.80 | 0.73 |
| 01-01 04:24 | +15 | ZEC | UP | 0.70 | open |  |
| 01-01 04:24 | +10 stop | ETH | UP | 0.67 | 0.84 | 1.44 |
| 01-01 04:24 | +5 | ZEC | UP | 0.71 | 0.80 | 0.63 |
| 01-01 04:24 | +10 stop | SOL | DOWN | 0.52 | 0.22 | -3.31 |
| 01-01 04:24 | +15 | SOL | DOWN | 0.52 | open |  |
| 01-01 04:24 | +10 | SOL | DOWN | 0.52 | 0.62 | 0.65 |
| 01-01 04:24 | +5 | SOL | DOWN | 0.52 | 0.61 | 0.55 |
| 01-01 04:24 | +5 | ZEC | DOWN | 0.35 | 0.56 | 1.76 |
| 01-01 04:23 | +10 stop | BNB | DOWN | 0.63 | 0.47 | -1.95 |
| 01-01 04:22 | +10 | ZEC | UP | 0.63 | 0.80 | 1.41 |
| 01-01 04:21 | +10 stop | BNB | UP | 0.57 | 0.40 | -2.04 |
| 01-01 04:21 | +10 stop | BNB | DOWN | 0.45 | 0.59 | 1.05 |
| 01-01 04:20 | +5 | DOGE | DOWN | 0.70 | 0.75 | 0.21 |
| 01-01 04:20 | +10 | DOGE | DOWN | 0.65 | 0.75 | 0.70 |
| 01-01 04:20 | +10 stop | SOL | DOWN | 0.58 | 0.68 | 0.66 |
| 01-01 04:20 | +20 | SOL | DOWN | 0.57 | open |  |
| 01-01 04:20 | +15 | SOL | DOWN | 0.57 | 0.72 | 1.17 |
| 01-01 04:20 | +10 | SOL | DOWN | 0.58 | 0.68 | 0.66 |
| 01-01 04:20 | +5 | SOL | DOWN | 0.57 | 0.68 | 0.76 |
| 01-01 04:19 | +5 | DOGE | DOWN | 0.61 | 0.67 | 0.27 |
| 01-01 04:19 | +5 | XRP | UP | 0.70 | 0.80 | 0.73 |
| 01-01 04:19 | +10 stop | DOGE | DOWN | 0.64 | 0.75 | 0.79 |
| 01-01 04:19 | +10 stop | ZEC | DOWN | 0.51 | 0.31 | -2.33 |
| 01-01 04:19 | +5 | ZEC | DOWN | 0.51 | 0.59 | 0.45 |
| 01-01 04:18 | +5 | BTC | UP | 0.70 | 0.83 | 1.05 |

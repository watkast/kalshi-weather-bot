# Range-Scalp Bot

*Updated Fri Dec 25 10:28 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 99931 | 87180 | 12751 (262) | 4 | $-26806.44 | -4.3% |
| **+10¢** | 73933 | 59005 | 14928 (319) | 5 | $-25477.77 | -5.5% |
| **+15¢** | 61870 | 45830 | 16040 (402) | 5 | $-22738.55 | -5.9% |
| **+20¢** | 55028 | 38150 | 16878 (498) | 5 | $-20507.60 | -5.9% |
| **+10¢ (15¢ stop)** | 120392 | 120037 | 355 (212) | 0 | $-43155.73 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-25 10:24 | +10 stop | BTC | UP | 0.59 | 0.70 | 0.78 |
| 12-25 10:23 | +10 stop | HYPE | UP | 0.67 | 0.77 | 0.71 |
| 12-25 10:23 | +15 | HYPE | UP | 0.67 | 0.85 | 1.55 |
| 12-25 10:23 | +10 | HYPE | UP | 0.67 | 0.77 | 0.71 |
| 12-25 10:23 | +5 | HYPE | UP | 0.67 | 0.77 | 0.71 |
| 12-25 10:23 | +10 stop | BTC | UP | 0.51 | 0.62 | 0.75 |
| 12-25 10:23 | +5 | DOGE | UP | 0.63 | 0.72 | 0.58 |
| 12-25 10:22 | +10 stop | DOGE | UP | 0.65 | 0.80 | 1.22 |
| 12-25 10:22 | +10 stop | NEAR | UP | 0.51 | 0.67 | 1.26 |
| 12-25 10:22 | +10 stop | SOL | UP | 0.65 | 0.76 | 0.81 |
| 12-25 10:22 | +10 stop | XRP | DOWN | 0.63 | 0.79 | 1.31 |
| 12-25 10:22 | +10 | XRP | DOWN | 0.63 | 0.79 | 1.31 |
| 12-25 10:20 | +15 | NEAR | DOWN | 0.66 | open |  |
| 12-25 10:20 | +10 | NEAR | DOWN | 0.66 | open |  |
| 12-25 10:20 | +5 | NEAR | DOWN | 0.66 | open |  |
| 12-25 10:20 | +10 stop | XRP | DOWN | 0.55 | 0.67 | 0.86 |
| 12-25 10:20 | +10 | XRP | DOWN | 0.55 | 0.67 | 0.86 |
| 12-25 10:20 | +10 stop | DOGE | DOWN | 0.62 | 0.40 | -2.54 |
| 12-25 10:20 | +5 | SOL | DOWN | 0.57 | open |  |
| 12-25 10:20 | +10 stop | XRP | DOWN | 0.55 | 0.66 | 0.76 |
| 12-25 10:20 | +10 | XRP | DOWN | 0.55 | 0.66 | 0.76 |
| 12-25 10:20 | +10 stop | SOL | DOWN | 0.62 | 0.46 | -1.95 |
| 12-25 10:19 | +5 | XRP | DOWN | 0.71 | 0.79 | 0.53 |
| 12-25 10:19 | +10 stop | ZEC | UP | 0.67 | 0.82 | 1.23 |
| 12-25 10:19 | +15 | ZEC | UP | 0.67 | 0.82 | 1.23 |
| 12-25 10:19 | +10 | ZEC | UP | 0.67 | 0.82 | 1.23 |
| 12-25 10:19 | +5 | ZEC | UP | 0.67 | 0.74 | 0.40 |
| 12-25 10:19 | +10 stop | NEAR | DOWN | 0.64 | 0.48 | -1.95 |
| 12-25 10:19 | +5 | NEAR | DOWN | 0.64 | 0.72 | 0.48 |
| 12-25 10:18 | +10 stop | ETH | UP | 0.54 | 0.64 | 0.65 |
| 12-25 10:17 | +10 stop | DOGE | UP | 0.52 | 0.36 | -1.95 |
| 12-25 10:17 | +10 stop | NEAR | UP | 0.66 | 0.77 | 0.81 |
| 12-25 10:17 | +5 | DOGE | UP | 0.56 | 0.69 | 0.97 |
| 12-25 10:17 | +10 stop | HYPE | UP | 0.65 | 0.82 | 1.43 |
| 12-25 10:17 | +20 | HYPE | UP | 0.65 | 0.85 | 1.75 |
| 12-25 10:17 | +15 | HYPE | UP | 0.66 | 0.82 | 1.38 |
| 12-25 10:17 | +10 | HYPE | UP | 0.65 | 0.82 | 1.43 |
| 12-25 10:17 | +5 | HYPE | UP | 0.65 | 0.70 | 0.19 |
| 12-25 10:17 | +5 | NEAR | UP | 0.66 | 0.77 | 0.81 |
| 12-25 10:17 | +5 | DOGE | DOWN | 0.48 | 0.59 | 0.75 |

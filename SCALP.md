# Range-Scalp Bot

*Updated Thu Dec 03 22:45 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 78126 | 68134 | 9992 (176) | 2 | $-21258.43 | -4.3% |
| **+10¢** | 58119 | 46433 | 11686 (223) | 2 | $-20019.75 | -5.5% |
| **+15¢** | 48683 | 36098 | 12585 (284) | 2 | $-18033.75 | -5.9% |
| **+20¢** | 43322 | 30078 | 13244 (355) | 2 | $-16360.90 | -6.0% |
| **+10¢ (15¢ stop)** | 95130 | 94897 | 233 (138) | 0 | $-35424.60 | -6.0% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-03 22:43 | +10 stop | ZEC | UP | 0.35 | 0.56 | 1.77 |
| 12-03 22:43 | +20 | ZEC | UP | 0.35 | 0.56 | 1.76 |
| 12-03 22:43 | +15 | ZEC | UP | 0.36 | 0.56 | 1.65 |
| 12-03 22:43 | +5 | ZEC | UP | 0.37 | 0.56 | 1.55 |
| 12-03 22:42 | +10 stop | HYPE | UP | 0.70 | 0.93 | 2.13 |
| 12-03 22:42 | +5 | HYPE | UP | 0.70 | 0.78 | 0.54 |
| 12-03 22:41 | +10 stop | NEAR | UP | 0.68 | 0.86 | 1.52 |
| 12-03 22:40 | +10 stop | NEAR | DOWN | 0.51 | 0.32 | -2.24 |
| 12-03 22:40 | +20 | NEAR | DOWN | 0.51 | open |  |
| 12-03 22:40 | +15 | NEAR | DOWN | 0.52 | open |  |
| 12-03 22:40 | +10 | NEAR | DOWN | 0.51 | open |  |
| 12-03 22:40 | +5 | NEAR | DOWN | 0.51 | open |  |
| 12-03 22:39 | +10 stop | HYPE | DOWN | 0.70 | 0.84 | 1.15 |
| 12-03 22:39 | +5 | HYPE | DOWN | 0.64 | 0.77 | 1.00 |
| 12-03 22:38 | +10 stop | HYPE | UP | 0.57 | 0.42 | -1.86 |
| 12-03 22:38 | +10 | HYPE | UP | 0.57 | 0.78 | 1.79 |
| 12-03 22:38 | +5 | HYPE | UP | 0.57 | 0.65 | 0.46 |
| 12-03 22:38 | +10 stop | ZEC | DOWN | 0.53 | 0.63 | 0.65 |
| 12-03 22:38 | +20 | ZEC | DOWN | 0.54 | 0.76 | 1.94 |
| 12-03 22:38 | +15 | ZEC | DOWN | 0.54 | 0.72 | 1.47 |
| 12-03 22:38 | +5 | ZEC | DOWN | 0.53 | 0.63 | 0.67 |
| 12-03 22:37 | +10 stop | XRP | UP | 0.48 | 0.25 | -2.62 |
| 12-03 22:37 | +10 stop | DOGE | UP | 0.56 | 0.35 | -2.44 |
| 12-03 22:36 | +10 stop | DOGE | DOWN | 0.64 | 0.47 | -2.05 |
| 12-03 22:36 | +10 stop | XRP | DOWN | 0.59 | 0.43 | -1.95 |
| 12-03 22:36 | +5 | HYPE | UP | 0.63 | 0.70 | 0.38 |
| 12-03 22:35 | +10 stop | BTC | DOWN | 0.64 | 0.78 | 1.10 |
| 12-03 22:35 | +5 | BTC | DOWN | 0.64 | 0.70 | 0.28 |
| 12-03 22:35 | +5 | ETH | DOWN | 0.60 | 0.70 | 0.68 |
| 12-03 22:33 | +5 | DOGE | DOWN | 0.66 | 0.75 | 0.60 |
| 12-03 22:33 | +10 stop | HYPE | UP | 0.63 | 0.74 | 0.79 |
| 12-03 22:33 | +20 | HYPE | UP | 0.63 | 0.93 | 2.81 |
| 12-03 22:33 | +15 | HYPE | UP | 0.65 | 0.93 | 2.66 |
| 12-03 22:33 | +10 | HYPE | UP | 0.64 | 0.74 | 0.69 |
| 12-03 22:33 | +5 | HYPE | UP | 0.65 | 0.72 | 0.43 |
| 12-03 22:32 | +10 stop | ZEC | DOWN | 0.71 | 0.47 | -2.73 |
| 12-03 22:32 | +10 | ZEC | DOWN | 0.71 | 0.91 | 1.83 |
| 12-03 22:32 | +5 | ZEC | DOWN | 0.71 | 0.80 | 0.63 |
| 12-03 22:32 | +10 stop | SOL | DOWN | 0.61 | 0.72 | 0.78 |
| 12-03 22:31 | +10 stop | DOGE | DOWN | 0.58 | 0.42 | -1.96 |

# Range-Scalp Bot

*Updated Sun Dec 06 14:42 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 80596 | 70287 | 10309 (184) | 0 | $-21945.61 | -4.3% |
| **+10¢** | 59921 | 47850 | 12071 (229) | 0 | $-20822.81 | -5.5% |
| **+15¢** | 50206 | 37215 | 12991 (290) | 0 | $-18765.97 | -6.0% |
| **+20¢** | 44689 | 31020 | 13669 (365) | 0 | $-16995.56 | -6.1% |
| **+10¢ (15¢ stop)** | 97921 | 97676 | 245 (146) | 0 | $-36197.58 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-06 14:40 | +5 | NEAR | UP | 0.71 | 0.80 | 0.63 |
| 12-06 14:40 | +10 stop | NEAR | UP | 0.61 | 0.80 | 1.61 |
| 12-06 14:40 | +20 | NEAR | UP | 0.61 | 0.85 | 2.14 |
| 12-06 14:40 | +15 | NEAR | UP | 0.62 | 0.80 | 1.51 |
| 12-06 14:40 | +10 | NEAR | UP | 0.62 | 0.80 | 1.51 |
| 12-06 14:40 | +5 | NEAR | UP | 0.62 | 0.68 | 0.27 |
| 12-06 14:32 | +10 stop | HYPE | UP | 0.62 | 0.73 | 0.79 |
| 12-06 14:32 | +20 | HYPE | UP | 0.61 | 0.85 | 2.14 |
| 12-06 14:32 | +15 | HYPE | UP | 0.62 | 0.85 | 2.04 |
| 12-06 14:32 | +10 | HYPE | UP | 0.61 | 0.73 | 0.89 |
| 12-06 14:32 | +5 | HYPE | UP | 0.61 | 0.73 | 0.86 |
| 12-06 14:31 | +10 stop | ZEC | UP | 0.71 | 0.81 | 0.74 |
| 12-06 14:31 | +20 | ZEC | UP | 0.71 | 0.92 | 1.84 |
| 12-06 14:31 | +15 | ZEC | UP | 0.69 | 0.86 | 1.46 |
| 12-06 14:31 | +10 | ZEC | UP | 0.69 | 0.81 | 0.94 |
| 12-06 14:31 | +5 | ZEC | UP | 0.69 | 0.74 | 0.21 |
| 12-06 14:31 | +10 stop | NEAR | UP | 0.66 | 0.83 | 1.45 |
| 12-06 14:31 | +20 | NEAR | UP | 0.65 | 0.89 | 2.17 |
| 12-06 14:31 | +15 | NEAR | UP | 0.66 | 0.83 | 1.45 |
| 12-06 14:31 | +10 | NEAR | UP | 0.65 | 0.83 | 1.54 |
| 12-06 14:31 | +5 | NEAR | UP | 0.66 | 0.83 | 1.45 |
| 12-06 14:27 | +10 stop | HYPE | UP | 0.63 | 0.79 | 1.33 |
| 12-06 14:27 | +10 stop | DOGE | UP | 0.58 | 0.74 | 1.28 |
| 12-06 14:25 | +10 stop | DOGE | DOWN | 0.63 | 0.43 | -2.35 |
| 12-06 14:24 | +10 stop | HYPE | UP | 0.66 | 0.83 | 1.46 |
| 12-06 14:23 | +10 stop | HYPE | UP | 0.51 | 0.65 | 1.06 |
| 12-06 14:22 | +10 stop | HYPE | UP | 0.69 | 0.53 | -1.93 |
| 12-06 14:22 | +10 stop | DOGE | UP | 0.52 | 0.31 | -2.43 |
| 12-06 14:22 | +10 stop | BNB | DOWN | 0.70 | 0.83 | 1.00 |
| 12-06 14:22 | +10 | BNB | DOWN | 0.70 | 0.83 | 1.00 |
| 12-06 14:22 | +5 | BNB | DOWN | 0.70 | 0.83 | 1.00 |
| 12-06 14:21 | +10 stop | ETH | DOWN | 0.65 | 0.76 | 0.81 |
| 12-06 14:21 | +20 | ETH | DOWN | 0.65 | 0.87 | 1.96 |
| 12-06 14:21 | +15 | ETH | DOWN | 0.65 | 0.87 | 1.96 |
| 12-06 14:21 | +10 | ETH | DOWN | 0.65 | 0.76 | 0.81 |
| 12-06 14:21 | +5 | ETH | DOWN | 0.65 | 0.70 | 0.19 |
| 12-06 14:21 | +10 stop | NEAR | UP | 0.70 | 0.85 | 1.26 |
| 12-06 14:20 | +5 | DOGE | DOWN | 0.62 | yes | -6.37 |
| 12-06 14:20 | +10 stop | ZEC | UP | 0.67 | 0.82 | 1.23 |
| 12-06 14:20 | +10 stop | HYPE | DOWN | 0.67 | 0.48 | -2.24 |

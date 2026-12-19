# Range-Scalp Bot

*Updated Sat Dec 19 16:15 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 91819 | 80097 | 11722 (236) | 0 | $-24665.41 | -4.3% |
| **+10¢** | 68077 | 54364 | 13713 (293) | 0 | $-23234.30 | -5.4% |
| **+15¢** | 56986 | 42225 | 14761 (374) | 0 | $-20886.78 | -5.8% |
| **+20¢** | 50702 | 35184 | 15518 (458) | 0 | $-18760.79 | -5.9% |
| **+10¢ (15¢ stop)** | 111019 | 110706 | 313 (189) | 0 | $-40263.23 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-19 16:12 | +10 stop | ETH | UP | 0.62 | 0.42 | -2.35 |
| 12-19 16:11 | +10 stop | ZEC | UP | 0.62 | 0.75 | 0.99 |
| 12-19 16:11 | +15 | ZEC | UP | 0.62 | 0.77 | 1.20 |
| 12-19 16:11 | +10 | ZEC | UP | 0.61 | 0.75 | 1.09 |
| 12-19 16:11 | +5 | ZEC | UP | 0.61 | 0.75 | 1.09 |
| 12-19 16:09 | +10 stop | XRP | DOWN | 0.68 | 0.86 | 1.55 |
| 12-19 16:09 | +15 | XRP | DOWN | 0.68 | 0.86 | 1.55 |
| 12-19 16:09 | +10 | XRP | DOWN | 0.68 | 0.86 | 1.55 |
| 12-19 16:09 | +5 | XRP | DOWN | 0.68 | 0.74 | 0.30 |
| 12-19 16:09 | +10 stop | SOL | DOWN | 0.62 | 0.76 | 1.10 |
| 12-19 16:08 | +10 stop | DOGE | DOWN | 0.68 | 0.87 | 1.66 |
| 12-19 16:08 | +10 | DOGE | DOWN | 0.68 | 0.87 | 1.66 |
| 12-19 16:08 | +5 | DOGE | DOWN | 0.68 | 0.77 | 0.61 |
| 12-19 16:08 | +10 stop | ETH | DOWN | 0.63 | 0.79 | 1.31 |
| 12-19 16:07 | +10 stop | SOL | DOWN | 0.62 | 0.77 | 1.20 |
| 12-19 16:06 | +10 stop | ZEC | UP | 0.67 | 0.77 | 0.71 |
| 12-19 16:03 | +5 | XRP | DOWN | 0.70 | 0.76 | 0.28 |
| 12-19 16:03 | +10 stop | NEAR | DOWN | 0.70 | 0.80 | 0.73 |
| 12-19 16:03 | +10 stop | ZEC | DOWN | 0.59 | 0.44 | -1.85 |
| 12-19 16:03 | +5 | BNB | DOWN | 0.65 | 0.75 | 0.70 |
| 12-19 16:03 | +10 stop | ETH | DOWN | 0.60 | 0.71 | 0.78 |
| 12-19 16:02 | +10 stop | XRP | DOWN | 0.66 | 0.81 | 1.23 |
| 12-19 16:02 | +20 | XRP | DOWN | 0.64 | 0.86 | 1.94 |
| 12-19 16:02 | +15 | XRP | DOWN | 0.64 | 0.81 | 1.42 |
| 12-19 16:02 | +10 | XRP | DOWN | 0.64 | 0.76 | 0.90 |
| 12-19 16:02 | +5 | XRP | DOWN | 0.64 | 0.69 | 0.18 |
| 12-19 16:02 | +10 | NEAR | DOWN | 0.67 | 0.80 | 1.02 |
| 12-19 16:02 | +5 | NEAR | DOWN | 0.67 | 0.73 | 0.30 |
| 12-19 16:01 | +10 stop | DOGE | DOWN | 0.63 | 0.75 | 0.89 |
| 12-19 16:01 | +10 | DOGE | DOWN | 0.63 | 0.75 | 0.89 |
| 12-19 16:01 | +5 | DOGE | DOWN | 0.63 | 0.75 | 0.89 |
| 12-19 16:01 | +10 stop | HYPE | DOWN | 0.64 | 0.78 | 1.10 |
| 12-19 16:01 | +15 | HYPE | DOWN | 0.64 | 0.83 | 1.63 |
| 12-19 16:01 | +10 | HYPE | DOWN | 0.64 | 0.78 | 1.10 |
| 12-19 16:01 | +5 | HYPE | DOWN | 0.64 | 0.78 | 1.10 |
| 12-19 16:01 | +10 stop | BNB | DOWN | 0.60 | 0.75 | 1.19 |
| 12-19 16:01 | +20 | BNB | DOWN | 0.60 | 0.80 | 1.71 |
| 12-19 16:01 | +15 | BNB | DOWN | 0.60 | 0.75 | 1.19 |
| 12-19 16:01 | +10 | BNB | DOWN | 0.60 | 0.75 | 1.19 |
| 12-19 16:01 | +5 | BNB | DOWN | 0.60 | 0.65 | 0.17 |

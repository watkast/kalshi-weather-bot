# Range-Scalp Bot

*Updated Fri Jan 01 19:14 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 109759 | 95754 | 14005 (291) | 0 | $-29476.76 | -4.3% |
| **+10¢** | 81148 | 64735 | 16413 (362) | 0 | $-28053.23 | -5.5% |
| **+15¢** | 67844 | 50199 | 17645 (457) | 0 | $-25185.76 | -5.9% |
| **+20¢** | 60371 | 41826 | 18545 (560) | 0 | $-22525.78 | -6.0% |
| **+10¢ (15¢ stop)** | 131913 | 131517 | 396 (239) | 0 | $-46410.38 | -5.6% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 01-01 19:12 | +10 stop | XRP | DOWN | 0.66 | 0.89 | 2.07 |
| 01-01 19:12 | +20 | XRP | DOWN | 0.66 | 0.89 | 2.07 |
| 01-01 19:12 | +15 | XRP | DOWN | 0.66 | 0.89 | 2.07 |
| 01-01 19:12 | +10 | XRP | DOWN | 0.66 | 0.89 | 2.07 |
| 01-01 19:12 | +5 | XRP | DOWN | 0.64 | 0.89 | 2.26 |
| 01-01 19:10 | +10 stop | XRP | DOWN | 0.66 | 0.81 | 1.23 |
| 01-01 19:10 | +5 | XRP | DOWN | 0.66 | 0.81 | 1.23 |
| 01-01 19:09 | +10 stop | NEAR | DOWN | 0.66 | 0.93 | 2.50 |
| 01-01 19:08 | +10 stop | NEAR | UP | 0.59 | 0.37 | -2.54 |
| 01-01 19:08 | +10 stop | BTC | DOWN | 0.68 | 0.81 | 1.03 |
| 01-01 19:08 | +20 | BTC | DOWN | 0.68 | 0.94 | 2.36 |
| 01-01 19:08 | +15 | BTC | DOWN | 0.68 | 0.84 | 1.34 |
| 01-01 19:08 | +10 | BTC | DOWN | 0.68 | 0.81 | 1.03 |
| 01-01 19:08 | +5 | BTC | DOWN | 0.68 | 0.81 | 1.03 |
| 01-01 19:08 | +10 stop | SOL | DOWN | 0.64 | 0.76 | 0.90 |
| 01-01 19:08 | +10 | SOL | DOWN | 0.64 | 0.76 | 0.90 |
| 01-01 19:08 | +5 | SOL | DOWN | 0.64 | 0.76 | 0.90 |
| 01-01 19:08 | +10 stop | DOGE | DOWN | 0.52 | 0.66 | 1.06 |
| 01-01 19:08 | +10 | DOGE | DOWN | 0.52 | 0.66 | 1.06 |
| 01-01 19:08 | +5 | DOGE | DOWN | 0.53 | 0.66 | 0.96 |
| 01-01 19:07 | +5 | XRP | UP | 0.61 | 0.70 | 0.58 |
| 01-01 19:07 | +10 stop | HYPE | DOWN | 0.55 | 0.72 | 1.37 |
| 01-01 19:07 | +20 | HYPE | DOWN | 0.55 | 0.79 | 2.10 |
| 01-01 19:07 | +15 | HYPE | DOWN | 0.55 | 0.72 | 1.37 |
| 01-01 19:07 | +10 | HYPE | DOWN | 0.55 | 0.72 | 1.33 |
| 01-01 19:07 | +5 | HYPE | DOWN | 0.55 | 0.72 | 1.42 |
| 01-01 19:06 | +10 stop | NEAR | DOWN | 0.56 | 0.37 | -2.25 |
| 01-01 19:05 | +10 stop | XRP | UP | 0.70 | 0.84 | 1.15 |
| 01-01 19:04 | +10 stop | SOL | DOWN | 0.68 | 0.78 | 0.71 |
| 01-01 19:04 | +15 | SOL | DOWN | 0.68 | 0.87 | 1.66 |
| 01-01 19:04 | +10 | SOL | DOWN | 0.68 | 0.78 | 0.71 |
| 01-01 19:04 | +5 | SOL | DOWN | 0.68 | 0.73 | 0.20 |
| 01-01 19:04 | +10 stop | NEAR | UP | 0.62 | 0.43 | -2.25 |
| 01-01 19:03 | +5 | XRP | UP | 0.71 | 0.77 | 0.32 |
| 01-01 19:03 | +10 stop | DOGE | DOWN | 0.62 | 0.73 | 0.79 |
| 01-01 19:03 | +5 | DOGE | DOWN | 0.62 | 0.67 | 0.17 |
| 01-01 19:03 | +10 stop | XRP | DOWN | 0.56 | 0.33 | -2.64 |
| 01-01 19:03 | +20 | XRP | DOWN | 0.56 | 0.81 | 2.21 |
| 01-01 19:03 | +15 | XRP | DOWN | 0.56 | 0.81 | 2.21 |
| 01-01 19:03 | +10 | XRP | DOWN | 0.56 | 0.67 | 0.76 |

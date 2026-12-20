# Range-Scalp Bot

*Updated Sun Dec 20 03:14 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 92561 | 80743 | 11818 (241) | 0 | $-24833.52 | -4.3% |
| **+10¢** | 68628 | 54804 | 13824 (298) | 0 | $-23406.93 | -5.4% |
| **+15¢** | 57449 | 42572 | 14877 (381) | 0 | $-20977.89 | -5.8% |
| **+20¢** | 51102 | 35462 | 15640 (465) | 0 | $-18865.59 | -5.9% |
| **+10¢ (15¢ stop)** | 111906 | 111583 | 323 (194) | 0 | $-40543.31 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-20 03:07 | +10 stop | NEAR | DOWN | 0.66 | 0.45 | -2.44 |
| 12-20 03:07 | +20 | NEAR | DOWN | 0.66 | 0.90 | 2.17 |
| 12-20 03:07 | +15 | NEAR | DOWN | 0.66 | 0.90 | 2.17 |
| 12-20 03:07 | +10 | NEAR | DOWN | 0.65 | 0.90 | 2.27 |
| 12-20 03:07 | +5 | NEAR | DOWN | 0.66 | 0.90 | 2.19 |
| 12-20 03:01 | +10 stop | XRP | DOWN | 0.71 | 0.98 | 2.50 |
| 12-20 03:01 | +20 | XRP | DOWN | 0.71 | 0.98 | 2.50 |
| 12-20 03:01 | +15 | XRP | DOWN | 0.71 | 0.98 | 2.50 |
| 12-20 03:01 | +10 | XRP | DOWN | 0.71 | 0.98 | 2.50 |
| 12-20 03:01 | +5 | XRP | DOWN | 0.71 | 0.76 | 0.22 |
| 12-20 03:01 | +10 stop | ETH | DOWN | 0.70 | 0.97 | 2.54 |
| 12-20 03:01 | +20 | ETH | DOWN | 0.70 | 0.97 | 2.54 |
| 12-20 03:01 | +15 | ETH | DOWN | 0.70 | 0.97 | 2.54 |
| 12-20 03:01 | +10 | ETH | DOWN | 0.70 | 0.97 | 2.54 |
| 12-20 03:01 | +5 | ETH | DOWN | 0.70 | 0.97 | 2.54 |
| 12-20 03:01 | +10 stop | DOGE | DOWN | 0.63 | 0.94 | 2.85 |
| 12-20 03:01 | +20 | DOGE | DOWN | 0.63 | 0.94 | 2.85 |
| 12-20 03:01 | +15 | DOGE | DOWN | 0.63 | 0.94 | 2.85 |
| 12-20 03:01 | +10 | DOGE | DOWN | 0.63 | 0.94 | 2.85 |
| 12-20 03:01 | +5 | DOGE | DOWN | 0.63 | 0.94 | 2.85 |
| 12-20 03:01 | +10 stop | BTC | DOWN | 0.70 | 0.89 | 1.68 |
| 12-20 03:01 | +20 | BTC | DOWN | 0.70 | 0.94 | 2.26 |
| 12-20 03:01 | +15 | BTC | DOWN | 0.70 | 0.89 | 1.68 |
| 12-20 03:01 | +10 | BTC | DOWN | 0.70 | 0.89 | 1.68 |
| 12-20 03:01 | +5 | BTC | DOWN | 0.70 | 0.89 | 1.68 |
| 12-20 03:01 | +10 stop | BNB | DOWN | 0.64 | 0.96 | 3.03 |
| 12-20 03:01 | +20 | BNB | DOWN | 0.64 | 0.96 | 3.03 |
| 12-20 03:01 | +15 | BNB | DOWN | 0.64 | 0.96 | 3.03 |
| 12-20 03:01 | +10 | BNB | DOWN | 0.64 | 0.96 | 3.03 |
| 12-20 03:01 | +5 | BNB | DOWN | 0.64 | 0.96 | 3.03 |
| 12-20 02:55 | +10 stop | ZEC | UP | 0.62 | 0.31 | -3.42 |
| 12-20 02:55 | +10 stop | HYPE | DOWN | 0.67 | 0.99 | 3.07 |
| 12-20 02:55 | +10 | HYPE | DOWN | 0.67 | 0.99 | 3.07 |
| 12-20 02:55 | +5 | HYPE | DOWN | 0.68 | 0.75 | 0.40 |
| 12-20 02:55 | +10 stop | NEAR | UP | 0.66 | 0.41 | -2.83 |
| 12-20 02:54 | +10 stop | ZEC | DOWN | 0.61 | 0.35 | -2.93 |
| 12-20 02:53 | +10 stop | BNB | DOWN | 0.51 | 0.74 | 1.97 |
| 12-20 02:53 | +10 stop | BTC | DOWN | 0.69 | 0.84 | 1.25 |
| 12-20 02:53 | +10 | BTC | DOWN | 0.69 | 0.84 | 1.25 |
| 12-20 02:53 | +5 | BTC | DOWN | 0.69 | 0.84 | 1.25 |

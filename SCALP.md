# Range-Scalp Bot

*Updated Mon Dec 28 00:12 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 103955 | 90721 | 13234 (270) | 0 | $-27752.81 | -4.2% |
| **+10¢** | 76836 | 61319 | 15517 (329) | 0 | $-26522.80 | -5.5% |
| **+15¢** | 64266 | 47597 | 16669 (413) | 0 | $-23666.93 | -5.9% |
| **+20¢** | 57184 | 39645 | 17539 (513) | 0 | $-21306.10 | -5.9% |
| **+10¢ (15¢ stop)** | 125067 | 124700 | 367 (219) | 0 | $-44409.33 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-28 00:10 | +10 stop | DOGE | DOWN | 0.67 | 0.83 | 1.34 |
| 12-28 00:10 | +10 stop | NEAR | DOWN | 0.68 | 0.88 | 1.76 |
| 12-28 00:10 | +15 | NEAR | DOWN | 0.69 | 0.88 | 1.67 |
| 12-28 00:10 | +10 | NEAR | DOWN | 0.69 | 0.88 | 1.67 |
| 12-28 00:10 | +5 | NEAR | DOWN | 0.69 | 0.77 | 0.52 |
| 12-28 00:10 | +10 stop | DOGE | UP | 0.66 | 0.49 | -2.04 |
| 12-28 00:08 | +10 stop | BNB | DOWN | 0.60 | 0.42 | -2.15 |
| 12-28 00:08 | +5 | BNB | DOWN | 0.60 | 0.66 | 0.27 |
| 12-28 00:08 | +10 stop | DOGE | DOWN | 0.68 | 0.37 | -3.43 |
| 12-28 00:08 | +10 | DOGE | DOWN | 0.68 | 0.83 | 1.24 |
| 12-28 00:06 | +5 | DOGE | DOWN | 0.66 | 0.83 | 1.44 |
| 12-28 00:06 | +10 stop | ETH | DOWN | 0.70 | 0.80 | 0.73 |
| 12-28 00:06 | +10 | ETH | DOWN | 0.71 | 0.84 | 1.05 |
| 12-28 00:06 | +5 | DOGE | DOWN | 0.56 | 0.62 | 0.25 |
| 12-28 00:05 | +5 | ETH | DOWN | 0.71 | 0.77 | 0.32 |
| 12-28 00:05 | +10 stop | BNB | DOWN | 0.63 | 0.74 | 0.79 |
| 12-28 00:03 | +10 stop | ETH | DOWN | 0.53 | 0.68 | 1.16 |
| 12-28 00:03 | +10 | ETH | DOWN | 0.54 | 0.68 | 1.06 |
| 12-28 00:03 | +5 | ETH | DOWN | 0.55 | 0.61 | 0.25 |
| 12-28 00:03 | +5 | HYPE | DOWN | 0.65 | 0.72 | 0.39 |
| 12-28 00:03 | +10 stop | NEAR | DOWN | 0.63 | 0.82 | 1.62 |
| 12-28 00:03 | +20 | NEAR | DOWN | 0.66 | 0.88 | 1.96 |
| 12-28 00:03 | +15 | NEAR | DOWN | 0.66 | 0.82 | 1.33 |
| 12-28 00:03 | +10 | NEAR | DOWN | 0.67 | 0.82 | 1.23 |
| 12-28 00:03 | +5 | NEAR | DOWN | 0.66 | 0.82 | 1.33 |
| 12-28 00:01 | +10 stop | BNB | DOWN | 0.71 | 0.50 | -2.43 |
| 12-28 00:01 | +20 | BNB | DOWN | 0.71 | 0.92 | 1.91 |
| 12-28 00:01 | +15 | BNB | DOWN | 0.69 | 0.84 | 1.25 |
| 12-28 00:01 | +10 | BNB | DOWN | 0.69 | 0.84 | 1.25 |
| 12-28 00:01 | +5 | BNB | DOWN | 0.69 | 0.74 | 0.21 |
| 12-28 00:01 | +10 stop | DOGE | DOWN | 0.57 | 0.68 | 0.76 |
| 12-28 00:01 | +20 | DOGE | DOWN | 0.57 | 0.83 | 2.32 |
| 12-28 00:01 | +15 | DOGE | DOWN | 0.57 | 0.83 | 2.32 |
| 12-28 00:01 | +10 | DOGE | DOWN | 0.57 | 0.68 | 0.76 |
| 12-28 00:01 | +5 | DOGE | DOWN | 0.57 | 0.64 | 0.35 |
| 12-28 00:01 | +10 stop | BTC | DOWN | 0.71 | 0.82 | 0.84 |
| 12-28 00:01 | +20 | BTC | DOWN | 0.71 | 0.92 | 1.86 |
| 12-28 00:01 | +15 | BTC | DOWN | 0.71 | 0.87 | 1.37 |
| 12-28 00:01 | +10 | BTC | DOWN | 0.71 | 0.82 | 0.84 |
| 12-28 00:01 | +5 | BTC | DOWN | 0.71 | 0.79 | 0.53 |

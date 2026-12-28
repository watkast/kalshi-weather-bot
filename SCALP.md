# Range-Scalp Bot

*Updated Mon Dec 28 04:27 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 104193 | 90936 | 13257 (270) | 0 | $-27767.44 | -4.2% |
| **+10¢** | 77020 | 61476 | 15544 (329) | 0 | $-26520.58 | -5.5% |
| **+15¢** | 64422 | 47724 | 16698 (413) | 0 | $-23646.70 | -5.9% |
| **+20¢** | 57330 | 39760 | 17570 (513) | 0 | $-21256.81 | -5.9% |
| **+10¢ (15¢ stop)** | 125382 | 125015 | 367 (219) | 0 | $-44437.86 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-28 04:21 | +10 stop | HYPE | DOWN | 0.70 | 0.83 | 1.05 |
| 12-28 04:21 | +10 | HYPE | DOWN | 0.70 | 0.83 | 1.05 |
| 12-28 04:21 | +5 | HYPE | DOWN | 0.70 | 0.75 | 0.21 |
| 12-28 04:16 | +10 stop | HYPE | DOWN | 0.64 | 0.75 | 0.79 |
| 12-28 04:16 | +20 | HYPE | DOWN | 0.64 | 0.87 | 2.05 |
| 12-28 04:16 | +15 | HYPE | DOWN | 0.64 | 0.83 | 1.63 |
| 12-28 04:16 | +10 | HYPE | DOWN | 0.64 | 0.75 | 0.79 |
| 12-28 04:16 | +5 | HYPE | DOWN | 0.64 | 0.75 | 0.79 |
| 12-28 04:15 | +10 stop | BNB | DOWN | 0.62 | 0.75 | 0.99 |
| 12-28 04:15 | +20 | BNB | DOWN | 0.62 | 0.83 | 1.83 |
| 12-28 04:15 | +15 | BNB | DOWN | 0.62 | 0.80 | 1.51 |
| 12-28 04:15 | +10 | BNB | DOWN | 0.62 | 0.75 | 0.99 |
| 12-28 04:15 | +5 | BNB | DOWN | 0.62 | 0.67 | 0.17 |
| 12-28 04:06 | +5 | ZEC | DOWN | 0.69 | 0.75 | 0.31 |
| 12-28 04:05 | +10 stop | HYPE | DOWN | 0.62 | 0.80 | 1.51 |
| 12-28 04:05 | +20 | HYPE | DOWN | 0.61 | 0.91 | 2.76 |
| 12-28 04:05 | +15 | HYPE | DOWN | 0.63 | 0.80 | 1.41 |
| 12-28 04:05 | +10 | HYPE | DOWN | 0.63 | 0.80 | 1.41 |
| 12-28 04:05 | +5 | HYPE | DOWN | 0.65 | 0.80 | 1.22 |
| 12-28 04:04 | +5 | ZEC | DOWN | 0.62 | 0.73 | 0.79 |
| 12-28 04:02 | +10 stop | ZEC | DOWN | 0.67 | 0.81 | 1.13 |
| 12-28 04:02 | +20 | ZEC | DOWN | 0.68 | 0.88 | 1.76 |
| 12-28 04:02 | +15 | ZEC | DOWN | 0.69 | 0.85 | 1.36 |
| 12-28 04:02 | +10 | ZEC | DOWN | 0.70 | 0.81 | 0.84 |
| 12-28 04:02 | +5 | ZEC | DOWN | 0.70 | 0.76 | 0.32 |
| 12-28 04:01 | +10 stop | BNB | DOWN | 0.66 | 0.78 | 0.91 |
| 12-28 04:01 | +20 | BNB | DOWN | 0.66 | 0.87 | 1.86 |
| 12-28 04:01 | +15 | BNB | DOWN | 0.66 | 0.81 | 1.23 |
| 12-28 04:01 | +10 | BNB | DOWN | 0.66 | 0.78 | 0.91 |
| 12-28 04:01 | +5 | BNB | DOWN | 0.66 | 0.71 | 0.19 |
| 12-28 04:01 | +10 stop | BTC | DOWN | 0.71 | 0.81 | 0.74 |
| 12-28 04:01 | +20 | BTC | DOWN | 0.71 | 0.93 | 1.97 |
| 12-28 04:01 | +15 | BTC | DOWN | 0.71 | 0.86 | 1.26 |
| 12-28 04:01 | +10 | BTC | DOWN | 0.71 | 0.81 | 0.74 |
| 12-28 04:01 | +5 | BTC | DOWN | 0.71 | 0.79 | 0.53 |
| 12-28 04:01 | +10 stop | NEAR | DOWN | 0.62 | 0.77 | 1.20 |
| 12-28 04:01 | +20 | NEAR | DOWN | 0.62 | 0.82 | 1.72 |
| 12-28 04:01 | +15 | NEAR | DOWN | 0.62 | 0.77 | 1.20 |
| 12-28 04:01 | +10 | NEAR | DOWN | 0.62 | 0.77 | 1.20 |
| 12-28 04:01 | +5 | NEAR | DOWN | 0.62 | 0.67 | 0.17 |

# Range-Scalp Bot

*Updated Sat Dec 26 00:45 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 100779 | 87944 | 12835 (263) | 0 | $-26857.35 | -4.2% |
| **+10¢** | 74534 | 59494 | 15040 (321) | 0 | $-25603.92 | -5.5% |
| **+15¢** | 62368 | 46205 | 16163 (405) | 0 | $-22855.74 | -5.8% |
| **+20¢** | 55472 | 38456 | 17016 (504) | 0 | $-20621.44 | -5.9% |
| **+10¢ (15¢ stop)** | 121351 | 120991 | 360 (214) | 0 | $-43328.47 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-26 00:36 | +10 stop | HYPE | UP | 0.57 | 0.68 | 0.76 |
| 12-26 00:36 | +15 | HYPE | UP | 0.57 | 0.81 | 2.11 |
| 12-26 00:36 | +10 | HYPE | UP | 0.57 | 0.68 | 0.76 |
| 12-26 00:36 | +5 | HYPE | UP | 0.57 | 0.63 | 0.25 |
| 12-26 00:31 | +10 stop | HYPE | UP | 0.69 | 0.82 | 1.04 |
| 12-26 00:31 | +20 | HYPE | UP | 0.69 | 0.93 | 2.15 |
| 12-26 00:31 | +15 | HYPE | UP | 0.68 | 0.83 | 1.24 |
| 12-26 00:31 | +10 | HYPE | UP | 0.68 | 0.82 | 1.13 |
| 12-26 00:31 | +5 | HYPE | UP | 0.69 | 0.74 | 0.21 |
| 12-26 00:28 | +10 stop | BTC | DOWN | 0.32 | 0.56 | 2.06 |
| 12-26 00:26 | +10 stop | NEAR | DOWN | 0.66 | 0.80 | 1.12 |
| 12-26 00:26 | +10 stop | BTC | DOWN | 0.65 | 0.77 | 0.91 |
| 12-26 00:25 | +10 stop | ZEC | DOWN | 0.64 | 0.83 | 1.63 |
| 12-26 00:25 | +10 stop | ETH | DOWN | 0.65 | 0.86 | 1.85 |
| 12-26 00:25 | +5 | ETH | DOWN | 0.64 | 0.71 | 0.38 |
| 12-26 00:24 | +10 stop | BTC | UP | 0.67 | 0.51 | -1.94 |
| 12-26 00:24 | +15 | BTC | UP | 0.67 | 0.85 | 1.55 |
| 12-26 00:24 | +10 | BTC | UP | 0.67 | 0.78 | 0.81 |
| 12-26 00:24 | +5 | BTC | UP | 0.67 | 0.78 | 0.81 |
| 12-26 00:24 | +10 stop | NEAR | UP | 0.67 | 0.42 | -2.84 |
| 12-26 00:24 | +20 | NEAR | UP | 0.67 | no | -6.86 |
| 12-26 00:24 | +10 | NEAR | UP | 0.67 | no | -6.86 |
| 12-26 00:24 | +5 | NEAR | UP | 0.67 | no | -6.86 |
| 12-26 00:24 | +10 stop | BNB | DOWN | 0.68 | 0.92 | 2.16 |
| 12-26 00:24 | +10 stop | DOGE | DOWN | 0.67 | 0.82 | 1.23 |
| 12-26 00:23 | +10 stop | SOL | UP | 0.62 | 0.34 | -3.13 |
| 12-26 00:23 | +10 stop | BNB | DOWN | 0.47 | 0.61 | 1.05 |
| 12-26 00:23 | +10 stop | HYPE | DOWN | 0.66 | 0.79 | 1.02 |
| 12-26 00:23 | +15 | HYPE | DOWN | 0.66 | 0.86 | 1.75 |
| 12-26 00:23 | +10 | HYPE | DOWN | 0.66 | 0.79 | 1.02 |
| 12-26 00:23 | +5 | HYPE | DOWN | 0.66 | 0.74 | 0.50 |
| 12-26 00:22 | +10 stop | ETH | UP | 0.56 | 0.70 | 1.12 |
| 12-26 00:22 | +10 stop | XRP | DOWN | 0.64 | 0.46 | -2.15 |
| 12-26 00:21 | +5 | ETH | UP | 0.63 | 0.70 | 0.38 |
| 12-26 00:21 | +5 | NEAR | UP | 0.64 | 0.80 | 1.31 |
| 12-26 00:21 | +10 stop | ZEC | UP | 0.63 | 0.46 | -2.05 |
| 12-26 00:20 | +10 stop | HYPE | DOWN | 0.57 | 0.77 | 1.69 |
| 12-26 00:20 | +5 | HYPE | DOWN | 0.57 | 0.77 | 1.69 |
| 12-26 00:20 | +10 stop | XRP | UP | 0.69 | 0.44 | -2.83 |
| 12-26 00:20 | +5 | XRP | UP | 0.69 | no | -7.05 |

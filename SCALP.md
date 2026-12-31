# Range-Scalp Bot

*Updated Thu Dec 31 23:15 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 108784 | 94905 | 13879 (285) | 2 | $-29221.58 | -4.3% |
| **+10¢** | 80406 | 64135 | 16271 (356) | 4 | $-27868.56 | -5.5% |
| **+15¢** | 67230 | 49739 | 17491 (448) | 4 | $-25041.20 | -5.9% |
| **+20¢** | 59817 | 41429 | 18388 (551) | 4 | $-22465.91 | -6.0% |
| **+10¢ (15¢ stop)** | 130772 | 130382 | 390 (235) | 0 | $-46267.16 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-31 23:08 | +10 stop | ZEC | DOWN | 0.60 | 0.72 | 0.92 |
| 12-31 23:07 | +10 stop | HYPE | DOWN | 0.66 | 0.79 | 1.02 |
| 12-31 23:07 | +10 stop | DOGE | DOWN | 0.64 | 0.78 | 1.12 |
| 12-31 23:07 | +5 | DOGE | DOWN | 0.64 | 0.72 | 0.49 |
| 12-31 23:07 | +10 stop | NEAR | DOWN | 0.65 | 0.76 | 0.81 |
| 12-31 23:06 | +10 stop | ZEC | UP | 0.62 | 0.36 | -2.93 |
| 12-31 23:06 | +5 | HYPE | DOWN | 0.62 | 0.69 | 0.38 |
| 12-31 23:05 | +5 | HYPE | DOWN | 0.62 | 0.67 | 0.17 |
| 12-31 23:05 | +10 stop | HYPE | DOWN | 0.65 | 0.49 | -1.94 |
| 12-31 23:04 | +5 | XRP | DOWN | 0.70 | 0.80 | 0.73 |
| 12-31 23:04 | +10 stop | XRP | DOWN | 0.71 | 0.82 | 0.84 |
| 12-31 23:03 | +10 stop | HYPE | UP | 0.62 | 0.42 | -2.35 |
| 12-31 23:03 | +10 | ETH | DOWN | 0.71 | 0.89 | 1.58 |
| 12-31 23:03 | +5 | ETH | DOWN | 0.71 | 0.78 | 0.42 |
| 12-31 23:03 | +10 stop | BNB | DOWN | 0.66 | 0.83 | 1.42 |
| 12-31 23:03 | +20 | BNB | DOWN | 0.66 | 0.89 | 2.05 |
| 12-31 23:03 | +15 | BNB | DOWN | 0.66 | 0.83 | 1.41 |
| 12-31 23:03 | +10 | BNB | DOWN | 0.66 | 0.83 | 1.41 |
| 12-31 23:03 | +5 | BNB | DOWN | 0.66 | 0.83 | 1.42 |
| 12-31 23:03 | +10 stop | ETH | DOWN | 0.71 | 0.89 | 1.58 |
| 12-31 23:03 | +10 stop | ZEC | UP | 0.65 | 0.46 | -2.24 |
| 12-31 23:03 | +10 stop | DOGE | DOWN | 0.55 | 0.72 | 1.37 |
| 12-31 23:02 | +10 stop | NEAR | DOWN | 0.70 | 0.84 | 1.16 |
| 12-31 23:02 | +10 stop | XRP | DOWN | 0.62 | 0.45 | -2.05 |
| 12-31 23:02 | +5 | DOGE | DOWN | 0.63 | 0.72 | 0.58 |
| 12-31 23:02 | +10 stop | SOL | DOWN | 0.67 | 0.78 | 0.81 |
| 12-31 23:02 | +20 | SOL | DOWN | 0.67 | 0.87 | 1.76 |
| 12-31 23:02 | +15 | SOL | DOWN | 0.67 | 0.87 | 1.76 |
| 12-31 23:02 | +10 | SOL | DOWN | 0.67 | 0.78 | 0.81 |
| 12-31 23:02 | +5 | SOL | DOWN | 0.67 | 0.78 | 0.81 |
| 12-31 23:02 | +5 | XRP | DOWN | 0.60 | 0.69 | 0.58 |
| 12-31 23:01 | +10 stop | HYPE | DOWN | 0.63 | 0.47 | -1.95 |
| 12-31 23:01 | +20 | HYPE | DOWN | 0.63 | 0.95 | 2.96 |
| 12-31 23:01 | +15 | HYPE | DOWN | 0.63 | 0.79 | 1.31 |
| 12-31 23:01 | +10 | HYPE | DOWN | 0.62 | 0.79 | 1.42 |
| 12-31 23:01 | +5 | HYPE | DOWN | 0.59 | 0.65 | 0.24 |
| 12-31 23:01 | +10 stop | BTC | DOWN | 0.59 | 0.69 | 0.68 |
| 12-31 23:01 | +20 | BTC | DOWN | 0.59 | 0.81 | 1.92 |
| 12-31 23:01 | +15 | BTC | DOWN | 0.59 | 0.81 | 1.92 |
| 12-31 23:01 | +10 | BTC | DOWN | 0.59 | 0.69 | 0.68 |

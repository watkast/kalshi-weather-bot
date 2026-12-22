# Range-Scalp Bot

*Updated Tue Dec 22 01:12 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 95387 | 83211 | 12176 (250) | 0 | $-25567.02 | -4.3% |
| **+10¢** | 70655 | 56414 | 14241 (306) | 0 | $-24156.88 | -5.4% |
| **+15¢** | 59127 | 43808 | 15319 (390) | 0 | $-21633.04 | -5.8% |
| **+20¢** | 52582 | 36474 | 16108 (480) | 0 | $-19452.95 | -5.9% |
| **+10¢ (15¢ stop)** | 115179 | 114848 | 331 (199) | 0 | $-41623.67 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-22 01:02 | +20 | HYPE | DOWN | 0.71 | 0.91 | 1.85 |
| 12-22 01:02 | +10 | HYPE | DOWN | 0.71 | 0.83 | 0.97 |
| 12-22 01:02 | +5 | HYPE | DOWN | 0.69 | 0.76 | 0.42 |
| 12-22 01:01 | +10 stop | NEAR | DOWN | 0.71 | 0.83 | 0.95 |
| 12-22 01:01 | +20 | NEAR | DOWN | 0.71 | 0.92 | 1.86 |
| 12-22 01:01 | +15 | NEAR | DOWN | 0.71 | 0.87 | 1.37 |
| 12-22 01:01 | +10 | NEAR | DOWN | 0.71 | 0.83 | 0.95 |
| 12-22 01:01 | +5 | NEAR | DOWN | 0.71 | 0.76 | 0.22 |
| 12-22 00:55 | +10 stop | BNB | DOWN | 0.62 | 0.73 | 0.79 |
| 12-22 00:55 | +10 stop | XRP | DOWN | 0.71 | 0.84 | 1.05 |
| 12-22 00:55 | +10 stop | BTC | DOWN | 0.64 | 0.79 | 1.21 |
| 12-22 00:55 | +10 stop | ETH | DOWN | 0.67 | 0.81 | 1.13 |
| 12-22 00:53 | +10 stop | ETH | UP | 0.54 | 0.69 | 1.17 |
| 12-22 00:53 | +10 stop | BNB | UP | 0.61 | 0.45 | -1.95 |
| 12-22 00:53 | +5 | DOGE | DOWN | 0.65 | 0.79 | 1.12 |
| 12-22 00:52 | +10 stop | BTC | UP | 0.64 | 0.46 | -2.15 |
| 12-22 00:52 | +10 stop | HYPE | UP | 0.61 | 0.36 | -2.84 |
| 12-22 00:52 | +10 | HYPE | UP | 0.61 | no | -6.27 |
| 12-22 00:52 | +5 | HYPE | UP | 0.61 | no | -6.27 |
| 12-22 00:51 | +10 stop | ZEC | DOWN | 0.61 | 0.72 | 0.78 |
| 12-22 00:51 | +10 | ZEC | DOWN | 0.61 | 0.72 | 0.78 |
| 12-22 00:51 | +5 | ZEC | DOWN | 0.61 | 0.67 | 0.27 |
| 12-22 00:51 | +10 stop | XRP | UP | 0.67 | 0.49 | -2.14 |
| 12-22 00:51 | +10 stop | DOGE | DOWN | 0.59 | 0.79 | 1.71 |
| 12-22 00:51 | +15 | DOGE | DOWN | 0.59 | 0.79 | 1.71 |
| 12-22 00:51 | +10 | DOGE | DOWN | 0.59 | 0.79 | 1.71 |
| 12-22 00:51 | +5 | DOGE | DOWN | 0.59 | 0.67 | 0.47 |
| 12-22 00:50 | +10 stop | BNB | DOWN | 0.68 | 0.49 | -2.24 |
| 12-22 00:50 | +10 | BNB | DOWN | 0.68 | 0.85 | 1.45 |
| 12-22 00:50 | +10 stop | ETH | DOWN | 0.63 | 0.35 | -3.13 |
| 12-22 00:50 | +5 | BNB | DOWN | 0.66 | 0.73 | 0.40 |
| 12-22 00:50 | +10 stop | XRP | DOWN | 0.65 | 0.46 | -2.24 |
| 12-22 00:50 | +10 stop | BTC | DOWN | 0.59 | 0.34 | -2.83 |
| 12-22 00:49 | +10 stop | DOGE | DOWN | 0.62 | 0.78 | 1.30 |
| 12-22 00:49 | +20 | DOGE | DOWN | 0.62 | 0.82 | 1.72 |
| 12-22 00:49 | +15 | DOGE | DOWN | 0.63 | 0.78 | 1.20 |
| 12-22 00:49 | +10 | DOGE | DOWN | 0.63 | 0.78 | 1.20 |
| 12-22 00:49 | +5 | DOGE | DOWN | 0.62 | 0.78 | 1.30 |
| 12-22 00:49 | +10 stop | BNB | DOWN | 0.49 | 0.67 | 1.46 |
| 12-22 00:49 | +10 | BNB | DOWN | 0.49 | 0.67 | 1.46 |

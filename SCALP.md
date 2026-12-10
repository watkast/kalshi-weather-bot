# Range-Scalp Bot

*Updated Thu Dec 10 01:14 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 83599 | 72906 | 10693 (200) | 2 | $-22744.59 | -4.3% |
| **+10¢** | 62075 | 49558 | 12517 (252) | 2 | $-21537.00 | -5.5% |
| **+15¢** | 51984 | 38509 | 13475 (316) | 3 | $-19476.67 | -6.0% |
| **+20¢** | 46281 | 32108 | 14173 (391) | 3 | $-17599.80 | -6.1% |
| **+10¢ (15¢ stop)** | 101483 | 101213 | 270 (162) | 0 | $-37545.16 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-10 01:11 | +10 stop | HYPE | UP | 0.60 | 0.38 | -2.54 |
| 12-10 01:11 | +10 stop | ETH | DOWN | 0.66 | 0.79 | 1.02 |
| 12-10 01:11 | +10 | ETH | DOWN | 0.64 | 0.79 | 1.22 |
| 12-10 01:11 | +5 | DOGE | DOWN | 0.45 | 0.54 | 0.54 |
| 12-10 01:10 | +10 stop | BTC | UP | 0.69 | 0.44 | -2.83 |
| 12-10 01:10 | +10 stop | DOGE | DOWN | 0.59 | 0.81 | 1.92 |
| 12-10 01:10 | +10 | DOGE | DOWN | 0.58 | 0.81 | 2.01 |
| 12-10 01:10 | +5 | DOGE | DOWN | 0.58 | 0.66 | 0.46 |
| 12-10 01:10 | +10 | NEAR | DOWN | 0.65 | 0.84 | 1.64 |
| 12-10 01:10 | +5 | NEAR | DOWN | 0.65 | 0.84 | 1.64 |
| 12-10 01:10 | +10 stop | NEAR | DOWN | 0.65 | 0.84 | 1.64 |
| 12-10 01:10 | +10 stop | NEAR | UP | 0.38 | 0.56 | 1.45 |
| 12-10 01:10 | +10 stop | XRP | UP | 0.45 | 0.59 | 1.05 |
| 12-10 01:09 | +10 stop | DOGE | UP | 0.55 | 0.36 | -2.25 |
| 12-10 01:09 | +10 stop | SOL | DOWN | 0.57 | 0.72 | 1.17 |
| 12-10 01:09 | +5 | SOL | DOWN | 0.57 | 0.72 | 1.17 |
| 12-10 01:08 | +5 | NEAR | DOWN | 0.57 | 0.68 | 0.76 |
| 12-10 01:08 | +10 stop | HYPE | DOWN | 0.70 | 0.53 | -2.03 |
| 12-10 01:08 | +10 | HYPE | DOWN | 0.69 | 0.79 | 0.73 |
| 12-10 01:08 | +10 stop | BTC | UP | 0.67 | 0.87 | 1.76 |
| 12-10 01:08 | +5 | ZEC | DOWN | 0.65 | 0.71 | 0.29 |
| 12-10 01:07 | +5 | DOGE | DOWN | 0.55 | 0.62 | 0.35 |
| 12-10 01:07 | +10 stop | NEAR | DOWN | 0.57 | 0.40 | -2.04 |
| 12-10 01:07 | +10 | NEAR | DOWN | 0.56 | 0.68 | 0.86 |
| 12-10 01:07 | +5 | NEAR | DOWN | 0.56 | 0.62 | 0.26 |
| 12-10 01:07 | +10 stop | BNB | DOWN | 0.54 | 0.33 | -2.44 |
| 12-10 01:06 | +10 stop | XRP | UP | 0.57 | 0.72 | 1.17 |
| 12-10 01:06 | +10 stop | SOL | DOWN | 0.64 | 0.74 | 0.69 |
| 12-10 01:06 | +10 stop | HYPE | DOWN | 0.53 | 0.71 | 1.47 |
| 12-10 01:06 | +10 | HYPE | DOWN | 0.53 | 0.71 | 1.44 |
| 12-10 01:06 | +10 stop | BNB | UP | 0.59 | 0.33 | -2.90 |
| 12-10 01:06 | +10 stop | DOGE | DOWN | 0.56 | 0.31 | -2.83 |
| 12-10 01:06 | +10 | DOGE | DOWN | 0.56 | 0.70 | 1.07 |
| 12-10 01:06 | +5 | DOGE | DOWN | 0.56 | 0.61 | 0.15 |
| 12-10 01:06 | +10 stop | BTC | UP | 0.63 | 0.47 | -1.95 |
| 12-10 01:05 | +10 stop | ZEC | DOWN | 0.62 | 0.76 | 1.10 |
| 12-10 01:05 | +20 | ZEC | DOWN | 0.63 | 0.84 | 1.83 |
| 12-10 01:05 | +15 | ZEC | DOWN | 0.63 | 0.79 | 1.31 |
| 12-10 01:05 | +10 | ZEC | DOWN | 0.63 | 0.76 | 1.00 |
| 12-10 01:05 | +5 | ZEC | DOWN | 0.62 | 0.69 | 0.38 |

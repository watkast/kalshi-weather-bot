# Range-Scalp Bot

*Updated Mon Dec 14 02:58 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 86058 | 75044 | 11014 (215) | 0 | $-23379.75 | -4.3% |
| **+10¢** | 63911 | 51026 | 12885 (269) | 0 | $-22043.09 | -5.5% |
| **+15¢** | 53488 | 39611 | 13877 (338) | 0 | $-19994.66 | -6.0% |
| **+20¢** | 47598 | 32998 | 14600 (415) | 0 | $-18129.02 | -6.1% |
| **+10¢ (15¢ stop)** | 104388 | 104101 | 287 (174) | 0 | $-38298.79 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-14 02:54 | +10 stop | ETH | UP | 0.50 | 0.34 | -1.92 |
| 12-14 02:54 | +10 stop | SOL | DOWN | 0.69 | 0.86 | 1.47 |
| 12-14 02:53 | +10 stop | DOGE | DOWN | 0.70 | 0.84 | 1.15 |
| 12-14 02:53 | +10 stop | BTC | DOWN | 0.49 | 0.59 | 0.65 |
| 12-14 02:53 | +10 stop | XRP | DOWN | 0.49 | 0.59 | 0.65 |
| 12-14 02:53 | +10 stop | DOGE | DOWN | 0.50 | 0.64 | 1.05 |
| 12-14 02:53 | +10 stop | BNB | DOWN | 0.49 | 0.61 | 0.85 |
| 12-14 02:53 | +10 stop | HYPE | DOWN | 0.65 | 0.79 | 1.12 |
| 12-14 02:53 | +5 | HYPE | DOWN | 0.65 | 0.70 | 0.19 |
| 12-14 02:53 | +10 stop | SOL | DOWN | 0.46 | 0.58 | 0.84 |
| 12-14 02:52 | +10 stop | XRP | UP | 0.49 | 0.61 | 0.85 |
| 12-14 02:52 | +10 stop | BNB | UP | 0.45 | 0.59 | 1.05 |
| 12-14 02:52 | +10 stop | DOGE | UP | 0.45 | 0.56 | 0.74 |
| 12-14 02:52 | +10 stop | SOL | DOWN | 0.39 | 0.57 | 1.45 |
| 12-14 02:51 | +5 | HYPE | DOWN | 0.54 | 0.59 | 0.15 |
| 12-14 02:51 | +5 | BTC | DOWN | 0.58 | 0.72 | 1.07 |
| 12-14 02:50 | +5 | SOL | DOWN | 0.70 | 0.86 | 1.36 |
| 12-14 02:50 | +10 stop | BTC | DOWN | 0.69 | 0.53 | -1.93 |
| 12-14 02:50 | +10 | BTC | DOWN | 0.69 | 0.79 | 0.73 |
| 12-14 02:50 | +5 | BTC | DOWN | 0.69 | 0.74 | 0.21 |
| 12-14 02:50 | +5 | DOGE | DOWN | 0.71 | 0.84 | 1.05 |
| 12-14 02:50 | +10 stop | SOL | DOWN | 0.71 | 0.56 | -1.83 |
| 12-14 02:50 | +10 | SOL | DOWN | 0.71 | 0.86 | 1.26 |
| 12-14 02:50 | +5 | ETH | DOWN | 0.59 | 0.65 | 0.28 |
| 12-14 02:50 | +10 stop | BNB | DOWN | 0.57 | 0.36 | -2.45 |
| 12-14 02:50 | +10 | BNB | DOWN | 0.59 | 0.74 | 1.19 |
| 12-14 02:50 | +5 | BNB | DOWN | 0.59 | 0.74 | 1.19 |
| 12-14 02:50 | +5 | DOGE | DOWN | 0.66 | 0.71 | 0.19 |
| 12-14 02:49 | +5 | XRP | DOWN | 0.59 | 0.66 | 0.37 |
| 12-14 02:47 | +10 stop | ETH | DOWN | 0.66 | 0.49 | -2.04 |
| 12-14 02:47 | +20 | ETH | DOWN | 0.66 | 0.86 | 1.75 |
| 12-14 02:47 | +15 | ETH | DOWN | 0.66 | 0.81 | 1.23 |
| 12-14 02:47 | +10 | ETH | DOWN | 0.66 | 0.81 | 1.23 |
| 12-14 02:47 | +5 | ETH | DOWN | 0.66 | 0.71 | 0.19 |
| 12-14 02:47 | +10 stop | NEAR | DOWN | 0.70 | 0.82 | 0.94 |
| 12-14 02:47 | +20 | NEAR | DOWN | 0.70 | 0.94 | 2.19 |
| 12-14 02:47 | +15 | NEAR | DOWN | 0.70 | 0.85 | 1.26 |
| 12-14 02:47 | +10 | NEAR | DOWN | 0.71 | 0.82 | 0.84 |
| 12-14 02:47 | +5 | NEAR | DOWN | 0.70 | 0.82 | 0.94 |
| 12-14 02:47 | +10 stop | HYPE | DOWN | 0.61 | 0.46 | -1.85 |

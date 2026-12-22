# Range-Scalp Bot

*Updated Tue Dec 22 02:13 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 95469 | 83286 | 12183 (250) | 4 | $-25573.32 | -4.3% |
| **+10¢** | 70706 | 56458 | 14248 (306) | 5 | $-24157.48 | -5.4% |
| **+15¢** | 59167 | 43840 | 15327 (390) | 6 | $-21634.85 | -5.8% |
| **+20¢** | 52613 | 36496 | 16117 (480) | 6 | $-19465.39 | -5.9% |
| **+10¢ (15¢ stop)** | 115270 | 114939 | 331 (199) | 2 | $-41643.85 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-22 02:13 | +10 stop | BTC | UP | 0.61 | open |  |
| 12-22 02:13 | +20 | BTC | UP | 0.61 | open |  |
| 12-22 02:13 | +15 | BTC | UP | 0.61 | open |  |
| 12-22 02:13 | +10 | BTC | UP | 0.60 | open |  |
| 12-22 02:13 | +5 | BTC | UP | 0.60 | open |  |
| 12-22 02:13 | +10 stop | BNB | DOWN | 0.64 | open |  |
| 12-22 02:13 | +15 | BNB | DOWN | 0.64 | open |  |
| 12-22 02:13 | +10 | BNB | DOWN | 0.63 | open |  |
| 12-22 02:13 | +5 | BNB | DOWN | 0.63 | open |  |
| 12-22 02:12 | +10 stop | NEAR | DOWN | 0.63 | 0.73 | 0.69 |
| 12-22 02:12 | +15 | NEAR | DOWN | 0.63 | 0.84 | 1.83 |
| 12-22 02:12 | +5 | NEAR | DOWN | 0.63 | 0.73 | 0.69 |
| 12-22 02:12 | +10 stop | HYPE | UP | 0.43 | 0.62 | 1.55 |
| 12-22 02:12 | +10 stop | SOL | DOWN | 0.70 | 0.97 | 2.55 |
| 12-22 02:11 | +10 stop | XRP | DOWN | 0.63 | 0.39 | -2.74 |
| 12-22 02:11 | +5 | HYPE | DOWN | 0.67 | 0.78 | 0.81 |
| 12-22 02:11 | +10 stop | BNB | UP | 0.66 | 0.79 | 1.02 |
| 12-22 02:11 | +10 stop | ETH | DOWN | 0.45 | 0.63 | 1.45 |
| 12-22 02:11 | +5 | ETH | DOWN | 0.45 | 0.63 | 1.45 |
| 12-22 02:10 | +10 stop | XRP | DOWN | 0.60 | 0.70 | 0.68 |
| 12-22 02:10 | +10 stop | BTC | UP | 0.64 | 0.80 | 1.31 |
| 12-22 02:10 | +15 | BTC | UP | 0.63 | 0.80 | 1.41 |
| 12-22 02:10 | +10 | BTC | UP | 0.63 | 0.80 | 1.41 |
| 12-22 02:10 | +5 | BTC | UP | 0.63 | 0.70 | 0.38 |
| 12-22 02:10 | +10 stop | DOGE | UP | 0.67 | 0.84 | 1.44 |
| 12-22 02:10 | +15 | DOGE | UP | 0.68 | 0.84 | 1.34 |
| 12-22 02:10 | +10 | DOGE | UP | 0.68 | 0.84 | 1.34 |
| 12-22 02:10 | +5 | DOGE | UP | 0.68 | 0.84 | 1.34 |
| 12-22 02:10 | +10 stop | SOL | DOWN | 0.58 | 0.71 | 0.97 |
| 12-22 02:10 | +10 stop | BNB | UP | 0.68 | 0.51 | -2.04 |
| 12-22 02:10 | +15 | BNB | UP | 0.68 | 0.84 | 1.34 |
| 12-22 02:10 | +10 | BNB | UP | 0.68 | 0.79 | 0.82 |
| 12-22 02:10 | +5 | BNB | UP | 0.68 | 0.79 | 0.82 |
| 12-22 02:10 | +10 stop | HYPE | DOWN | 0.68 | 0.38 | -3.33 |
| 12-22 02:09 | +10 stop | SOL | UP | 0.71 | 0.52 | -2.23 |
| 12-22 02:09 | +5 | SOL | UP | 0.71 | open |  |
| 12-22 02:09 | +10 stop | XRP | UP | 0.56 | 0.36 | -2.35 |
| 12-22 02:09 | +10 stop | ETH | UP | 0.61 | 0.73 | 0.89 |
| 12-22 02:09 | +10 stop | HYPE | UP | 0.45 | 0.59 | 1.05 |
| 12-22 02:09 | +10 stop | NEAR | DOWN | 0.65 | 0.47 | -2.14 |

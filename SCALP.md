# Range-Scalp Bot

*Updated Tue Dec 01 07:09 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 77137 | 67263 | 9874 (172) | 0 | $-21059.43 | -4.3% |
| **+10¢** | 57415 | 45874 | 11541 (219) | 1 | $-19767.82 | -5.5% |
| **+15¢** | 48079 | 35653 | 12426 (279) | 3 | $-17809.01 | -5.9% |
| **+20¢** | 42775 | 29702 | 13073 (348) | 6 | $-16148.99 | -6.0% |
| **+10¢ (15¢ stop)** | 93936 | 93707 | 229 (138) | 1 | $-34916.51 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-01 07:08 | +10 stop | BNB | DOWN | 0.65 | open |  |
| 12-01 07:08 | +15 | BNB | DOWN | 0.65 | open |  |
| 12-01 07:08 | +5 | BNB | DOWN | 0.65 | 0.70 | 0.19 |
| 12-01 07:07 | +10 stop | NEAR | DOWN | 0.62 | 0.78 | 1.30 |
| 12-01 07:07 | +15 | HYPE | DOWN | 0.67 | 0.85 | 1.54 |
| 12-01 07:07 | +10 | HYPE | DOWN | 0.67 | 0.85 | 1.54 |
| 12-01 07:06 | +10 stop | HYPE | DOWN | 0.71 | 0.85 | 1.16 |
| 12-01 07:06 | +5 | HYPE | DOWN | 0.71 | 0.85 | 1.16 |
| 12-01 07:06 | +10 stop | ZEC | DOWN | 0.62 | 0.75 | 0.99 |
| 12-01 07:06 | +10 stop | ETH | DOWN | 0.62 | 0.81 | 1.62 |
| 12-01 07:06 | +10 | ETH | DOWN | 0.63 | 0.81 | 1.52 |
| 12-01 07:06 | +5 | ETH | DOWN | 0.63 | 0.68 | 0.17 |
| 12-01 07:06 | +5 | BTC | DOWN | 0.70 | 0.77 | 0.42 |
| 12-01 07:06 | +10 stop | XRP | DOWN | 0.69 | 0.79 | 0.73 |
| 12-01 07:06 | +10 | XRP | DOWN | 0.68 | 0.79 | 0.82 |
| 12-01 07:06 | +5 | XRP | DOWN | 0.68 | 0.73 | 0.20 |
| 12-01 07:05 | +5 | XRP | DOWN | 0.68 | 0.74 | 0.30 |
| 12-01 07:04 | +10 stop | ZEC | UP | 0.69 | 0.47 | -2.53 |
| 12-01 07:04 | +10 stop | HYPE | UP | 0.54 | 0.34 | -2.34 |
| 12-01 07:04 | +10 stop | DOGE | DOWN | 0.67 | 0.78 | 0.81 |
| 12-01 07:04 | +10 | DOGE | DOWN | 0.69 | 0.88 | 1.67 |
| 12-01 07:04 | +5 | DOGE | DOWN | 0.67 | 0.75 | 0.50 |
| 12-01 07:04 | +10 stop | BNB | UP | 0.64 | 0.49 | -1.85 |
| 12-01 07:03 | +10 stop | BNB | DOWN | 0.65 | 0.48 | -2.04 |
| 12-01 07:03 | +10 | BNB | DOWN | 0.66 | open |  |
| 12-01 07:03 | +5 | BNB | DOWN | 0.66 | 0.72 | 0.29 |
| 12-01 07:02 | +10 stop | ZEC | DOWN | 0.61 | 0.45 | -1.95 |
| 12-01 07:02 | +10 stop | DOGE | DOWN | 0.65 | 0.75 | 0.70 |
| 12-01 07:02 | +20 | DOGE | DOWN | 0.65 | 0.88 | 2.06 |
| 12-01 07:02 | +15 | DOGE | DOWN | 0.66 | 0.88 | 1.96 |
| 12-01 07:02 | +10 | DOGE | DOWN | 0.65 | 0.75 | 0.70 |
| 12-01 07:02 | +5 | DOGE | DOWN | 0.65 | 0.71 | 0.29 |
| 12-01 07:02 | +10 stop | NEAR | DOWN | 0.66 | 0.50 | -1.94 |
| 12-01 07:02 | +20 | NEAR | DOWN | 0.66 | open |  |
| 12-01 07:02 | +15 | NEAR | DOWN | 0.66 | open |  |
| 12-01 07:02 | +10 | NEAR | DOWN | 0.67 | 0.78 | 0.81 |
| 12-01 07:02 | +5 | NEAR | DOWN | 0.67 | 0.78 | 0.81 |
| 12-01 07:02 | +10 stop | ETH | DOWN | 0.69 | 0.80 | 0.83 |
| 12-01 07:02 | +20 | ETH | DOWN | 0.69 | open |  |
| 12-01 07:02 | +15 | ETH | DOWN | 0.69 | open |  |

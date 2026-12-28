# Range-Scalp Bot

*Updated Mon Dec 28 01:14 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 104002 | 90760 | 13242 (270) | 4 | $-27778.67 | -4.2% |
| **+10¢** | 76874 | 61349 | 15525 (329) | 4 | $-26541.67 | -5.5% |
| **+15¢** | 64296 | 47619 | 16677 (413) | 5 | $-23681.06 | -5.9% |
| **+20¢** | 57211 | 39664 | 17547 (513) | 5 | $-21312.40 | -5.9% |
| **+10¢ (15¢ stop)** | 125145 | 124778 | 367 (219) | 0 | $-44430.84 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-28 01:11 | +10 stop | NEAR | UP | 0.68 | 0.45 | -2.64 |
| 12-28 01:10 | +10 stop | HYPE | UP | 0.71 | 0.88 | 1.47 |
| 12-28 01:10 | +10 stop | NEAR | DOWN | 0.61 | 0.31 | -3.32 |
| 12-28 01:09 | +10 stop | NEAR | UP | 0.68 | 0.41 | -3.03 |
| 12-28 01:07 | +10 stop | BNB | UP | 0.61 | 0.71 | 0.68 |
| 12-28 01:07 | +10 stop | NEAR | UP | 0.39 | 0.54 | 1.15 |
| 12-28 01:07 | +10 stop | NEAR | UP | 0.55 | 0.65 | 0.66 |
| 12-28 01:03 | +10 stop | ETH | UP | 0.61 | 0.76 | 1.20 |
| 12-28 01:02 | +10 stop | BTC | UP | 0.66 | 0.89 | 2.07 |
| 12-28 01:02 | +10 stop | HYPE | UP | 0.64 | 0.76 | 0.90 |
| 12-28 01:02 | +10 stop | BNB | UP | 0.68 | 0.80 | 0.92 |
| 12-28 01:02 | +10 stop | NEAR | UP | 0.66 | 0.83 | 1.44 |
| 12-28 01:02 | +10 stop | DOGE | UP | 0.67 | 0.80 | 1.02 |
| 12-28 01:02 | +20 | DOGE | UP | 0.67 | 0.88 | 1.86 |
| 12-28 01:02 | +15 | DOGE | UP | 0.67 | 0.82 | 1.23 |
| 12-28 01:02 | +10 | DOGE | UP | 0.67 | 0.80 | 1.02 |
| 12-28 01:02 | +5 | DOGE | UP | 0.67 | 0.80 | 1.02 |
| 12-28 01:01 | +10 stop | BNB | DOWN | 0.62 | 0.42 | -2.35 |
| 12-28 01:01 | +20 | BNB | DOWN | 0.62 | open |  |
| 12-28 01:01 | +15 | BNB | DOWN | 0.62 | open |  |
| 12-28 01:01 | +10 | BNB | DOWN | 0.62 | open |  |
| 12-28 01:01 | +5 | BNB | DOWN | 0.62 | open |  |
| 12-28 01:01 | +10 stop | BTC | DOWN | 0.67 | 0.51 | -1.94 |
| 12-28 01:01 | +20 | BTC | DOWN | 0.67 | open |  |
| 12-28 01:01 | +15 | BTC | DOWN | 0.65 | open |  |
| 12-28 01:01 | +10 | BTC | DOWN | 0.65 | open |  |
| 12-28 01:01 | +5 | BTC | DOWN | 0.65 | open |  |
| 12-28 01:01 | +10 stop | ETH | DOWN | 0.66 | 0.38 | -3.13 |
| 12-28 01:01 | +20 | ETH | DOWN | 0.66 | open |  |
| 12-28 01:01 | +15 | ETH | DOWN | 0.65 | open |  |
| 12-28 01:01 | +10 | ETH | DOWN | 0.65 | open |  |
| 12-28 01:01 | +5 | ETH | DOWN | 0.65 | open |  |
| 12-28 01:01 | +10 stop | HYPE | DOWN | 0.69 | 0.53 | -1.93 |
| 12-28 01:01 | +20 | HYPE | DOWN | 0.68 | open |  |
| 12-28 01:01 | +15 | HYPE | DOWN | 0.68 | open |  |
| 12-28 01:01 | +10 | HYPE | DOWN | 0.68 | 0.79 | 0.82 |
| 12-28 01:01 | +5 | HYPE | DOWN | 0.69 | 0.79 | 0.73 |
| 12-28 01:01 | +10 stop | NEAR | DOWN | 0.63 | 0.43 | -2.35 |
| 12-28 01:01 | +20 | NEAR | DOWN | 0.65 | 0.87 | 1.96 |
| 12-28 01:01 | +15 | NEAR | DOWN | 0.65 | 0.87 | 1.96 |

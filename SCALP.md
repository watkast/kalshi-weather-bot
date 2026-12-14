# Range-Scalp Bot

*Updated Mon Dec 14 12:12 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 86245 | 75215 | 11030 (216) | 2 | $-23370.48 | -4.3% |
| **+10¢** | 64038 | 51133 | 12905 (270) | 2 | $-22027.52 | -5.5% |
| **+15¢** | 53599 | 39700 | 13899 (339) | 2 | $-19974.56 | -5.9% |
| **+20¢** | 47698 | 33075 | 14623 (417) | 2 | $-18082.46 | -6.0% |
| **+10¢ (15¢ stop)** | 104598 | 104310 | 288 (175) | 2 | $-38362.49 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-14 12:12 | +5 | DOGE | DOWN | 0.56 | open |  |
| 12-14 12:11 | +10 stop | NEAR | DOWN | 0.59 | open |  |
| 12-14 12:11 | +10 stop | DOGE | DOWN | 0.47 | open |  |
| 12-14 12:11 | +20 | DOGE | DOWN | 0.47 | open |  |
| 12-14 12:11 | +15 | DOGE | DOWN | 0.47 | open |  |
| 12-14 12:11 | +10 | DOGE | DOWN | 0.47 | open |  |
| 12-14 12:11 | +5 | DOGE | DOWN | 0.46 | 0.54 | 0.44 |
| 12-14 12:04 | +10 stop | HYPE | DOWN | 0.60 | 0.82 | 1.92 |
| 12-14 12:04 | +5 | BNB | DOWN | 0.66 | 0.76 | 0.71 |
| 12-14 12:03 | +10 stop | BNB | DOWN | 0.62 | 0.76 | 1.10 |
| 12-14 12:03 | +5 | BNB | DOWN | 0.62 | 0.67 | 0.17 |
| 12-14 12:03 | +10 stop | BTC | DOWN | 0.64 | 0.74 | 0.69 |
| 12-14 12:03 | +20 | BTC | DOWN | 0.64 | 0.85 | 1.84 |
| 12-14 12:03 | +15 | BTC | DOWN | 0.64 | 0.79 | 1.21 |
| 12-14 12:03 | +10 | BTC | DOWN | 0.64 | 0.74 | 0.69 |
| 12-14 12:03 | +5 | BTC | DOWN | 0.64 | 0.70 | 0.28 |
| 12-14 12:03 | +10 stop | NEAR | UP | 0.62 | 0.42 | -2.34 |
| 12-14 12:03 | +20 | NEAR | UP | 0.62 | open |  |
| 12-14 12:03 | +15 | NEAR | UP | 0.62 | open |  |
| 12-14 12:03 | +10 | NEAR | UP | 0.62 | open |  |
| 12-14 12:03 | +5 | NEAR | UP | 0.62 | open |  |
| 12-14 12:02 | +10 stop | BNB | DOWN | 0.59 | 0.69 | 0.68 |
| 12-14 12:02 | +20 | BNB | DOWN | 0.60 | 0.89 | 2.67 |
| 12-14 12:02 | +15 | BNB | DOWN | 0.60 | 0.76 | 1.31 |
| 12-14 12:02 | +10 | BNB | DOWN | 0.60 | 0.76 | 1.27 |
| 12-14 12:02 | +5 | BNB | DOWN | 0.60 | 0.69 | 0.55 |
| 12-14 12:02 | +10 stop | DOGE | DOWN | 0.68 | 0.81 | 1.06 |
| 12-14 12:02 | +20 | DOGE | DOWN | 0.68 | 0.89 | 1.90 |
| 12-14 12:02 | +15 | DOGE | DOWN | 0.68 | 0.85 | 1.48 |
| 12-14 12:02 | +10 | DOGE | DOWN | 0.68 | 0.81 | 1.06 |
| 12-14 12:02 | +5 | DOGE | DOWN | 0.68 | 0.74 | 0.33 |
| 12-14 12:02 | +10 stop | HYPE | DOWN | 0.68 | 0.53 | -1.84 |
| 12-14 12:02 | +20 | HYPE | DOWN | 0.68 | 0.89 | 1.87 |
| 12-14 12:02 | +15 | HYPE | DOWN | 0.68 | 0.83 | 1.24 |
| 12-14 12:02 | +10 | HYPE | DOWN | 0.68 | 0.82 | 1.13 |
| 12-14 12:02 | +5 | HYPE | DOWN | 0.68 | 0.82 | 1.13 |
| 12-14 11:58 | +10 stop | SOL | UP | 0.67 | yes | 3.14 |
| 12-14 11:58 | +20 | SOL | UP | 0.66 | yes | 3.24 |
| 12-14 11:58 | +15 | SOL | UP | 0.67 | yes | 3.14 |
| 12-14 11:58 | +10 | SOL | UP | 0.66 | yes | 3.24 |

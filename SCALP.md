# Range-Scalp Bot

*Updated Wed Dec 16 23:39 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 87748 | 76509 | 11239 (224) | 3 | $-23820.66 | -4.3% |
| **+10¢** | 65131 | 51998 | 13133 (279) | 3 | $-22375.54 | -5.5% |
| **+15¢** | 54515 | 40378 | 14137 (353) | 3 | $-20190.97 | -5.9% |
| **+20¢** | 48518 | 33646 | 14872 (433) | 4 | $-18248.16 | -6.0% |
| **+10¢ (15¢ stop)** | 106266 | 105966 | 300 (182) | 2 | $-38796.48 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-16 23:39 | +10 stop | DOGE | DOWN | 0.66 | open |  |
| 12-16 23:39 | +15 | DOGE | DOWN | 0.66 | open |  |
| 12-16 23:39 | +10 | DOGE | DOWN | 0.66 | open |  |
| 12-16 23:39 | +5 | DOGE | DOWN | 0.66 | open |  |
| 12-16 23:37 | +10 stop | NEAR | UP | 0.65 | open |  |
| 12-16 23:35 | +5 | NEAR | DOWN | 0.58 | open |  |
| 12-16 23:35 | +10 stop | NEAR | DOWN | 0.58 | 0.41 | -2.05 |
| 12-16 23:35 | +15 | NEAR | DOWN | 0.58 | open |  |
| 12-16 23:35 | +10 | NEAR | DOWN | 0.58 | open |  |
| 12-16 23:35 | +5 | NEAR | DOWN | 0.58 | 0.64 | 0.25 |
| 12-16 23:34 | +10 stop | HYPE | UP | 0.67 | 0.79 | 0.95 |
| 12-16 23:33 | +10 stop | BNB | DOWN | 0.70 | 0.82 | 0.94 |
| 12-16 23:33 | +20 | BNB | DOWN | 0.70 | open |  |
| 12-16 23:33 | +15 | BNB | DOWN | 0.70 | 0.86 | 1.36 |
| 12-16 23:33 | +10 | BNB | DOWN | 0.70 | 0.82 | 0.94 |
| 12-16 23:33 | +5 | BNB | DOWN | 0.70 | 0.82 | 0.94 |
| 12-16 23:31 | +10 stop | NEAR | DOWN | 0.61 | 0.72 | 0.78 |
| 12-16 23:31 | +20 | NEAR | DOWN | 0.61 | open |  |
| 12-16 23:31 | +15 | NEAR | DOWN | 0.61 | 0.79 | 1.51 |
| 12-16 23:31 | +10 | NEAR | DOWN | 0.61 | 0.72 | 0.78 |
| 12-16 23:31 | +5 | NEAR | DOWN | 0.61 | 0.72 | 0.78 |
| 12-16 23:31 | +10 stop | HYPE | DOWN | 0.61 | 0.43 | -2.15 |
| 12-16 23:31 | +20 | HYPE | DOWN | 0.61 | open |  |
| 12-16 23:31 | +15 | HYPE | DOWN | 0.61 | open |  |
| 12-16 23:31 | +10 | HYPE | DOWN | 0.60 | open |  |
| 12-16 23:31 | +5 | HYPE | DOWN | 0.60 | open |  |
| 12-16 23:31 | +10 stop | BTC | DOWN | 0.68 | 0.78 | 0.71 |
| 12-16 23:31 | +20 | BTC | DOWN | 0.68 | 0.89 | 1.87 |
| 12-16 23:31 | +15 | BTC | DOWN | 0.68 | 0.84 | 1.34 |
| 12-16 23:31 | +10 | BTC | DOWN | 0.68 | 0.78 | 0.71 |
| 12-16 23:31 | +5 | BTC | DOWN | 0.68 | 0.76 | 0.51 |
| 12-16 23:31 | +10 stop | DOGE | DOWN | 0.66 | 0.78 | 0.91 |
| 12-16 23:31 | +20 | DOGE | DOWN | 0.66 | open |  |
| 12-16 23:31 | +15 | DOGE | DOWN | 0.66 | 0.81 | 1.23 |
| 12-16 23:31 | +10 | DOGE | DOWN | 0.66 | 0.78 | 0.91 |
| 12-16 23:31 | +5 | DOGE | DOWN | 0.66 | 0.72 | 0.29 |
| 12-16 23:28 | +5 | NEAR | DOWN | 0.63 | yes | -6.47 |
| 12-16 23:27 | +10 stop | NEAR | DOWN | 0.51 | 0.62 | 0.75 |
| 12-16 23:27 | +15 | NEAR | DOWN | 0.51 | yes | -5.28 |
| 12-16 23:27 | +10 | NEAR | DOWN | 0.52 | yes | -5.39 |

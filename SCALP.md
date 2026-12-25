# Range-Scalp Bot

*Updated Fri Dec 25 23:54 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 100734 | 87907 | 12827 (263) | 5 | $-26830.42 | -4.2% |
| **+10¢** | 74498 | 59467 | 15031 (321) | 6 | $-25579.43 | -5.5% |
| **+15¢** | 62335 | 46181 | 16154 (405) | 7 | $-22837.80 | -5.8% |
| **+20¢** | 55442 | 38435 | 17007 (504) | 7 | $-20608.38 | -5.9% |
| **+10¢ (15¢ stop)** | 121293 | 120933 | 360 (214) | 6 | $-43316.14 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-25 23:54 | +5 | BNB | UP | 0.52 | 0.62 | 0.65 |
| 12-25 23:53 | +5 | ETH | DOWN | 0.69 | open |  |
| 12-25 23:53 | +10 stop | BTC | DOWN | 0.69 | open |  |
| 12-25 23:53 | +5 | NEAR | DOWN | 0.70 | open |  |
| 12-25 23:53 | +10 stop | DOGE | DOWN | 0.64 | open |  |
| 12-25 23:53 | +5 | DOGE | DOWN | 0.64 | open |  |
| 12-25 23:53 | +10 stop | ETH | DOWN | 0.58 | open |  |
| 12-25 23:53 | +15 | ETH | DOWN | 0.58 | open |  |
| 12-25 23:53 | +10 | ETH | DOWN | 0.58 | open |  |
| 12-25 23:53 | +5 | ETH | DOWN | 0.58 | 0.66 | 0.46 |
| 12-25 23:52 | +10 stop | XRP | DOWN | 0.59 | open |  |
| 12-25 23:52 | +10 stop | NEAR | DOWN | 0.69 | open |  |
| 12-25 23:52 | +10 | NEAR | DOWN | 0.68 | open |  |
| 12-25 23:52 | +10 stop | BNB | UP | 0.57 | open |  |
| 12-25 23:52 | +20 | BNB | UP | 0.57 | open |  |
| 12-25 23:52 | +15 | BNB | UP | 0.57 | open |  |
| 12-25 23:52 | +10 | BNB | UP | 0.57 | open |  |
| 12-25 23:52 | +5 | BNB | UP | 0.57 | 0.63 | 0.25 |
| 12-25 23:52 | +5 | NEAR | DOWN | 0.68 | 0.74 | 0.30 |
| 12-25 23:51 | +10 stop | BTC | DOWN | 0.69 | 0.79 | 0.73 |
| 12-25 23:51 | +10 stop | ETH | DOWN | 0.62 | 0.73 | 0.79 |
| 12-25 23:51 | +10 stop | SOL | DOWN | 0.70 | 0.80 | 0.73 |
| 12-25 23:51 | +10 stop | DOGE | DOWN | 0.65 | 0.78 | 1.01 |
| 12-25 23:51 | +10 stop | ETH | UP | 0.48 | 0.59 | 0.75 |
| 12-25 23:51 | +5 | XRP | UP | 0.60 | open |  |
| 12-25 23:50 | +10 stop | SOL | UP | 0.57 | 0.41 | -1.95 |
| 12-25 23:50 | +10 stop | NEAR | DOWN | 0.50 | 0.65 | 1.16 |
| 12-25 23:50 | +10 | NEAR | DOWN | 0.51 | 0.65 | 1.06 |
| 12-25 23:50 | +5 | NEAR | DOWN | 0.50 | 0.57 | 0.34 |
| 12-25 23:49 | +10 stop | DOGE | DOWN | 0.70 | 0.48 | -2.53 |
| 12-25 23:49 | +20 | DOGE | DOWN | 0.70 | open |  |
| 12-25 23:49 | +15 | DOGE | DOWN | 0.70 | open |  |
| 12-25 23:49 | +10 | DOGE | DOWN | 0.70 | open |  |
| 12-25 23:49 | +5 | DOGE | DOWN | 0.70 | 0.78 | 0.52 |
| 12-25 23:49 | +10 stop | BTC | DOWN | 0.65 | 0.46 | -2.24 |
| 12-25 23:49 | +10 stop | BNB | DOWN | 0.54 | 0.20 | -3.70 |
| 12-25 23:48 | +10 stop | ETH | DOWN | 0.58 | 0.41 | -2.05 |
| 12-25 23:48 | +20 | ETH | DOWN | 0.58 | open |  |
| 12-25 23:48 | +15 | ETH | DOWN | 0.58 | 0.73 | 1.18 |
| 12-25 23:48 | +10 | ETH | DOWN | 0.58 | 0.69 | 0.77 |

# Range-Scalp Bot

*Updated Fri Dec 25 04:27 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 99667 | 86938 | 12729 (258) | 2 | $-26858.97 | -4.3% |
| **+10¢** | 73751 | 58850 | 14901 (315) | 2 | $-25532.06 | -5.5% |
| **+15¢** | 61713 | 45702 | 16011 (399) | 4 | $-22800.26 | -5.9% |
| **+20¢** | 54883 | 38038 | 16845 (495) | 5 | $-20573.42 | -6.0% |
| **+10¢ (15¢ stop)** | 120097 | 119745 | 352 (209) | 0 | $-43066.83 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-25 04:26 | +5 | SOL | UP | 0.70 | open |  |
| 12-25 04:25 | +10 stop | DOGE | UP | 0.68 | 0.81 | 1.03 |
| 12-25 04:25 | +15 | DOGE | UP | 0.71 | open |  |
| 12-25 04:25 | +10 | DOGE | UP | 0.71 | 0.81 | 0.74 |
| 12-25 04:25 | +5 | DOGE | UP | 0.71 | 0.77 | 0.32 |
| 12-25 04:24 | +5 | SOL | UP | 0.49 | 0.59 | 0.65 |
| 12-25 04:24 | +10 stop | BNB | DOWN | 0.62 | 0.72 | 0.68 |
| 12-25 04:24 | +5 | BNB | DOWN | 0.60 | 0.72 | 0.88 |
| 12-25 04:24 | +10 stop | ETH | DOWN | 0.65 | 0.77 | 0.91 |
| 12-25 04:24 | +15 | ETH | DOWN | 0.65 | 0.84 | 1.64 |
| 12-25 04:24 | +10 | ETH | DOWN | 0.65 | 0.77 | 0.91 |
| 12-25 04:24 | +5 | ETH | DOWN | 0.65 | 0.70 | 0.19 |
| 12-25 04:23 | +10 stop | BTC | UP | 0.51 | 0.32 | -2.24 |
| 12-25 04:23 | +20 | BTC | UP | 0.51 | open |  |
| 12-25 04:23 | +15 | BTC | UP | 0.51 | open |  |
| 12-25 04:23 | +10 | BTC | UP | 0.51 | open |  |
| 12-25 04:23 | +5 | BTC | UP | 0.51 | open |  |
| 12-25 04:23 | +10 stop | SOL | UP | 0.57 | 0.70 | 0.97 |
| 12-25 04:23 | +15 | SOL | UP | 0.57 | open |  |
| 12-25 04:23 | +10 | SOL | UP | 0.57 | 0.70 | 0.97 |
| 12-25 04:23 | +5 | SOL | UP | 0.57 | 0.62 | 0.15 |
| 12-25 04:22 | +10 stop | BNB | UP | 0.59 | 0.39 | -2.34 |
| 12-25 04:22 | +10 | BNB | UP | 0.59 | open |  |
| 12-25 04:22 | +5 | BNB | UP | 0.59 | 0.68 | 0.57 |
| 12-25 04:21 | +10 stop | BNB | UP | 0.60 | 0.72 | 0.88 |
| 12-25 04:19 | +10 stop | BNB | DOWN | 0.63 | 0.44 | -2.25 |
| 12-25 04:19 | +10 stop | SOL | UP | 0.63 | 0.76 | 1.00 |
| 12-25 04:19 | +20 | SOL | UP | 0.63 | open |  |
| 12-25 04:19 | +15 | SOL | UP | 0.63 | 0.78 | 1.20 |
| 12-25 04:19 | +10 | SOL | UP | 0.63 | 0.76 | 1.00 |
| 12-25 04:19 | +5 | SOL | UP | 0.63 | 0.70 | 0.38 |
| 12-25 04:19 | +5 | HYPE | UP | 0.68 | 0.83 | 1.24 |
| 12-25 04:18 | +5 | DOGE | UP | 0.64 | 0.71 | 0.38 |
| 12-25 04:18 | +10 stop | NEAR | UP | 0.68 | 0.81 | 1.03 |
| 12-25 04:18 | +20 | NEAR | UP | 0.68 | 0.91 | 2.05 |
| 12-25 04:18 | +15 | NEAR | UP | 0.68 | 0.83 | 1.24 |
| 12-25 04:18 | +10 | NEAR | UP | 0.69 | 0.81 | 0.94 |
| 12-25 04:18 | +5 | NEAR | UP | 0.69 | 0.81 | 0.94 |
| 12-25 04:18 | +10 stop | BTC | UP | 0.59 | 0.73 | 1.09 |
| 12-25 04:18 | +10 | BTC | UP | 0.61 | 0.73 | 0.89 |

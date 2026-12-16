# Range-Scalp Bot

*Updated Wed Dec 16 23:29 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 87740 | 76504 | 11236 (224) | 3 | $-23804.03 | -4.3% |
| **+10¢** | 65125 | 51994 | 13131 (279) | 2 | $-22367.42 | -5.5% |
| **+15¢** | 54509 | 40374 | 14135 (353) | 2 | $-20185.06 | -5.9% |
| **+20¢** | 48515 | 33645 | 14870 (433) | 2 | $-18237.58 | -6.0% |
| **+10¢ (15¢ stop)** | 106259 | 105959 | 300 (182) | 0 | $-38796.57 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-16 23:28 | +5 | NEAR | DOWN | 0.63 | open |  |
| 12-16 23:27 | +10 stop | NEAR | DOWN | 0.51 | 0.62 | 0.75 |
| 12-16 23:27 | +15 | NEAR | DOWN | 0.51 | open |  |
| 12-16 23:27 | +10 | NEAR | DOWN | 0.52 | open |  |
| 12-16 23:27 | +5 | NEAR | DOWN | 0.52 | 0.57 | 0.14 |
| 12-16 23:27 | +10 stop | BNB | UP | 0.59 | 0.44 | -1.85 |
| 12-16 23:27 | +20 | BNB | UP | 0.59 | open |  |
| 12-16 23:27 | +15 | BNB | UP | 0.59 | open |  |
| 12-16 23:27 | +10 | BNB | UP | 0.59 | open |  |
| 12-16 23:27 | +5 | BNB | UP | 0.59 | open |  |
| 12-16 23:26 | +10 stop | SOL | UP | 0.67 | 0.26 | -4.40 |
| 12-16 23:26 | +5 | SOL | UP | 0.67 | open |  |
| 12-16 23:25 | +5 | NEAR | DOWN | 0.68 | 0.79 | 0.85 |
| 12-16 23:23 | +5 | SOL | UP | 0.68 | 0.73 | 0.20 |
| 12-16 23:23 | +10 stop | DOGE | UP | 0.68 | 0.78 | 0.71 |
| 12-16 23:23 | +10 stop | NEAR | DOWN | 0.63 | 0.79 | 1.31 |
| 12-16 23:22 | +10 stop | DOGE | UP | 0.60 | 0.45 | -1.85 |
| 12-16 23:22 | +10 | DOGE | UP | 0.60 | 0.75 | 1.19 |
| 12-16 23:22 | +10 stop | BNB | UP | 0.55 | 0.66 | 0.76 |
| 12-16 23:22 | +10 | BNB | UP | 0.55 | 0.66 | 0.76 |
| 12-16 23:21 | +10 stop | SOL | DOWN | 0.56 | 0.33 | -2.64 |
| 12-16 23:21 | +10 | SOL | DOWN | 0.56 | 0.73 | 1.38 |
| 12-16 23:21 | +5 | SOL | DOWN | 0.56 | 0.62 | 0.25 |
| 12-16 23:21 | +10 stop | DOGE | UP | 0.49 | 0.63 | 1.05 |
| 12-16 23:21 | +10 | DOGE | UP | 0.49 | 0.63 | 1.05 |
| 12-16 23:21 | +10 stop | BNB | UP | 0.51 | 0.69 | 1.47 |
| 12-16 23:21 | +10 | BNB | UP | 0.51 | 0.69 | 1.46 |
| 12-16 23:21 | +5 | DOGE | UP | 0.66 | 0.75 | 0.63 |
| 12-16 23:21 | +5 | BNB | UP | 0.70 | 0.83 | 1.05 |
| 12-16 23:20 | +10 stop | BNB | UP | 0.55 | 0.67 | 0.86 |
| 12-16 23:20 | +20 | BNB | UP | 0.55 | 0.83 | 2.52 |
| 12-16 23:20 | +15 | BNB | UP | 0.55 | 0.71 | 1.27 |
| 12-16 23:20 | +10 | BNB | UP | 0.55 | 0.67 | 0.86 |
| 12-16 23:20 | +5 | BNB | UP | 0.55 | 0.60 | 0.15 |
| 12-16 23:20 | +10 stop | DOGE | UP | 0.53 | 0.65 | 0.86 |
| 12-16 23:20 | +20 | DOGE | UP | 0.53 | 0.75 | 1.88 |
| 12-16 23:20 | +15 | DOGE | UP | 0.53 | 0.75 | 1.88 |
| 12-16 23:20 | +10 | DOGE | UP | 0.54 | 0.65 | 0.77 |
| 12-16 23:20 | +5 | DOGE | UP | 0.54 | 0.61 | 0.36 |
| 12-16 23:19 | +10 stop | NEAR | DOWN | 0.62 | 0.45 | -2.06 |

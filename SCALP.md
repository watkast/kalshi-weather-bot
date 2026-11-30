# Range-Scalp Bot

*Updated Mon Nov 30 13:45 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 76480 | 66689 | 9791 (172) | 2 | $-20860.43 | -4.3% |
| **+10¢** | 56951 | 45517 | 11434 (219) | 3 | $-19513.56 | -5.5% |
| **+15¢** | 47695 | 35389 | 12306 (279) | 3 | $-17499.22 | -5.8% |
| **+20¢** | 42441 | 29493 | 12948 (348) | 2 | $-15836.16 | -5.9% |
| **+10¢ (15¢ stop)** | 93150 | 92921 | 229 (138) | 0 | $-34561.69 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 11-30 13:41 | +15 | ZEC | DOWN | 0.51 | open |  |
| 11-30 13:40 | +10 stop | ZEC | DOWN | 0.61 | 0.46 | -1.85 |
| 11-30 13:40 | +10 | ZEC | DOWN | 0.60 | open |  |
| 11-30 13:40 | +10 stop | ZEC | DOWN | 0.51 | 0.63 | 0.85 |
| 11-30 13:40 | +15 | ZEC | DOWN | 0.51 | 0.68 | 1.36 |
| 11-30 13:40 | +10 | ZEC | DOWN | 0.51 | 0.63 | 0.85 |
| 11-30 13:37 | +10 stop | ZEC | DOWN | 0.36 | 0.65 | 2.57 |
| 11-30 13:36 | +5 | ZEC | DOWN | 0.70 | open |  |
| 11-30 13:36 | +10 stop | ZEC | UP | 0.49 | 0.31 | -2.13 |
| 11-30 13:36 | +5 | ZEC | UP | 0.49 | 0.58 | 0.54 |
| 11-30 13:33 | +5 | ZEC | UP | 0.51 | 0.61 | 0.65 |
| 11-30 13:33 | +10 stop | ZEC | UP | 0.60 | 0.42 | -2.15 |
| 11-30 13:33 | +20 | ZEC | UP | 0.60 | 0.80 | 1.71 |
| 11-30 13:33 | +15 | ZEC | UP | 0.60 | 0.76 | 1.30 |
| 11-30 13:33 | +10 | ZEC | UP | 0.60 | 0.73 | 0.99 |
| 11-30 13:33 | +5 | ZEC | UP | 0.60 | 0.66 | 0.27 |
| 11-30 13:32 | +10 stop | HYPE | DOWN | 0.67 | 0.84 | 1.44 |
| 11-30 13:32 | +10 stop | NEAR | DOWN | 0.62 | 0.72 | 0.68 |
| 11-30 13:32 | +5 | NEAR | DOWN | 0.64 | 0.72 | 0.48 |
| 11-30 13:32 | +10 stop | DOGE | DOWN | 0.71 | 0.81 | 0.74 |
| 11-30 13:32 | +20 | DOGE | DOWN | 0.71 | 0.91 | 1.81 |
| 11-30 13:32 | +15 | DOGE | DOWN | 0.71 | 0.87 | 1.37 |
| 11-30 13:32 | +10 | DOGE | DOWN | 0.71 | 0.81 | 0.74 |
| 11-30 13:32 | +5 | DOGE | DOWN | 0.71 | 0.81 | 0.74 |
| 11-30 13:32 | +10 stop | NEAR | UP | 0.50 | 0.34 | -1.94 |
| 11-30 13:32 | +20 | NEAR | UP | 0.50 | open |  |
| 11-30 13:32 | +15 | NEAR | UP | 0.50 | open |  |
| 11-30 13:32 | +10 | NEAR | UP | 0.50 | open |  |
| 11-30 13:32 | +5 | NEAR | UP | 0.50 | 0.56 | 0.24 |
| 11-30 13:31 | +10 stop | BNB | DOWN | 0.59 | 0.76 | 1.40 |
| 11-30 13:31 | +20 | BNB | DOWN | 0.60 | 0.82 | 1.92 |
| 11-30 13:31 | +15 | BNB | DOWN | 0.60 | 0.76 | 1.30 |
| 11-30 13:31 | +10 | BNB | DOWN | 0.60 | 0.76 | 1.30 |
| 11-30 13:31 | +5 | BNB | DOWN | 0.60 | 0.76 | 1.30 |
| 11-30 13:31 | +10 stop | SOL | DOWN | 0.55 | 0.74 | 1.58 |
| 11-30 13:31 | +20 | SOL | DOWN | 0.55 | 0.81 | 2.31 |
| 11-30 13:31 | +15 | SOL | DOWN | 0.55 | 0.74 | 1.58 |
| 11-30 13:31 | +10 | SOL | DOWN | 0.55 | 0.74 | 1.58 |
| 11-30 13:31 | +5 | SOL | DOWN | 0.55 | 0.62 | 0.35 |
| 11-30 13:31 | +10 stop | BTC | DOWN | 0.61 | 0.84 | 2.03 |

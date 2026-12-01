# Range-Scalp Bot

*Updated Tue Dec 01 06:59 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 77114 | 67244 | 9870 (172) | 4 | $-21045.16 | -4.3% |
| **+10¢** | 57396 | 45861 | 11535 (219) | 6 | $-19747.68 | -5.5% |
| **+15¢** | 48065 | 35645 | 12420 (279) | 6 | $-17787.60 | -5.9% |
| **+20¢** | 42766 | 29699 | 13067 (348) | 6 | $-16122.78 | -6.0% |
| **+10¢ (15¢ stop)** | 93916 | 93687 | 229 (138) | 0 | $-34911.13 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-01 06:55 | +10 stop | DOGE | UP | 0.66 | 0.81 | 1.23 |
| 12-01 06:55 | +5 | DOGE | UP | 0.69 | 0.81 | 0.97 |
| 12-01 06:54 | +10 stop | ZEC | UP | 0.64 | 0.84 | 1.73 |
| 12-01 06:54 | +5 | ZEC | UP | 0.64 | 0.84 | 1.73 |
| 12-01 06:52 | +10 stop | ZEC | UP | 0.47 | 0.58 | 0.74 |
| 12-01 06:52 | +5 | ZEC | UP | 0.48 | 0.58 | 0.64 |
| 12-01 06:52 | +10 stop | DOGE | UP | 0.57 | 0.72 | 1.17 |
| 12-01 06:52 | +5 | DOGE | UP | 0.57 | 0.65 | 0.46 |
| 12-01 06:48 | +5 | ZEC | UP | 0.57 | 0.66 | 0.56 |
| 12-01 06:48 | +10 stop | HYPE | UP | 0.61 | 0.80 | 1.61 |
| 12-01 06:48 | +5 | DOGE | UP | 0.59 | 0.65 | 0.27 |
| 12-01 06:47 | +10 stop | ZEC | DOWN | 0.52 | 0.33 | -2.24 |
| 12-01 06:47 | +20 | ZEC | DOWN | 0.52 | open |  |
| 12-01 06:47 | +15 | ZEC | DOWN | 0.52 | open |  |
| 12-01 06:47 | +10 | ZEC | DOWN | 0.52 | open |  |
| 12-01 06:47 | +5 | ZEC | DOWN | 0.52 | 0.59 | 0.35 |
| 12-01 06:47 | +10 | NEAR | UP | 0.61 | 0.83 | 1.93 |
| 12-01 06:47 | +10 stop | BNB | UP | 0.70 | 0.80 | 0.73 |
| 12-01 06:47 | +10 stop | NEAR | UP | 0.63 | 0.83 | 1.73 |
| 12-01 06:47 | +5 | NEAR | UP | 0.62 | 0.83 | 1.83 |
| 12-01 06:47 | +5 | HYPE | DOWN | 0.57 | open |  |
| 12-01 06:47 | +10 stop | HYPE | DOWN | 0.61 | 0.45 | -2.00 |
| 12-01 06:47 | +10 | HYPE | DOWN | 0.61 | open |  |
| 12-01 06:46 | +10 stop | NEAR | DOWN | 0.35 | 0.54 | 1.56 |
| 12-01 06:46 | +5 | HYPE | DOWN | 0.57 | 0.68 | 0.76 |
| 12-01 06:46 | +5 | NEAR | DOWN | 0.35 | 0.54 | 1.56 |
| 12-01 06:46 | +10 stop | ZEC | DOWN | 0.40 | 0.62 | 1.86 |
| 12-01 06:46 | +20 | ZEC | DOWN | 0.40 | 0.62 | 1.86 |
| 12-01 06:46 | +15 | ZEC | DOWN | 0.40 | 0.62 | 1.86 |
| 12-01 06:46 | +10 | ZEC | DOWN | 0.40 | 0.62 | 1.86 |
| 12-01 06:46 | +5 | ZEC | DOWN | 0.40 | 0.62 | 1.86 |
| 12-01 06:46 | +10 stop | DOGE | DOWN | 0.49 | 0.33 | -1.94 |
| 12-01 06:46 | +20 | DOGE | DOWN | 0.49 | open |  |
| 12-01 06:46 | +15 | DOGE | DOWN | 0.49 | open |  |
| 12-01 06:46 | +10 | DOGE | DOWN | 0.49 | open |  |
| 12-01 06:46 | +5 | DOGE | DOWN | 0.49 | 0.56 | 0.34 |
| 12-01 06:46 | +10 stop | SOL | DOWN | 0.47 | 0.32 | -1.84 |
| 12-01 06:46 | +20 | SOL | DOWN | 0.47 | open |  |
| 12-01 06:46 | +15 | SOL | DOWN | 0.50 | open |  |
| 12-01 06:46 | +10 | SOL | DOWN | 0.50 | open |  |

# Range-Scalp Bot

*Updated Tue Dec 29 14:02 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 105634 | 92157 | 13477 (279) | 1 | $-28359.73 | -4.3% |
| **+10¢** | 78081 | 62279 | 15802 (347) | 3 | $-27097.47 | -5.5% |
| **+15¢** | 65308 | 48326 | 16982 (434) | 3 | $-24262.60 | -5.9% |
| **+20¢** | 58131 | 40268 | 17863 (535) | 3 | $-21822.92 | -6.0% |
| **+10¢ (15¢ stop)** | 127114 | 126735 | 379 (227) | 3 | $-45008.57 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-29 14:02 | +10 stop | ZEC | DOWN | 0.69 | open |  |
| 12-29 14:02 | +20 | ZEC | DOWN | 0.69 | open |  |
| 12-29 14:02 | +15 | ZEC | DOWN | 0.69 | open |  |
| 12-29 14:02 | +10 | ZEC | DOWN | 0.69 | open |  |
| 12-29 14:02 | +5 | ZEC | DOWN | 0.69 | open |  |
| 12-29 14:02 | +10 stop | NEAR | DOWN | 0.56 | open |  |
| 12-29 14:02 | +20 | NEAR | DOWN | 0.56 | open |  |
| 12-29 14:02 | +15 | NEAR | DOWN | 0.56 | open |  |
| 12-29 14:02 | +10 | NEAR | DOWN | 0.56 | open |  |
| 12-29 14:02 | +5 | NEAR | DOWN | 0.56 | 0.61 | 0.15 |
| 12-29 14:01 | +10 stop | HYPE | DOWN | 0.70 | open |  |
| 12-29 14:01 | +20 | HYPE | DOWN | 0.70 | open |  |
| 12-29 14:01 | +15 | HYPE | DOWN | 0.70 | open |  |
| 12-29 14:01 | +10 | HYPE | DOWN | 0.70 | open |  |
| 12-29 14:01 | +5 | HYPE | DOWN | 0.70 | 0.77 | 0.43 |
| 12-29 13:52 | +10 stop | HYPE | UP | 0.64 | 0.87 | 2.06 |
| 12-29 13:52 | +20 | HYPE | UP | 0.63 | 0.87 | 2.15 |
| 12-29 13:52 | +5 | HYPE | UP | 0.63 | 0.87 | 2.15 |
| 12-29 13:51 | +10 stop | DOGE | UP | 0.63 | 0.74 | 0.79 |
| 12-29 13:51 | +20 | DOGE | UP | 0.63 | 0.85 | 1.94 |
| 12-29 13:51 | +15 | DOGE | UP | 0.63 | 0.79 | 1.31 |
| 12-29 13:51 | +10 | DOGE | UP | 0.63 | 0.74 | 0.79 |
| 12-29 13:51 | +5 | DOGE | UP | 0.63 | 0.74 | 0.79 |
| 12-29 13:50 | +15 | HYPE | UP | 0.70 | 0.87 | 1.48 |
| 12-29 13:50 | +10 stop | BNB | UP | 0.61 | 0.72 | 0.78 |
| 12-29 13:50 | +10 | BNB | UP | 0.61 | 0.72 | 0.78 |
| 12-29 13:50 | +5 | BNB | UP | 0.61 | 0.66 | 0.17 |
| 12-29 13:50 | +10 stop | HYPE | UP | 0.63 | 0.74 | 0.79 |
| 12-29 13:50 | +5 | SOL | UP | 0.58 | 0.70 | 0.87 |
| 12-29 13:50 | +5 | HYPE | UP | 0.63 | 0.68 | 0.17 |
| 12-29 13:49 | +5 | BNB | UP | 0.60 | 0.65 | 0.17 |
| 12-29 13:49 | +10 stop | ETH | UP | 0.61 | 0.81 | 1.72 |
| 12-29 13:49 | +5 | ETH | UP | 0.61 | 0.68 | 0.37 |
| 12-29 13:48 | +10 stop | BNB | UP | 0.51 | 0.65 | 1.06 |
| 12-29 13:48 | +20 | BNB | UP | 0.51 | 0.72 | 1.77 |
| 12-29 13:48 | +15 | BNB | UP | 0.52 | 0.67 | 1.16 |
| 12-29 13:48 | +10 | BNB | UP | 0.52 | 0.65 | 0.96 |
| 12-29 13:48 | +5 | BNB | UP | 0.52 | 0.57 | 0.14 |
| 12-29 13:48 | +10 stop | HYPE | DOWN | 0.58 | 0.38 | -2.33 |
| 12-29 13:48 | +10 | HYPE | DOWN | 0.56 | yes | -5.78 |

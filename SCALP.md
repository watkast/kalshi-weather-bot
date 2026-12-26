# Range-Scalp Bot

*Updated Sat Dec 26 21:10 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 102053 | 89061 | 12992 (268) | 2 | $-27177.84 | -4.2% |
| **+10¢** | 75461 | 60238 | 15223 (327) | 2 | $-25883.61 | -5.5% |
| **+15¢** | 63122 | 46767 | 16355 (410) | 2 | $-23108.45 | -5.8% |
| **+20¢** | 56156 | 38939 | 17217 (509) | 2 | $-20813.76 | -5.9% |
| **+10¢ (15¢ stop)** | 122842 | 122476 | 366 (219) | 1 | $-43735.09 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-26 21:10 | +10 stop | NEAR | DOWN | 0.52 | open |  |
| 12-26 21:09 | +10 stop | HYPE | UP | 0.63 | 0.47 | -1.95 |
| 12-26 21:09 | +15 | HYPE | UP | 0.64 | open |  |
| 12-26 21:09 | +10 | HYPE | UP | 0.64 | open |  |
| 12-26 21:09 | +5 | HYPE | UP | 0.63 | open |  |
| 12-26 21:07 | +10 stop | NEAR | UP | 0.68 | 0.50 | -2.14 |
| 12-26 21:07 | +5 | DOGE | DOWN | 0.64 | 0.77 | 1.00 |
| 12-26 21:05 | +10 stop | NEAR | DOWN | 0.62 | 0.47 | -1.85 |
| 12-26 21:05 | +20 | NEAR | DOWN | 0.62 | open |  |
| 12-26 21:05 | +15 | NEAR | DOWN | 0.62 | open |  |
| 12-26 21:05 | +10 | NEAR | DOWN | 0.62 | open |  |
| 12-26 21:05 | +5 | NEAR | DOWN | 0.62 | open |  |
| 12-26 21:05 | +10 stop | DOGE | DOWN | 0.64 | 0.77 | 1.00 |
| 12-26 21:04 | +10 stop | BTC | DOWN | 0.64 | 0.75 | 0.79 |
| 12-26 21:04 | +10 | BTC | DOWN | 0.65 | 0.75 | 0.70 |
| 12-26 21:04 | +5 | BTC | DOWN | 0.65 | 0.75 | 0.70 |
| 12-26 21:04 | +5 | HYPE | DOWN | 0.65 | 0.73 | 0.50 |
| 12-26 21:02 | +5 | BNB | DOWN | 0.70 | 0.77 | 0.42 |
| 12-26 21:02 | +10 stop | DOGE | DOWN | 0.68 | 0.50 | -2.14 |
| 12-26 21:02 | +10 | DOGE | DOWN | 0.68 | 0.82 | 1.13 |
| 12-26 21:02 | +5 | DOGE | DOWN | 0.68 | 0.73 | 0.20 |
| 12-26 21:02 | +5 | BTC | DOWN | 0.60 | 0.67 | 0.37 |
| 12-26 21:01 | +10 stop | HYPE | DOWN | 0.68 | 0.81 | 1.03 |
| 12-26 21:01 | +20 | HYPE | DOWN | 0.68 | open |  |
| 12-26 21:01 | +15 | HYPE | DOWN | 0.68 | 0.83 | 1.24 |
| 12-26 21:01 | +10 | HYPE | DOWN | 0.68 | 0.81 | 1.03 |
| 12-26 21:01 | +5 | HYPE | DOWN | 0.68 | 0.74 | 0.30 |
| 12-26 21:01 | +10 stop | DOGE | DOWN | 0.61 | 0.71 | 0.68 |
| 12-26 21:01 | +20 | DOGE | DOWN | 0.61 | 0.82 | 1.82 |
| 12-26 21:01 | +15 | DOGE | DOWN | 0.61 | 0.77 | 1.30 |
| 12-26 21:01 | +10 | DOGE | DOWN | 0.61 | 0.71 | 0.68 |
| 12-26 21:01 | +5 | DOGE | DOWN | 0.61 | 0.71 | 0.68 |
| 12-26 21:01 | +10 stop | ETH | DOWN | 0.67 | 0.80 | 1.02 |
| 12-26 21:01 | +20 | ETH | DOWN | 0.67 | 0.87 | 1.76 |
| 12-26 21:01 | +15 | ETH | DOWN | 0.67 | 0.82 | 1.23 |
| 12-26 21:01 | +10 | ETH | DOWN | 0.67 | 0.80 | 1.02 |
| 12-26 21:01 | +5 | ETH | DOWN | 0.67 | 0.80 | 1.02 |
| 12-26 21:01 | +10 stop | SOL | DOWN | 0.68 | 0.84 | 1.34 |
| 12-26 21:01 | +20 | SOL | DOWN | 0.68 | 0.90 | 2.01 |
| 12-26 21:01 | +15 | SOL | DOWN | 0.68 | 0.84 | 1.34 |

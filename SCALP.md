# Range-Scalp Bot

*Updated Sat Dec 26 20:09 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 101998 | 89012 | 12986 (268) | 1 | $-27173.70 | -4.2% |
| **+10¢** | 75421 | 60203 | 15218 (327) | 1 | $-25894.46 | -5.5% |
| **+15¢** | 63090 | 46741 | 16349 (410) | 1 | $-23115.26 | -5.8% |
| **+20¢** | 56128 | 38917 | 17211 (509) | 1 | $-20827.19 | -5.9% |
| **+10¢ (15¢ stop)** | 122773 | 122407 | 366 (219) | 0 | $-43703.45 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-26 20:07 | +10 stop | SOL | DOWN | 0.69 | 0.79 | 0.73 |
| 12-26 20:07 | +20 | SOL | DOWN | 0.69 | 0.92 | 2.13 |
| 12-26 20:07 | +15 | SOL | DOWN | 0.69 | 0.87 | 1.57 |
| 12-26 20:07 | +10 | SOL | DOWN | 0.69 | 0.79 | 0.73 |
| 12-26 20:07 | +5 | SOL | DOWN | 0.69 | 0.74 | 0.21 |
| 12-26 20:07 | +10 stop | NEAR | DOWN | 0.68 | 0.80 | 0.92 |
| 12-26 20:07 | +20 | NEAR | DOWN | 0.68 | 0.93 | 2.24 |
| 12-26 20:07 | +15 | NEAR | DOWN | 0.69 | 0.93 | 2.15 |
| 12-26 20:07 | +10 | NEAR | DOWN | 0.69 | 0.80 | 0.83 |
| 12-26 20:07 | +5 | NEAR | DOWN | 0.69 | 0.80 | 0.83 |
| 12-26 20:06 | +10 stop | XRP | DOWN | 0.68 | 0.79 | 0.82 |
| 12-26 20:06 | +5 | DOGE | DOWN | 0.65 | 0.82 | 1.43 |
| 12-26 20:06 | +10 | XRP | DOWN | 0.69 | 0.79 | 0.73 |
| 12-26 20:06 | +5 | XRP | DOWN | 0.69 | 0.74 | 0.21 |
| 12-26 20:05 | +15 | DOGE | DOWN | 0.64 | 0.82 | 1.52 |
| 12-26 20:05 | +5 | DOGE | DOWN | 0.60 | 0.65 | 0.17 |
| 12-26 20:05 | +10 stop | DOGE | DOWN | 0.64 | 0.47 | -2.05 |
| 12-26 20:05 | +10 | DOGE | DOWN | 0.65 | 0.82 | 1.44 |
| 12-26 20:04 | +10 stop | HYPE | DOWN | 0.69 | 0.79 | 0.73 |
| 12-26 20:03 | +10 stop | ETH | DOWN | 0.71 | 0.82 | 0.84 |
| 12-26 20:03 | +10 | ETH | DOWN | 0.71 | 0.82 | 0.84 |
| 12-26 20:03 | +5 | ETH | DOWN | 0.71 | 0.80 | 0.63 |
| 12-26 20:03 | +5 | SOL | DOWN | 0.60 | 0.68 | 0.47 |
| 12-26 20:02 | +5 | DOGE | DOWN | 0.59 | 0.64 | 0.17 |
| 12-26 20:02 | +10 stop | XRP | DOWN | 0.57 | 0.67 | 0.66 |
| 12-26 20:02 | +20 | XRP | DOWN | 0.58 | 0.79 | 1.80 |
| 12-26 20:02 | +15 | XRP | DOWN | 0.58 | 0.74 | 1.28 |
| 12-26 20:02 | +10 | XRP | DOWN | 0.56 | 0.66 | 0.66 |
| 12-26 20:02 | +5 | XRP | DOWN | 0.57 | 0.66 | 0.56 |
| 12-26 20:02 | +10 stop | HYPE | UP | 0.47 | 0.30 | -2.03 |
| 12-26 20:02 | +20 | HYPE | UP | 0.47 | open |  |
| 12-26 20:02 | +15 | HYPE | UP | 0.47 | open |  |
| 12-26 20:02 | +10 | HYPE | UP | 0.47 | open |  |
| 12-26 20:02 | +5 | HYPE | UP | 0.47 | open |  |
| 12-26 20:01 | +10 stop | BTC | DOWN | 0.71 | 0.83 | 0.95 |
| 12-26 20:01 | +20 | BTC | DOWN | 0.71 | 0.93 | 2.02 |
| 12-26 20:01 | +15 | BTC | DOWN | 0.71 | 0.87 | 1.37 |
| 12-26 20:01 | +10 | BTC | DOWN | 0.71 | 0.83 | 0.95 |
| 12-26 20:01 | +5 | BTC | DOWN | 0.71 | 0.77 | 0.32 |
| 12-26 20:01 | +10 stop | NEAR | DOWN | 0.58 | 0.72 | 1.07 |

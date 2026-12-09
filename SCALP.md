# Range-Scalp Bot

*Updated Wed Dec 09 00:40 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 82926 | 72316 | 10610 (197) | 4 | $-22571.80 | -4.3% |
| **+10¢** | 61605 | 49180 | 12425 (245) | 6 | $-21435.61 | -5.5% |
| **+15¢** | 51588 | 38217 | 13371 (310) | 7 | $-19352.41 | -6.0% |
| **+20¢** | 45926 | 31861 | 14065 (385) | 7 | $-17509.86 | -6.1% |
| **+10¢ (15¢ stop)** | 100713 | 100450 | 263 (157) | 4 | $-37310.69 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-09 00:40 | +10 stop | DOGE | UP | 0.71 | open |  |
| 12-09 00:39 | +10 stop | BTC | UP | 0.68 | open |  |
| 12-09 00:39 | +5 | BTC | UP | 0.68 | 0.77 | 0.61 |
| 12-09 00:39 | +10 stop | DOGE | UP | 0.50 | 0.63 | 0.95 |
| 12-09 00:39 | +10 stop | BNB | UP | 0.67 | 0.78 | 0.81 |
| 12-09 00:39 | +10 stop | ZEC | DOWN | 0.63 | open |  |
| 12-09 00:37 | +10 stop | DOGE | DOWN | 0.66 | 0.39 | -3.03 |
| 12-09 00:36 | +10 stop | NEAR | UP | 0.66 | 0.51 | -1.84 |
| 12-09 00:36 | +20 | NEAR | UP | 0.66 | open |  |
| 12-09 00:36 | +15 | NEAR | UP | 0.66 | open |  |
| 12-09 00:36 | +10 | NEAR | UP | 0.66 | 0.76 | 0.71 |
| 12-09 00:36 | +5 | NEAR | UP | 0.66 | 0.73 | 0.40 |
| 12-09 00:36 | +10 stop | DOGE | UP | 0.58 | 0.42 | -1.96 |
| 12-09 00:35 | +5 | BTC | DOWN | 0.58 | 0.64 | 0.25 |
| 12-09 00:35 | +5 | BTC | DOWN | 0.54 | 0.60 | 0.25 |
| 12-09 00:35 | +5 | BNB | DOWN | 0.63 | open |  |
| 12-09 00:35 | +10 stop | BNB | DOWN | 0.64 | 0.41 | -2.64 |
| 12-09 00:35 | +10 | BNB | DOWN | 0.64 | open |  |
| 12-09 00:34 | +10 stop | ETH | DOWN | 0.59 | 0.29 | -3.31 |
| 12-09 00:34 | +5 | BNB | DOWN | 0.62 | 0.68 | 0.27 |
| 12-09 00:34 | +10 stop | ZEC | DOWN | 0.56 | 0.69 | 0.97 |
| 12-09 00:34 | +10 stop | HYPE | UP | 0.65 | 0.78 | 1.01 |
| 12-09 00:34 | +20 | HYPE | UP | 0.65 | 0.91 | 2.34 |
| 12-09 00:34 | +15 | HYPE | UP | 0.65 | 0.82 | 1.43 |
| 12-09 00:34 | +10 | HYPE | UP | 0.65 | 0.78 | 1.01 |
| 12-09 00:34 | +5 | HYPE | UP | 0.65 | 0.70 | 0.19 |
| 12-09 00:34 | +10 stop | BTC | DOWN | 0.67 | 0.49 | -2.14 |
| 12-09 00:34 | +20 | BTC | DOWN | 0.67 | open |  |
| 12-09 00:34 | +15 | BTC | DOWN | 0.67 | open |  |
| 12-09 00:34 | +10 | BTC | DOWN | 0.67 | open |  |
| 12-09 00:34 | +5 | BTC | DOWN | 0.67 | 0.74 | 0.40 |
| 12-09 00:33 | +10 stop | SOL | UP | 0.69 | 0.82 | 1.04 |
| 12-09 00:33 | +10 stop | NEAR | UP | 0.61 | 0.74 | 0.99 |
| 12-09 00:33 | +20 | NEAR | UP | 0.62 | 0.82 | 1.72 |
| 12-09 00:33 | +15 | NEAR | UP | 0.62 | 0.79 | 1.41 |
| 12-09 00:33 | +10 | NEAR | UP | 0.62 | 0.74 | 0.89 |
| 12-09 00:33 | +5 | NEAR | UP | 0.62 | 0.74 | 0.89 |
| 12-09 00:33 | +5 | BNB | DOWN | 0.58 | 0.64 | 0.25 |
| 12-09 00:33 | +5 | ETH | UP | 0.56 | 0.70 | 1.07 |
| 12-09 00:33 | +15 | ETH | UP | 0.56 | 0.71 | 1.17 |

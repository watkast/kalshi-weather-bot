# Range-Scalp Bot

*Updated Mon Dec 28 10:14 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 104620 | 91305 | 13315 (271) | 2 | $-27894.46 | -4.2% |
| **+10¢** | 77338 | 61729 | 15609 (331) | 2 | $-26638.84 | -5.5% |
| **+15¢** | 64681 | 47907 | 16774 (415) | 2 | $-23805.91 | -5.9% |
| **+20¢** | 57568 | 39919 | 17649 (515) | 2 | $-21397.80 | -5.9% |
| **+10¢ (15¢ stop)** | 125878 | 125511 | 367 (219) | 0 | $-44553.05 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-28 10:10 | +10 stop | SOL | DOWN | 0.56 | 0.68 | 0.86 |
| 12-28 10:10 | +5 | SOL | DOWN | 0.56 | 0.68 | 0.86 |
| 12-28 10:10 | +10 stop | DOGE | DOWN | 0.61 | 0.75 | 1.09 |
| 12-28 10:10 | +10 | DOGE | DOWN | 0.61 | 0.75 | 1.09 |
| 12-28 10:10 | +10 stop | HYPE | DOWN | 0.51 | 0.61 | 0.65 |
| 12-28 10:08 | +5 | BTC | DOWN | 0.68 | 0.73 | 0.20 |
| 12-28 10:07 | +10 stop | DOGE | DOWN | 0.62 | 0.73 | 0.79 |
| 12-28 10:07 | +10 | DOGE | DOWN | 0.62 | 0.73 | 0.79 |
| 12-28 10:07 | +10 stop | BTC | DOWN | 0.64 | 0.82 | 1.52 |
| 12-28 10:07 | +20 | BTC | DOWN | 0.64 | 0.84 | 1.73 |
| 12-28 10:07 | +15 | BTC | DOWN | 0.64 | 0.82 | 1.52 |
| 12-28 10:07 | +10 | BTC | DOWN | 0.63 | 0.73 | 0.69 |
| 12-28 10:07 | +5 | BTC | DOWN | 0.63 | 0.69 | 0.28 |
| 12-28 10:07 | +10 stop | ETH | DOWN | 0.67 | 0.77 | 0.71 |
| 12-28 10:07 | +20 | ETH | DOWN | 0.67 | 0.88 | 1.86 |
| 12-28 10:07 | +15 | ETH | DOWN | 0.67 | 0.88 | 1.86 |
| 12-28 10:07 | +10 | ETH | DOWN | 0.67 | 0.77 | 0.71 |
| 12-28 10:07 | +5 | ETH | DOWN | 0.67 | 0.76 | 0.61 |
| 12-28 10:07 | +10 stop | HYPE | UP | 0.63 | 0.38 | -2.84 |
| 12-28 10:07 | +10 | HYPE | UP | 0.63 | open |  |
| 12-28 10:07 | +5 | HYPE | UP | 0.63 | open |  |
| 12-28 10:07 | +10 stop | SOL | UP | 0.57 | 0.35 | -2.54 |
| 12-28 10:07 | +10 stop | BNB | DOWN | 0.69 | 0.79 | 0.73 |
| 12-28 10:07 | +10 stop | ZEC | DOWN | 0.67 | 0.83 | 1.34 |
| 12-28 10:06 | +10 stop | DOGE | DOWN | 0.47 | 0.65 | 1.46 |
| 12-28 10:06 | +10 | DOGE | DOWN | 0.47 | 0.65 | 1.46 |
| 12-28 10:05 | +5 | HYPE | UP | 0.65 | 0.73 | 0.50 |
| 12-28 10:04 | +5 | DOGE | DOWN | 0.69 | 0.75 | 0.31 |
| 12-28 10:04 | +10 stop | NEAR | DOWN | 0.67 | 0.49 | -2.14 |
| 12-28 10:04 | +20 | NEAR | DOWN | 0.67 | 0.87 | 1.76 |
| 12-28 10:04 | +15 | NEAR | DOWN | 0.67 | 0.84 | 1.44 |
| 12-28 10:04 | +10 | NEAR | DOWN | 0.67 | 0.78 | 0.81 |
| 12-28 10:04 | +5 | NEAR | DOWN | 0.67 | 0.78 | 0.81 |
| 12-28 10:04 | +10 stop | ZEC | DOWN | 0.66 | 0.49 | -2.04 |
| 12-28 10:04 | +20 | ZEC | DOWN | 0.66 | 0.90 | 2.18 |
| 12-28 10:04 | +15 | ZEC | DOWN | 0.66 | 0.83 | 1.44 |
| 12-28 10:04 | +10 | ZEC | DOWN | 0.66 | 0.83 | 1.44 |
| 12-28 10:04 | +5 | ZEC | DOWN | 0.66 | 0.73 | 0.40 |
| 12-28 10:04 | +10 stop | BNB | UP | 0.58 | 0.37 | -2.45 |
| 12-28 10:02 | +10 stop | HYPE | UP | 0.63 | 0.73 | 0.69 |

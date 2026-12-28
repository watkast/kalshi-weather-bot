# Range-Scalp Bot

*Updated Mon Dec 28 11:56 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 104748 | 91415 | 13333 (271) | 4 | $-27947.82 | -4.2% |
| **+10¢** | 77425 | 61797 | 15628 (331) | 4 | $-26681.75 | -5.5% |
| **+15¢** | 64755 | 47960 | 16795 (415) | 4 | $-23855.75 | -5.9% |
| **+20¢** | 57633 | 39961 | 17672 (515) | 4 | $-21460.25 | -5.9% |
| **+10¢ (15¢ stop)** | 126018 | 125651 | 367 (219) | 0 | $-44555.55 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-28 11:53 | +10 stop | ZEC | UP | 0.19 | 0.55 | 3.31 |
| 12-28 11:52 | +10 stop | NEAR | DOWN | 0.71 | 0.82 | 0.84 |
| 12-28 11:52 | +20 | NEAR | DOWN | 0.71 | 0.92 | 1.87 |
| 12-28 11:52 | +15 | NEAR | DOWN | 0.71 | 0.89 | 1.58 |
| 12-28 11:52 | +10 | NEAR | DOWN | 0.71 | 0.82 | 0.84 |
| 12-28 11:52 | +5 | NEAR | DOWN | 0.71 | 0.82 | 0.84 |
| 12-28 11:51 | +10 stop | ZEC | DOWN | 0.60 | 0.41 | -2.24 |
| 12-28 11:50 | +5 | NEAR | DOWN | 0.50 | 0.55 | 0.14 |
| 12-28 11:50 | +10 stop | BTC | DOWN | 0.71 | 0.86 | 1.26 |
| 12-28 11:50 | +15 | BTC | DOWN | 0.71 | 0.86 | 1.26 |
| 12-28 11:50 | +10 | BTC | DOWN | 0.71 | 0.86 | 1.26 |
| 12-28 11:50 | +5 | BTC | DOWN | 0.71 | 0.79 | 0.53 |
| 12-28 11:48 | +10 stop | NEAR | DOWN | 0.57 | 0.77 | 1.69 |
| 12-28 11:48 | +20 | NEAR | DOWN | 0.57 | 0.77 | 1.69 |
| 12-28 11:48 | +15 | NEAR | DOWN | 0.57 | 0.77 | 1.69 |
| 12-28 11:48 | +10 | NEAR | DOWN | 0.57 | 0.77 | 1.69 |
| 12-28 11:48 | +5 | NEAR | DOWN | 0.57 | 0.62 | 0.15 |
| 12-28 11:48 | +10 stop | DOGE | DOWN | 0.70 | 0.80 | 0.73 |
| 12-28 11:48 | +10 stop | SOL | DOWN | 0.64 | 0.78 | 1.10 |
| 12-28 11:48 | +10 stop | ZEC | UP | 0.52 | 0.63 | 0.75 |
| 12-28 11:47 | +10 stop | HYPE | DOWN | 0.68 | 0.78 | 0.75 |
| 12-28 11:47 | +10 | HYPE | DOWN | 0.68 | 0.78 | 0.71 |
| 12-28 11:47 | +5 | HYPE | DOWN | 0.68 | 0.76 | 0.51 |
| 12-28 11:46 | +5 | SOL | UP | 0.59 | open |  |
| 12-28 11:46 | +10 stop | BNB | DOWN | 0.69 | 0.81 | 0.94 |
| 12-28 11:46 | +20 | BNB | DOWN | 0.69 | 0.90 | 1.91 |
| 12-28 11:46 | +15 | BNB | DOWN | 0.69 | 0.88 | 1.67 |
| 12-28 11:46 | +10 | BNB | DOWN | 0.68 | 0.81 | 1.03 |
| 12-28 11:46 | +5 | BNB | DOWN | 0.68 | 0.81 | 1.03 |
| 12-28 11:46 | +10 stop | HYPE | DOWN | 0.56 | 0.66 | 0.66 |
| 12-28 11:46 | +20 | HYPE | DOWN | 0.56 | 0.76 | 1.69 |
| 12-28 11:46 | +15 | HYPE | DOWN | 0.56 | 0.76 | 1.69 |
| 12-28 11:46 | +10 | HYPE | DOWN | 0.56 | 0.66 | 0.66 |
| 12-28 11:46 | +5 | HYPE | DOWN | 0.57 | 0.66 | 0.56 |
| 12-28 11:46 | +10 stop | SOL | UP | 0.66 | 0.42 | -2.74 |
| 12-28 11:46 | +20 | SOL | UP | 0.66 | open |  |
| 12-28 11:46 | +15 | SOL | UP | 0.66 | open |  |
| 12-28 11:46 | +10 | SOL | UP | 0.66 | open |  |
| 12-28 11:46 | +5 | SOL | UP | 0.66 | 0.71 | 0.19 |
| 12-28 11:45 | +10 stop | BTC | DOWN | 0.68 | 0.78 | 0.71 |

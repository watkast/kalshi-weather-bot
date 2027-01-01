# Range-Scalp Bot

*Updated Fri Jan 01 20:15 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 109821 | 95816 | 14005 (291) | 3 | $-29445.36 | -4.3% |
| **+10¢** | 81197 | 64782 | 16415 (362) | 3 | $-28017.98 | -5.5% |
| **+15¢** | 67885 | 50235 | 17650 (457) | 4 | $-25161.24 | -5.9% |
| **+20¢** | 60405 | 41855 | 18550 (560) | 5 | $-22495.09 | -5.9% |
| **+10¢ (15¢ stop)** | 131973 | 131577 | 396 (239) | 1 | $-46387.40 | -5.6% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 01-01 20:15 | +10 stop | HYPE | DOWN | 0.71 | open |  |
| 01-01 20:15 | +20 | HYPE | DOWN | 0.71 | open |  |
| 01-01 20:15 | +15 | HYPE | DOWN | 0.71 | open |  |
| 01-01 20:15 | +10 | HYPE | DOWN | 0.71 | open |  |
| 01-01 20:15 | +5 | HYPE | DOWN | 0.71 | open |  |
| 01-01 20:11 | +10 stop | SOL | DOWN | 0.67 | 0.89 | 1.97 |
| 01-01 20:10 | +10 stop | SOL | UP | 0.59 | 0.44 | -1.85 |
| 01-01 20:10 | +20 | SOL | UP | 0.59 | open |  |
| 01-01 20:10 | +15 | SOL | UP | 0.59 | open |  |
| 01-01 20:10 | +10 | SOL | UP | 0.59 | open |  |
| 01-01 20:10 | +5 | SOL | UP | 0.59 | open |  |
| 01-01 20:10 | +15 | ZEC | UP | 0.71 | open |  |
| 01-01 20:10 | +10 | ZEC | UP | 0.69 | 0.80 | 0.83 |
| 01-01 20:10 | +5 | ZEC | UP | 0.69 | 0.74 | 0.21 |
| 01-01 20:10 | +10 stop | BTC | UP | 0.63 | 0.73 | 0.69 |
| 01-01 20:10 | +20 | BTC | UP | 0.63 | open |  |
| 01-01 20:10 | +15 | BTC | UP | 0.63 | 0.79 | 1.31 |
| 01-01 20:10 | +10 | BTC | UP | 0.63 | 0.73 | 0.69 |
| 01-01 20:10 | +5 | BTC | UP | 0.63 | 0.69 | 0.28 |
| 01-01 20:10 | +10 stop | ZEC | UP | 0.69 | 0.80 | 0.84 |
| 01-01 20:10 | +20 | ZEC | UP | 0.67 | open |  |
| 01-01 20:08 | +10 stop | XRP | UP | 0.61 | 0.44 | -2.05 |
| 01-01 20:07 | +10 stop | HYPE | DOWN | 0.67 | 0.79 | 0.92 |
| 01-01 20:07 | +10 stop | XRP | UP | 0.65 | 0.48 | -2.04 |
| 01-01 20:06 | +10 stop | HYPE | DOWN | 0.66 | 0.47 | -2.24 |
| 01-01 20:06 | +15 | HYPE | DOWN | 0.66 | 0.81 | 1.23 |
| 01-01 20:06 | +10 | HYPE | DOWN | 0.66 | 0.79 | 1.02 |
| 01-01 20:06 | +5 | HYPE | DOWN | 0.66 | 0.73 | 0.40 |
| 01-01 20:06 | +10 stop | XRP | DOWN | 0.62 | 0.46 | -1.95 |
| 01-01 20:05 | +10 stop | SOL | UP | 0.57 | 0.71 | 1.07 |
| 01-01 20:05 | +20 | SOL | UP | 0.57 | 0.77 | 1.69 |
| 01-01 20:05 | +15 | SOL | UP | 0.57 | 0.77 | 1.69 |
| 01-01 20:05 | +10 | SOL | UP | 0.57 | 0.71 | 1.07 |
| 01-01 20:05 | +5 | SOL | UP | 0.57 | 0.65 | 0.46 |
| 01-01 20:05 | +5 | ZEC | UP | 0.62 | 0.70 | 0.48 |
| 01-01 20:05 | +10 stop | ZEC | UP | 0.52 | 0.62 | 0.65 |
| 01-01 20:05 | +20 | ZEC | UP | 0.52 | 0.73 | 1.78 |
| 01-01 20:05 | +15 | ZEC | UP | 0.53 | 0.70 | 1.37 |
| 01-01 20:05 | +10 | ZEC | UP | 0.53 | 0.70 | 1.37 |
| 01-01 20:05 | +5 | ZEC | UP | 0.56 | 0.61 | 0.15 |

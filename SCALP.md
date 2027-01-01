# Range-Scalp Bot

*Updated Fri Jan 01 10:08 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 109419 | 95447 | 13972 (291) | 3 | $-29437.75 | -4.3% |
| **+10¢** | 80886 | 64510 | 16376 (362) | 3 | $-28068.05 | -5.5% |
| **+15¢** | 67615 | 50007 | 17608 (457) | 3 | $-25257.00 | -6.0% |
| **+20¢** | 60163 | 41656 | 18507 (560) | 4 | $-22642.10 | -6.0% |
| **+10¢ (15¢ stop)** | 131544 | 131148 | 396 (239) | 2 | $-46455.67 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 01-01 10:07 | +10 stop | ZEC | UP | 0.66 | open |  |
| 01-01 10:07 | +10 | ZEC | UP | 0.66 | open |  |
| 01-01 10:07 | +10 stop | HYPE | UP | 0.64 | open |  |
| 01-01 10:05 | +10 stop | ZEC | UP | 0.53 | 0.69 | 1.27 |
| 01-01 10:05 | +10 | ZEC | UP | 0.53 | 0.69 | 1.27 |
| 01-01 10:04 | +10 stop | ZEC | UP | 0.56 | 0.66 | 0.68 |
| 01-01 10:04 | +10 | ZEC | UP | 0.56 | 0.66 | 0.68 |
| 01-01 10:04 | +10 stop | NEAR | DOWN | 0.56 | 0.67 | 0.76 |
| 01-01 10:04 | +10 stop | HYPE | UP | 0.68 | 0.52 | -1.94 |
| 01-01 10:04 | +10 | HYPE | UP | 0.68 | open |  |
| 01-01 10:03 | +10 stop | XRP | UP | 0.70 | 0.83 | 1.05 |
| 01-01 10:03 | +15 | XRP | UP | 0.70 | 0.86 | 1.36 |
| 01-01 10:03 | +10 | XRP | UP | 0.70 | 0.83 | 1.05 |
| 01-01 10:03 | +5 | XRP | UP | 0.70 | 0.76 | 0.32 |
| 01-01 10:03 | +5 | HYPE | UP | 0.70 | open |  |
| 01-01 10:03 | +5 | ZEC | UP | 0.69 | open |  |
| 01-01 10:03 | +5 | NEAR | UP | 0.58 | open |  |
| 01-01 10:02 | +5 | BTC | UP | 0.70 | 0.79 | 0.63 |
| 01-01 10:02 | +10 stop | HYPE | UP | 0.57 | 0.68 | 0.76 |
| 01-01 10:02 | +20 | HYPE | UP | 0.57 | open |  |
| 01-01 10:02 | +15 | HYPE | UP | 0.57 | open |  |
| 01-01 10:02 | +10 | HYPE | UP | 0.57 | 0.68 | 0.76 |
| 01-01 10:02 | +5 | HYPE | UP | 0.57 | 0.63 | 0.25 |
| 01-01 10:02 | +10 stop | ZEC | UP | 0.61 | 0.71 | 0.68 |
| 01-01 10:02 | +20 | ZEC | UP | 0.61 | open |  |
| 01-01 10:02 | +15 | ZEC | UP | 0.61 | open |  |
| 01-01 10:02 | +10 | ZEC | UP | 0.61 | 0.71 | 0.68 |
| 01-01 10:02 | +5 | ZEC | UP | 0.61 | 0.67 | 0.27 |
| 01-01 10:02 | +5 | XRP | UP | 0.69 | 0.76 | 0.42 |
| 01-01 10:01 | +10 stop | BNB | UP | 0.71 | 0.86 | 1.26 |
| 01-01 10:01 | +20 | BNB | UP | 0.71 | open |  |
| 01-01 10:01 | +15 | BNB | UP | 0.71 | 0.86 | 1.26 |
| 01-01 10:01 | +10 | BNB | UP | 0.71 | 0.86 | 1.26 |
| 01-01 10:01 | +5 | BNB | UP | 0.71 | 0.77 | 0.32 |
| 01-01 10:01 | +10 stop | DOGE | UP | 0.64 | 0.74 | 0.69 |
| 01-01 10:01 | +20 | DOGE | UP | 0.65 | 0.86 | 1.86 |
| 01-01 10:01 | +15 | DOGE | UP | 0.65 | 0.83 | 1.55 |
| 01-01 10:01 | +10 | DOGE | UP | 0.65 | 0.76 | 0.82 |
| 01-01 10:01 | +5 | DOGE | UP | 0.65 | 0.74 | 0.61 |
| 01-01 10:01 | +10 stop | ETH | UP | 0.62 | 0.76 | 1.10 |

# Range-Scalp Bot

*Updated Fri Dec 04 16:06 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 78827 | 68763 | 10064 (177) | 7 | $-21351.86 | -4.3% |
| **+10¢** | 58626 | 46850 | 11776 (223) | 7 | $-20139.68 | -5.5% |
| **+15¢** | 49107 | 36429 | 12678 (284) | 8 | $-18105.66 | -5.9% |
| **+20¢** | 43698 | 30356 | 13342 (355) | 8 | $-16421.88 | -6.0% |
| **+10¢ (15¢ stop)** | 95878 | 95642 | 236 (139) | 3 | $-35638.98 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-04 16:06 | +5 | XRP | UP | 0.59 | open |  |
| 12-04 16:05 | +10 stop | SOL | UP | 0.55 | 0.66 | 0.76 |
| 12-04 16:05 | +10 stop | XRP | UP | 0.57 | open |  |
| 12-04 16:05 | +10 | XRP | UP | 0.57 | open |  |
| 12-04 16:05 | +5 | XRP | UP | 0.57 | 0.64 | 0.32 |
| 12-04 16:05 | +10 stop | DOGE | UP | 0.63 | open |  |
| 12-04 16:05 | +10 stop | NEAR | UP | 0.64 | open |  |
| 12-04 16:05 | +10 stop | NEAR | DOWN | 0.42 | 0.62 | 1.65 |
| 12-04 16:05 | +10 stop | BNB | DOWN | 0.45 | 0.61 | 1.25 |
| 12-04 16:04 | +10 stop | ZEC | UP | 0.67 | 0.82 | 1.23 |
| 12-04 16:04 | +10 | ZEC | UP | 0.68 | 0.82 | 1.13 |
| 12-04 16:04 | +5 | ZEC | UP | 0.69 | 0.82 | 1.04 |
| 12-04 16:04 | +10 stop | DOGE | UP | 0.49 | 0.67 | 1.46 |
| 12-04 16:03 | +10 stop | XRP | UP | 0.51 | 0.64 | 0.95 |
| 12-04 16:03 | +20 | XRP | UP | 0.51 | open |  |
| 12-04 16:03 | +15 | XRP | UP | 0.51 | open |  |
| 12-04 16:03 | +10 | XRP | UP | 0.52 | 0.64 | 0.85 |
| 12-04 16:03 | +5 | XRP | UP | 0.52 | 0.64 | 0.85 |
| 12-04 16:02 | +10 stop | HYPE | UP | 0.67 | 0.77 | 0.71 |
| 12-04 16:02 | +20 | HYPE | UP | 0.68 | open |  |
| 12-04 16:02 | +15 | HYPE | UP | 0.68 | open |  |
| 12-04 16:02 | +10 | HYPE | UP | 0.69 | 0.82 | 1.04 |
| 12-04 16:02 | +5 | HYPE | UP | 0.69 | 0.77 | 0.52 |
| 12-04 16:02 | +10 stop | NEAR | UP | 0.64 | 0.46 | -2.15 |
| 12-04 16:02 | +20 | NEAR | UP | 0.64 | open |  |
| 12-04 16:02 | +15 | NEAR | UP | 0.64 | open |  |
| 12-04 16:02 | +10 | NEAR | UP | 0.64 | open |  |
| 12-04 16:02 | +5 | NEAR | UP | 0.64 | open |  |
| 12-04 16:01 | +10 stop | BTC | DOWN | 0.54 | 0.38 | -1.95 |
| 12-04 16:01 | +20 | BTC | DOWN | 0.54 | open |  |
| 12-04 16:01 | +15 | BTC | DOWN | 0.55 | open |  |
| 12-04 16:01 | +10 | BTC | DOWN | 0.55 | open |  |
| 12-04 16:01 | +5 | BTC | DOWN | 0.55 | open |  |
| 12-04 16:01 | +10 stop | ETH | DOWN | 0.57 | 0.38 | -2.25 |
| 12-04 16:01 | +20 | ETH | DOWN | 0.58 | open |  |
| 12-04 16:01 | +15 | ETH | DOWN | 0.57 | open |  |
| 12-04 16:01 | +10 | ETH | DOWN | 0.58 | open |  |
| 12-04 16:01 | +5 | ETH | DOWN | 0.59 | open |  |
| 12-04 16:01 | +10 stop | DOGE | DOWN | 0.63 | 0.46 | -2.05 |
| 12-04 16:01 | +20 | DOGE | DOWN | 0.64 | open |  |

# Range-Scalp Bot

*Updated Fri Jan 01 20:05 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 109813 | 95808 | 14005 (291) | 4 | $-29448.34 | -4.3% |
| **+10¢** | 81189 | 64774 | 16415 (362) | 5 | $-28025.75 | -5.5% |
| **+15¢** | 67878 | 50228 | 17650 (457) | 5 | $-25170.98 | -5.9% |
| **+20¢** | 60399 | 41849 | 18550 (560) | 6 | $-22506.22 | -5.9% |
| **+10¢ (15¢ stop)** | 131959 | 131563 | 396 (239) | 4 | $-46385.97 | -5.6% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 01-01 20:05 | +10 stop | ZEC | UP | 0.52 | open |  |
| 01-01 20:05 | +20 | ZEC | UP | 0.52 | open |  |
| 01-01 20:05 | +15 | ZEC | UP | 0.53 | open |  |
| 01-01 20:05 | +10 | ZEC | UP | 0.53 | open |  |
| 01-01 20:05 | +5 | ZEC | UP | 0.56 | 0.61 | 0.15 |
| 01-01 20:05 | +10 stop | BNB | UP | 0.71 | open |  |
| 01-01 20:05 | +20 | BNB | UP | 0.70 | open |  |
| 01-01 20:05 | +15 | BNB | UP | 0.70 | open |  |
| 01-01 20:05 | +10 | BNB | UP | 0.70 | open |  |
| 01-01 20:05 | +5 | BNB | UP | 0.70 | open |  |
| 01-01 20:05 | +10 stop | NEAR | UP | 0.66 | open |  |
| 01-01 20:04 | +10 stop | BTC | UP | 0.63 | open |  |
| 01-01 20:04 | +20 | BTC | UP | 0.63 | open |  |
| 01-01 20:04 | +15 | BTC | UP | 0.63 | open |  |
| 01-01 20:04 | +10 | BTC | UP | 0.63 | open |  |
| 01-01 20:04 | +5 | BTC | UP | 0.68 | open |  |
| 01-01 20:03 | +10 stop | NEAR | UP | 0.71 | 0.55 | -1.93 |
| 01-01 20:03 | +20 | NEAR | UP | 0.71 | open |  |
| 01-01 20:03 | +15 | NEAR | UP | 0.71 | open |  |
| 01-01 20:03 | +10 | NEAR | UP | 0.71 | open |  |
| 01-01 20:03 | +5 | NEAR | UP | 0.71 | open |  |
| 01-01 20:03 | +10 stop | HYPE | DOWN | 0.59 | 0.72 | 0.98 |
| 01-01 20:03 | +20 | HYPE | DOWN | 0.59 | open |  |
| 01-01 20:03 | +15 | HYPE | DOWN | 0.60 | 0.78 | 1.50 |
| 01-01 20:03 | +10 | HYPE | DOWN | 0.60 | 0.72 | 0.88 |
| 01-01 20:03 | +5 | HYPE | DOWN | 0.60 | 0.72 | 0.88 |
| 01-01 20:01 | +10 stop | XRP | UP | 0.69 | 0.54 | -1.83 |
| 01-01 20:01 | +20 | XRP | UP | 0.69 | open |  |
| 01-01 20:01 | +15 | XRP | UP | 0.69 | open |  |
| 01-01 20:01 | +10 | XRP | UP | 0.69 | open |  |
| 01-01 20:01 | +5 | XRP | UP | 0.67 | open |  |
| 01-01 19:57 | +10 stop | HYPE | DOWN | 0.71 | 0.49 | -2.53 |
| 01-01 19:57 | +20 | HYPE | DOWN | 0.70 | yes | -7.15 |
| 01-01 19:57 | +15 | HYPE | DOWN | 0.70 | yes | -7.15 |
| 01-01 19:57 | +10 | HYPE | DOWN | 0.70 | 0.82 | 0.94 |
| 01-01 19:57 | +5 | HYPE | DOWN | 0.70 | 0.82 | 0.94 |
| 01-01 19:53 | +10 stop | HYPE | UP | 0.58 | 0.17 | -4.35 |
| 01-01 19:52 | +5 | ZEC | DOWN | 0.56 | 0.61 | 0.15 |
| 01-01 19:51 | +10 stop | ZEC | DOWN | 0.59 | 0.82 | 2.02 |
| 01-01 19:51 | +10 | ZEC | DOWN | 0.59 | 0.82 | 2.02 |

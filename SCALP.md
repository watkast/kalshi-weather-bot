# Range-Scalp Bot

*Updated Wed Dec 23 16:13 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 97547 | 85098 | 12449 (251) | 1 | $-26239.38 | -4.3% |
| **+10¢** | 72207 | 57634 | 14573 (307) | 2 | $-24907.52 | -5.5% |
| **+15¢** | 60453 | 44781 | 15672 (391) | 2 | $-22282.27 | -5.9% |
| **+20¢** | 53754 | 37271 | 16483 (483) | 2 | $-20073.70 | -6.0% |
| **+10¢ (15¢ stop)** | 117672 | 117330 | 342 (203) | 2 | $-42358.81 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-23 16:12 | +5 | ETH | DOWN | 0.57 | open |  |
| 12-23 16:12 | +10 stop | DOGE | UP | 0.69 | open |  |
| 12-23 16:12 | +20 | DOGE | UP | 0.69 | open |  |
| 12-23 16:12 | +15 | DOGE | UP | 0.69 | open |  |
| 12-23 16:12 | +10 | DOGE | UP | 0.69 | open |  |
| 12-23 16:12 | +5 | DOGE | UP | 0.69 | 0.77 | 0.52 |
| 12-23 16:11 | +10 stop | BTC | UP | 0.71 | 0.83 | 0.95 |
| 12-23 16:11 | +10 | BTC | UP | 0.70 | 0.83 | 1.05 |
| 12-23 16:11 | +5 | BTC | UP | 0.70 | 0.83 | 1.05 |
| 12-23 16:09 | +10 stop | ETH | DOWN | 0.60 | open |  |
| 12-23 16:09 | +20 | ETH | DOWN | 0.60 | open |  |
| 12-23 16:09 | +15 | ETH | DOWN | 0.60 | open |  |
| 12-23 16:09 | +10 | ETH | DOWN | 0.60 | open |  |
| 12-23 16:09 | +5 | ETH | DOWN | 0.60 | 0.66 | 0.27 |
| 12-23 16:09 | +10 stop | XRP | UP | 0.69 | 0.84 | 1.25 |
| 12-23 16:09 | +10 | XRP | UP | 0.69 | 0.84 | 1.25 |
| 12-23 16:09 | +5 | XRP | UP | 0.69 | 0.77 | 0.52 |
| 12-23 16:09 | +10 stop | SOL | UP | 0.69 | 0.79 | 0.73 |
| 12-23 16:09 | +20 | SOL | UP | 0.69 | 0.90 | 1.90 |
| 12-23 16:09 | +15 | SOL | UP | 0.69 | 0.85 | 1.36 |
| 12-23 16:09 | +10 | SOL | UP | 0.70 | 0.85 | 1.28 |
| 12-23 16:09 | +5 | SOL | UP | 0.70 | 0.79 | 0.65 |
| 12-23 16:09 | +10 stop | DOGE | DOWN | 0.50 | 0.65 | 1.16 |
| 12-23 16:09 | +10 stop | BNB | UP | 0.62 | 0.79 | 1.37 |
| 12-23 16:09 | +10 | BNB | UP | 0.61 | 0.79 | 1.47 |
| 12-23 16:09 | +5 | BNB | UP | 0.61 | 0.70 | 0.54 |
| 12-23 16:08 | +10 stop | DOGE | UP | 0.37 | 0.59 | 1.86 |
| 12-23 16:08 | +10 stop | DOGE | DOWN | 0.41 | 0.58 | 1.35 |
| 12-23 16:07 | +10 stop | BTC | UP | 0.69 | 0.81 | 0.94 |
| 12-23 16:07 | +10 | BTC | UP | 0.68 | 0.81 | 1.03 |
| 12-23 16:07 | +5 | BTC | UP | 0.69 | 0.81 | 0.94 |
| 12-23 16:04 | +10 stop | ZEC | UP | 0.69 | 0.83 | 1.15 |
| 12-23 16:04 | +15 | ZEC | UP | 0.69 | 0.84 | 1.25 |
| 12-23 16:04 | +10 | ZEC | UP | 0.69 | 0.83 | 1.15 |
| 12-23 16:04 | +5 | ZEC | UP | 0.69 | 0.78 | 0.62 |
| 12-23 16:04 | +5 | DOGE | UP | 0.61 | 0.72 | 0.78 |
| 12-23 16:04 | +5 | XRP | UP | 0.70 | 0.77 | 0.42 |
| 12-23 16:04 | +10 stop | BNB | UP | 0.70 | 0.80 | 0.73 |
| 12-23 16:04 | +20 | BNB | UP | 0.70 | 0.91 | 1.90 |
| 12-23 16:04 | +15 | BNB | UP | 0.70 | 0.88 | 1.57 |

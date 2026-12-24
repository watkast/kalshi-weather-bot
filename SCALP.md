# Range-Scalp Bot

*Updated Thu Dec 24 00:11 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 97996 | 85490 | 12506 (251) | 3 | $-26372.66 | -4.3% |
| **+10¢** | 72533 | 57896 | 14637 (307) | 3 | $-25014.76 | -5.5% |
| **+15¢** | 60720 | 44978 | 15742 (391) | 5 | $-22395.82 | -5.9% |
| **+20¢** | 53997 | 37440 | 16557 (483) | 5 | $-20177.35 | -6.0% |
| **+10¢ (15¢ stop)** | 118194 | 117852 | 342 (203) | 1 | $-42506.22 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-24 00:10 | +10 stop | BNB | DOWN | 0.71 | open |  |
| 12-24 00:10 | +5 | BNB | DOWN | 0.71 | open |  |
| 12-24 00:10 | +5 | BNB | UP | 0.53 | 0.58 | 0.14 |
| 12-24 00:09 | +10 stop | BNB | UP | 0.60 | 0.39 | -2.44 |
| 12-24 00:09 | +20 | BNB | UP | 0.60 | open |  |
| 12-24 00:09 | +15 | BNB | UP | 0.61 | open |  |
| 12-24 00:09 | +10 | BNB | UP | 0.61 | open |  |
| 12-24 00:09 | +5 | BNB | UP | 0.61 | 0.66 | 0.17 |
| 12-24 00:09 | +10 stop | DOGE | UP | 0.44 | 0.58 | 1.04 |
| 12-24 00:09 | +20 | DOGE | UP | 0.44 | open |  |
| 12-24 00:09 | +15 | DOGE | UP | 0.44 | open |  |
| 12-24 00:09 | +10 | DOGE | UP | 0.44 | 0.58 | 1.04 |
| 12-24 00:09 | +5 | DOGE | UP | 0.44 | 0.58 | 1.04 |
| 12-24 00:09 | +10 stop | SOL | DOWN | 0.60 | 0.78 | 1.50 |
| 12-24 00:08 | +10 stop | BTC | UP | 0.48 | 0.60 | 0.85 |
| 12-24 00:08 | +15 | BTC | UP | 0.47 | open |  |
| 12-24 00:08 | +10 | BTC | UP | 0.47 | 0.60 | 0.95 |
| 12-24 00:08 | +5 | BTC | UP | 0.47 | 0.60 | 0.95 |
| 12-24 00:07 | +10 stop | SOL | UP | 0.66 | 0.43 | -2.64 |
| 12-24 00:07 | +10 stop | HYPE | DOWN | 0.67 | 0.79 | 0.92 |
| 12-24 00:07 | +20 | HYPE | DOWN | 0.67 | 0.87 | 1.76 |
| 12-24 00:07 | +15 | HYPE | DOWN | 0.67 | 0.86 | 1.65 |
| 12-24 00:07 | +10 | HYPE | DOWN | 0.67 | 0.79 | 0.92 |
| 12-24 00:07 | +5 | HYPE | DOWN | 0.67 | 0.74 | 0.40 |
| 12-24 00:04 | +10 stop | SOL | UP | 0.56 | 0.67 | 0.76 |
| 12-24 00:04 | +5 | HYPE | DOWN | 0.65 | 0.72 | 0.40 |
| 12-24 00:03 | +5 | XRP | UP | 0.71 | 0.78 | 0.42 |
| 12-24 00:03 | +10 stop | BTC | UP | 0.65 | 0.77 | 0.91 |
| 12-24 00:03 | +20 | BTC | UP | 0.65 | open |  |
| 12-24 00:03 | +15 | BTC | UP | 0.62 | 0.77 | 1.20 |
| 12-24 00:03 | +10 | BTC | UP | 0.62 | 0.77 | 1.20 |
| 12-24 00:03 | +5 | BTC | UP | 0.62 | 0.68 | 0.27 |
| 12-24 00:02 | +10 stop | HYPE | DOWN | 0.57 | 0.72 | 1.17 |
| 12-24 00:02 | +20 | HYPE | DOWN | 0.57 | 0.78 | 1.79 |
| 12-24 00:02 | +15 | HYPE | DOWN | 0.57 | 0.72 | 1.17 |
| 12-24 00:02 | +10 | HYPE | DOWN | 0.57 | 0.72 | 1.17 |
| 12-24 00:02 | +5 | HYPE | DOWN | 0.57 | 0.65 | 0.46 |
| 12-24 00:02 | +10 stop | ZEC | DOWN | 0.63 | 0.74 | 0.79 |
| 12-24 00:02 | +20 | ZEC | DOWN | 0.63 | 0.84 | 1.83 |
| 12-24 00:02 | +15 | ZEC | DOWN | 0.63 | 0.78 | 1.20 |

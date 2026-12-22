# Range-Scalp Bot

*Updated Tue Dec 22 21:12 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 96439 | 84123 | 12316 (251) | 4 | $-25939.81 | -4.3% |
| **+10¢** | 71397 | 56985 | 14412 (307) | 6 | $-24597.73 | -5.5% |
| **+15¢** | 59758 | 44252 | 15506 (391) | 7 | $-22099.77 | -5.9% |
| **+20¢** | 53123 | 36812 | 16311 (481) | 7 | $-20004.25 | -6.0% |
| **+10¢ (15¢ stop)** | 116411 | 116069 | 342 (203) | 0 | $-42053.67 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-22 21:06 | +10 stop | ZEC | UP | 0.70 | 0.89 | 1.68 |
| 12-22 21:05 | +10 stop | BNB | UP | 0.65 | 0.77 | 0.91 |
| 12-22 21:04 | +10 stop | NEAR | DOWN | 0.60 | 0.34 | -2.93 |
| 12-22 21:04 | +5 | ETH | UP | 0.67 | 0.88 | 1.86 |
| 12-22 21:04 | +10 stop | ETH | UP | 0.68 | 0.88 | 1.76 |
| 12-22 21:04 | +10 stop | XRP | UP | 0.66 | 0.81 | 1.23 |
| 12-22 21:04 | +10 stop | BTC | UP | 0.54 | 0.75 | 1.78 |
| 12-22 21:04 | +10 | BTC | UP | 0.52 | 0.75 | 1.98 |
| 12-22 21:04 | +5 | BTC | UP | 0.52 | 0.60 | 0.45 |
| 12-22 21:04 | +5 | ETH | UP | 0.51 | 0.67 | 1.26 |
| 12-22 21:03 | +10 stop | SOL | DOWN | 0.65 | 0.31 | -3.71 |
| 12-22 21:03 | +15 | SOL | DOWN | 0.65 | open |  |
| 12-22 21:03 | +10 | SOL | DOWN | 0.65 | open |  |
| 12-22 21:03 | +5 | SOL | DOWN | 0.65 | open |  |
| 12-22 21:03 | +5 | DOGE | UP | 0.58 | 0.65 | 0.36 |
| 12-22 21:03 | +10 stop | NEAR | UP | 0.61 | 0.30 | -3.42 |
| 12-22 21:03 | +10 | NEAR | UP | 0.61 | 0.72 | 0.78 |
| 12-22 21:03 | +10 stop | BNB | DOWN | 0.57 | 0.33 | -2.74 |
| 12-22 21:03 | +10 | BNB | DOWN | 0.57 | open |  |
| 12-22 21:02 | +10 stop | ZEC | DOWN | 0.62 | 0.40 | -2.54 |
| 12-22 21:02 | +20 | ZEC | DOWN | 0.62 | open |  |
| 12-22 21:02 | +15 | ZEC | DOWN | 0.62 | open |  |
| 12-22 21:02 | +10 | ZEC | DOWN | 0.61 | open |  |
| 12-22 21:02 | +5 | ZEC | DOWN | 0.61 | open |  |
| 12-22 21:02 | +10 stop | XRP | DOWN | 0.64 | 0.45 | -2.25 |
| 12-22 21:02 | +10 | XRP | DOWN | 0.64 | open |  |
| 12-22 21:02 | +5 | NEAR | UP | 0.63 | 0.72 | 0.58 |
| 12-22 21:02 | +10 stop | HYPE | UP | 0.67 | 0.78 | 0.81 |
| 12-22 21:02 | +10 | HYPE | UP | 0.67 | 0.78 | 0.81 |
| 12-22 21:02 | +5 | HYPE | UP | 0.67 | 0.75 | 0.50 |
| 12-22 21:02 | +5 | XRP | DOWN | 0.70 | open |  |
| 12-22 21:02 | +10 stop | NEAR | UP | 0.56 | 0.67 | 0.76 |
| 12-22 21:02 | +20 | NEAR | UP | 0.56 | 0.78 | 1.89 |
| 12-22 21:02 | +15 | NEAR | UP | 0.56 | 0.72 | 1.27 |
| 12-22 21:02 | +10 | NEAR | UP | 0.56 | 0.67 | 0.76 |
| 12-22 21:02 | +5 | NEAR | UP | 0.58 | 0.63 | 0.15 |
| 12-22 21:01 | +5 | BTC | DOWN | 0.68 | 0.73 | 0.20 |
| 12-22 21:01 | +10 stop | HYPE | UP | 0.55 | 0.66 | 0.76 |
| 12-22 21:01 | +20 | HYPE | UP | 0.56 | 0.78 | 1.89 |
| 12-22 21:01 | +15 | HYPE | UP | 0.56 | 0.75 | 1.58 |

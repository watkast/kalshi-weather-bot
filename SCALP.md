# Range-Scalp Bot

*Updated Sat Dec 12 20:37 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 85412 | 74488 | 10924 (213) | 8 | $-23150.85 | -4.3% |
| **+10¢** | 63422 | 50640 | 12782 (266) | 8 | $-21854.11 | -5.5% |
| **+15¢** | 53077 | 39318 | 13759 (332) | 8 | $-19776.36 | -5.9% |
| **+20¢** | 47227 | 32754 | 14473 (408) | 9 | $-17913.76 | -6.0% |
| **+10¢ (15¢ stop)** | 103581 | 103298 | 283 (172) | 7 | $-38069.50 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-12 20:36 | +15 | BNB | DOWN | 0.68 | open |  |
| 12-12 20:36 | +10 stop | ETH | DOWN | 0.70 | open |  |
| 12-12 20:36 | +10 | ETH | DOWN | 0.70 | open |  |
| 12-12 20:36 | +5 | ETH | DOWN | 0.70 | open |  |
| 12-12 20:36 | +10 stop | XRP | DOWN | 0.58 | open |  |
| 12-12 20:36 | +10 stop | BNB | DOWN | 0.65 | open |  |
| 12-12 20:36 | +10 | BNB | DOWN | 0.65 | open |  |
| 12-12 20:36 | +5 | BNB | DOWN | 0.65 | open |  |
| 12-12 20:36 | +10 stop | SOL | UP | 0.56 | open |  |
| 12-12 20:36 | +10 | SOL | UP | 0.56 | open |  |
| 12-12 20:36 | +10 stop | DOGE | DOWN | 0.65 | open |  |
| 12-12 20:36 | +10 stop | ZEC | UP | 0.55 | open |  |
| 12-12 20:36 | +10 | ZEC | UP | 0.57 | open |  |
| 12-12 20:36 | +10 stop | NEAR | UP | 0.46 | 0.57 | 0.76 |
| 12-12 20:36 | +10 stop | DOGE | UP | 0.42 | 0.56 | 1.05 |
| 12-12 20:35 | +5 | ZEC | UP | 0.67 | open |  |
| 12-12 20:35 | +5 | BTC | DOWN | 0.65 | 0.70 | 0.19 |
| 12-12 20:35 | +5 | ETH | DOWN | 0.60 | 0.69 | 0.58 |
| 12-12 20:35 | +10 stop | BNB | DOWN | 0.50 | 0.64 | 1.05 |
| 12-12 20:35 | +20 | BNB | DOWN | 0.50 | open |  |
| 12-12 20:35 | +15 | BNB | DOWN | 0.50 | 0.67 | 1.36 |
| 12-12 20:35 | +10 | BNB | DOWN | 0.50 | 0.64 | 1.05 |
| 12-12 20:35 | +5 | BNB | DOWN | 0.50 | 0.64 | 1.05 |
| 12-12 20:35 | +10 stop | NEAR | DOWN | 0.59 | 0.44 | -1.85 |
| 12-12 20:34 | +10 stop | BTC | DOWN | 0.61 | 0.71 | 0.68 |
| 12-12 20:34 | +20 | BTC | DOWN | 0.61 | open |  |
| 12-12 20:34 | +15 | BTC | DOWN | 0.61 | open |  |
| 12-12 20:34 | +10 | BTC | DOWN | 0.62 | 0.72 | 0.68 |
| 12-12 20:34 | +5 | BTC | DOWN | 0.62 | 0.67 | 0.17 |
| 12-12 20:34 | +10 stop | ZEC | UP | 0.52 | 0.64 | 0.85 |
| 12-12 20:34 | +15 | ZEC | UP | 0.52 | open |  |
| 12-12 20:34 | +10 | ZEC | UP | 0.52 | 0.64 | 0.85 |
| 12-12 20:34 | +5 | ZEC | UP | 0.52 | 0.61 | 0.55 |
| 12-12 20:33 | +10 stop | NEAR | UP | 0.61 | 0.38 | -2.64 |
| 12-12 20:33 | +5 | SOL | UP | 0.69 | open |  |
| 12-12 20:32 | +10 stop | DOGE | UP | 0.66 | 0.51 | -1.84 |
| 12-12 20:32 | +10 stop | XRP | UP | 0.61 | 0.37 | -2.74 |
| 12-12 20:32 | +10 stop | SOL | UP | 0.60 | 0.70 | 0.68 |
| 12-12 20:32 | +20 | SOL | UP | 0.60 | open |  |
| 12-12 20:32 | +15 | SOL | UP | 0.60 | open |  |

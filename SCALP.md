# Range-Scalp Bot

*Updated Sat Dec 12 17:02 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 85131 | 74250 | 10881 (213) | 5 | $-23023.84 | -4.3% |
| **+10¢** | 63218 | 50482 | 12736 (266) | 6 | $-21743.88 | -5.5% |
| **+15¢** | 52912 | 39200 | 13712 (332) | 6 | $-19675.91 | -5.9% |
| **+20¢** | 47085 | 32666 | 14419 (408) | 6 | $-17764.50 | -6.0% |
| **+10¢ (15¢ stop)** | 103228 | 102945 | 283 (172) | 6 | $-37860.01 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-12 17:02 | +10 stop | BTC | UP | 0.63 | open |  |
| 12-12 17:02 | +20 | BTC | UP | 0.63 | open |  |
| 12-12 17:02 | +15 | BTC | UP | 0.63 | open |  |
| 12-12 17:02 | +10 | BTC | UP | 0.63 | open |  |
| 12-12 17:02 | +5 | BTC | UP | 0.63 | open |  |
| 12-12 17:02 | +5 | SOL | UP | 0.60 | open |  |
| 12-12 17:01 | +10 stop | SOL | DOWN | 0.46 | open |  |
| 12-12 17:01 | +20 | SOL | DOWN | 0.46 | open |  |
| 12-12 17:01 | +15 | SOL | DOWN | 0.46 | open |  |
| 12-12 17:01 | +10 | SOL | DOWN | 0.46 | open |  |
| 12-12 17:01 | +5 | SOL | DOWN | 0.46 | 0.55 | 0.54 |
| 12-12 17:01 | +10 stop | ETH | UP | 0.62 | open |  |
| 12-12 17:01 | +20 | ETH | UP | 0.62 | open |  |
| 12-12 17:01 | +15 | ETH | UP | 0.61 | open |  |
| 12-12 17:01 | +10 | ETH | UP | 0.61 | open |  |
| 12-12 17:01 | +5 | ETH | UP | 0.61 | 0.66 | 0.17 |
| 12-12 17:01 | +10 stop | DOGE | DOWN | 0.59 | open |  |
| 12-12 17:01 | +20 | DOGE | DOWN | 0.59 | open |  |
| 12-12 17:01 | +15 | DOGE | DOWN | 0.59 | open |  |
| 12-12 17:01 | +10 | DOGE | DOWN | 0.59 | open |  |
| 12-12 17:01 | +5 | DOGE | DOWN | 0.59 | open |  |
| 12-12 17:01 | +10 stop | XRP | DOWN | 0.59 | open |  |
| 12-12 17:01 | +20 | XRP | DOWN | 0.59 | open |  |
| 12-12 17:01 | +15 | XRP | DOWN | 0.59 | open |  |
| 12-12 17:01 | +10 | XRP | DOWN | 0.59 | open |  |
| 12-12 17:01 | +5 | XRP | DOWN | 0.59 | open |  |
| 12-12 17:00 | +10 stop | ZEC | DOWN | 0.57 | open |  |
| 12-12 17:00 | +20 | ZEC | DOWN | 0.57 | open |  |
| 12-12 17:00 | +15 | ZEC | DOWN | 0.57 | open |  |
| 12-12 17:00 | +10 | ZEC | DOWN | 0.58 | open |  |
| 12-12 17:00 | +5 | ZEC | DOWN | 0.58 | open |  |
| 12-12 16:58 | +10 stop | ZEC | UP | 0.38 | 0.59 | 1.74 |
| 12-12 16:58 | +20 | ZEC | UP | 0.39 | 0.59 | 1.66 |
| 12-12 16:58 | +15 | ZEC | UP | 0.39 | 0.59 | 1.66 |
| 12-12 16:58 | +10 | ZEC | UP | 0.41 | 0.59 | 1.46 |
| 12-12 16:58 | +5 | ZEC | UP | 0.41 | 0.59 | 1.46 |
| 12-12 16:58 | +10 stop | DOGE | UP | 0.53 | 0.27 | -2.92 |
| 12-12 16:58 | +20 | DOGE | UP | 0.53 | no | -5.48 |
| 12-12 16:58 | +10 | DOGE | UP | 0.55 | no | -5.68 |
| 12-12 16:57 | +10 stop | XRP | DOWN | 0.63 | 0.87 | 2.15 |

# Range-Scalp Bot

*Updated Sat Dec 12 17:23 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 85156 | 74272 | 10884 (213) | 5 | $-23030.60 | -4.3% |
| **+10¢** | 63239 | 50501 | 12738 (266) | 5 | $-21738.09 | -5.5% |
| **+15¢** | 52926 | 39212 | 13714 (332) | 7 | $-19670.52 | -5.9% |
| **+20¢** | 47096 | 32675 | 14421 (408) | 8 | $-17758.35 | -6.0% |
| **+10¢ (15¢ stop)** | 103261 | 102978 | 283 (172) | 3 | $-37870.60 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-12 17:22 | +10 stop | ZEC | DOWN | 0.60 | open |  |
| 12-12 17:21 | +10 | BNB | UP | 0.60 | 0.77 | 1.40 |
| 12-12 17:21 | +5 | BNB | UP | 0.60 | 0.77 | 1.40 |
| 12-12 17:21 | +10 stop | BTC | UP | 0.70 | 0.81 | 0.84 |
| 12-12 17:21 | +15 | BTC | UP | 0.70 | open |  |
| 12-12 17:21 | +10 | BTC | UP | 0.70 | 0.81 | 0.84 |
| 12-12 17:21 | +5 | BTC | UP | 0.70 | 0.81 | 0.84 |
| 12-12 17:21 | +10 | XRP | DOWN | 0.68 | open |  |
| 12-12 17:21 | +5 | XRP | DOWN | 0.68 | open |  |
| 12-12 17:20 | +10 stop | NEAR | DOWN | 0.61 | 0.74 | 0.99 |
| 12-12 17:19 | +10 stop | DOGE | DOWN | 0.59 | 0.41 | -2.14 |
| 12-12 17:19 | +10 stop | XRP | DOWN | 0.67 | open |  |
| 12-12 17:19 | +10 stop | HYPE | DOWN | 0.69 | 0.79 | 0.73 |
| 12-12 17:19 | +20 | HYPE | DOWN | 0.69 | open |  |
| 12-12 17:19 | +15 | HYPE | DOWN | 0.69 | open |  |
| 12-12 17:19 | +10 | HYPE | DOWN | 0.69 | 0.79 | 0.73 |
| 12-12 17:19 | +5 | HYPE | DOWN | 0.69 | 0.76 | 0.42 |
| 12-12 17:19 | +10 stop | NEAR | UP | 0.60 | 0.42 | -2.15 |
| 12-12 17:19 | +10 | NEAR | UP | 0.60 | open |  |
| 12-12 17:19 | +5 | NEAR | UP | 0.60 | open |  |
| 12-12 17:19 | +5 | BNB | UP | 0.68 | 0.73 | 0.20 |
| 12-12 17:18 | +5 | XRP | DOWN | 0.64 | 0.69 | 0.18 |
| 12-12 17:18 | +10 stop | BNB | UP | 0.67 | 0.77 | 0.71 |
| 12-12 17:18 | +10 stop | ZEC | DOWN | 0.61 | 0.71 | 0.68 |
| 12-12 17:17 | +10 stop | SOL | DOWN | 0.53 | open |  |
| 12-12 17:17 | +10 stop | XRP | DOWN | 0.57 | 0.67 | 0.66 |
| 12-12 17:17 | +20 | XRP | DOWN | 0.58 | open |  |
| 12-12 17:17 | +15 | XRP | DOWN | 0.58 | open |  |
| 12-12 17:17 | +10 | XRP | DOWN | 0.58 | 0.69 | 0.77 |
| 12-12 17:17 | +5 | XRP | DOWN | 0.58 | 0.63 | 0.15 |
| 12-12 17:17 | +5 | ETH | UP | 0.66 | 0.72 | 0.29 |
| 12-12 17:16 | +10 stop | BTC | UP | 0.63 | 0.78 | 1.20 |
| 12-12 17:16 | +20 | BTC | UP | 0.63 | open |  |
| 12-12 17:16 | +15 | BTC | UP | 0.63 | 0.78 | 1.20 |
| 12-12 17:16 | +10 | BTC | UP | 0.63 | 0.78 | 1.20 |
| 12-12 17:16 | +5 | BTC | UP | 0.63 | 0.71 | 0.48 |
| 12-12 17:16 | +10 stop | DOGE | UP | 0.57 | 0.33 | -2.74 |
| 12-12 17:16 | +20 | DOGE | UP | 0.57 | open |  |
| 12-12 17:16 | +15 | DOGE | UP | 0.57 | open |  |
| 12-12 17:16 | +10 | DOGE | UP | 0.57 | open |  |

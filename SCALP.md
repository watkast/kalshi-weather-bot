# Range-Scalp Bot

*Updated Sun Dec 20 13:27 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 93208 | 81299 | 11909 (246) | 6 | $-25033.08 | -4.3% |
| **+10¢** | 69095 | 55162 | 13933 (303) | 8 | $-23652.55 | -5.4% |
| **+15¢** | 57832 | 42837 | 14995 (385) | 8 | $-21247.84 | -5.9% |
| **+20¢** | 51440 | 35676 | 15764 (470) | 8 | $-19137.82 | -5.9% |
| **+10¢ (15¢ stop)** | 112681 | 112354 | 327 (197) | 0 | $-40776.29 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-20 13:24 | +10 stop | NEAR | UP | 0.69 | 0.83 | 1.15 |
| 12-20 13:23 | +10 stop | BTC | UP | 0.66 | 0.88 | 1.96 |
| 12-20 13:23 | +5 | BTC | UP | 0.66 | 0.72 | 0.29 |
| 12-20 13:23 | +10 stop | SOL | UP | 0.63 | 0.74 | 0.79 |
| 12-20 13:23 | +10 stop | ETH | DOWN | 0.62 | 0.46 | -1.95 |
| 12-20 13:23 | +20 | ETH | DOWN | 0.62 | open |  |
| 12-20 13:23 | +15 | ETH | DOWN | 0.62 | open |  |
| 12-20 13:23 | +10 | ETH | DOWN | 0.62 | open |  |
| 12-20 13:23 | +5 | ETH | DOWN | 0.62 | open |  |
| 12-20 13:23 | +10 stop | DOGE | DOWN | 0.48 | 0.60 | 0.85 |
| 12-20 13:23 | +5 | DOGE | DOWN | 0.48 | 0.60 | 0.85 |
| 12-20 13:23 | +20 | BTC | DOWN | 0.55 | open |  |
| 12-20 13:23 | +15 | BTC | DOWN | 0.55 | open |  |
| 12-20 13:23 | +10 | BTC | DOWN | 0.56 | open |  |
| 12-20 13:23 | +5 | BTC | DOWN | 0.56 | 0.61 | 0.15 |
| 12-20 13:22 | +10 stop | XRP | DOWN | 0.52 | 0.31 | -2.43 |
| 12-20 13:22 | +10 stop | SOL | DOWN | 0.64 | 0.44 | -2.35 |
| 12-20 13:21 | +10 stop | DOGE | DOWN | 0.64 | 0.74 | 0.69 |
| 12-20 13:21 | +15 | DOGE | DOWN | 0.65 | open |  |
| 12-20 13:21 | +10 | DOGE | DOWN | 0.65 | open |  |
| 12-20 13:20 | +5 | DOGE | DOWN | 0.68 | 0.74 | 0.30 |
| 12-20 13:20 | +10 stop | ZEC | UP | 0.66 | 0.81 | 1.23 |
| 12-20 13:20 | +15 | ZEC | UP | 0.66 | 0.81 | 1.23 |
| 12-20 13:20 | +10 | ZEC | UP | 0.66 | 0.81 | 1.23 |
| 12-20 13:20 | +5 | ZEC | UP | 0.66 | 0.71 | 0.19 |
| 12-20 13:20 | +10 stop | HYPE | UP | 0.63 | 0.78 | 1.20 |
| 12-20 13:19 | +10 stop | SOL | UP | 0.63 | 0.48 | -1.85 |
| 12-20 13:19 | +10 stop | BTC | DOWN | 0.68 | 0.53 | -1.84 |
| 12-20 13:19 | +10 | BTC | DOWN | 0.63 | 0.75 | 0.89 |
| 12-20 13:19 | +5 | BTC | DOWN | 0.64 | 0.70 | 0.28 |
| 12-20 13:18 | +10 stop | ZEC | UP | 0.52 | 0.71 | 1.57 |
| 12-20 13:18 | +20 | ZEC | UP | 0.52 | 0.81 | 2.61 |
| 12-20 13:18 | +15 | ZEC | UP | 0.52 | 0.71 | 1.57 |
| 12-20 13:18 | +10 | ZEC | UP | 0.52 | 0.71 | 1.57 |
| 12-20 13:18 | +5 | ZEC | UP | 0.51 | 0.58 | 0.34 |
| 12-20 13:18 | +5 | BTC | DOWN | 0.61 | 0.66 | 0.17 |
| 12-20 13:17 | +10 stop | HYPE | DOWN | 0.58 | 0.36 | -2.55 |
| 12-20 13:17 | +15 | HYPE | DOWN | 0.58 | open |  |
| 12-20 13:17 | +10 | HYPE | DOWN | 0.58 | open |  |
| 12-20 13:17 | +5 | HYPE | DOWN | 0.58 | open |  |

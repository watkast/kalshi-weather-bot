# Range-Scalp Bot

*Updated Sat Dec 19 15:24 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 91750 | 80038 | 11712 (236) | 6 | $-24637.97 | -4.3% |
| **+10¢** | 68023 | 54319 | 13704 (293) | 6 | $-23231.39 | -5.4% |
| **+15¢** | 56940 | 42191 | 14749 (374) | 6 | $-20872.22 | -5.8% |
| **+20¢** | 50661 | 35158 | 15503 (458) | 6 | $-18730.20 | -5.9% |
| **+10¢ (15¢ stop)** | 110932 | 110619 | 313 (189) | 3 | $-40225.65 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-19 15:24 | +10 | BTC | UP | 0.65 | open |  |
| 12-19 15:24 | +10 stop | NEAR | DOWN | 0.54 | open |  |
| 12-19 15:23 | +10 stop | BNB | UP | 0.54 | 0.37 | -2.05 |
| 12-19 15:23 | +5 | DOGE | UP | 0.67 | 0.74 | 0.40 |
| 12-19 15:22 | +10 stop | DOGE | UP | 0.66 | 0.76 | 0.71 |
| 12-19 15:22 | +10 stop | ETH | UP | 0.48 | 0.58 | 0.64 |
| 12-19 15:21 | +10 stop | NEAR | DOWN | 0.62 | 0.46 | -1.91 |
| 12-19 15:21 | +20 | NEAR | DOWN | 0.62 | open |  |
| 12-19 15:21 | +15 | NEAR | DOWN | 0.62 | open |  |
| 12-19 15:21 | +10 | NEAR | DOWN | 0.62 | open |  |
| 12-19 15:21 | +5 | NEAR | DOWN | 0.62 | open |  |
| 12-19 15:21 | +10 stop | ETH | UP | 0.48 | 0.58 | 0.64 |
| 12-19 15:21 | +10 stop | BTC | UP | 0.55 | open |  |
| 12-19 15:21 | +10 stop | HYPE | DOWN | 0.54 | 0.70 | 1.27 |
| 12-19 15:21 | +10 stop | BNB | DOWN | 0.65 | 0.44 | -2.44 |
| 12-19 15:21 | +10 stop | XRP | DOWN | 0.63 | open |  |
| 12-19 15:21 | +10 | XRP | DOWN | 0.63 | open |  |
| 12-19 15:21 | +5 | XRP | DOWN | 0.63 | open |  |
| 12-19 15:20 | +10 stop | DOGE | DOWN | 0.71 | 0.52 | -2.23 |
| 12-19 15:19 | +10 stop | ETH | DOWN | 0.61 | 0.42 | -2.25 |
| 12-19 15:19 | +20 | ETH | DOWN | 0.61 | open |  |
| 12-19 15:19 | +15 | ETH | DOWN | 0.61 | open |  |
| 12-19 15:19 | +10 | ETH | DOWN | 0.61 | open |  |
| 12-19 15:19 | +5 | ETH | DOWN | 0.61 | open |  |
| 12-19 15:18 | +10 stop | HYPE | DOWN | 0.59 | 0.70 | 0.78 |
| 12-19 15:18 | +5 | XRP | DOWN | 0.67 | 0.74 | 0.40 |
| 12-19 15:17 | +10 stop | BTC | DOWN | 0.68 | 0.50 | -2.14 |
| 12-19 15:17 | +10 stop | DOGE | DOWN | 0.66 | 0.76 | 0.71 |
| 12-19 15:17 | +5 | BTC | DOWN | 0.68 | open |  |
| 12-19 15:17 | +10 stop | NEAR | DOWN | 0.61 | 0.73 | 0.87 |
| 12-19 15:17 | +20 | NEAR | DOWN | 0.61 | 0.82 | 1.80 |
| 12-19 15:17 | +15 | NEAR | DOWN | 0.61 | 0.81 | 1.70 |
| 12-19 15:17 | +10 | NEAR | DOWN | 0.61 | 0.73 | 0.87 |
| 12-19 15:17 | +5 | NEAR | DOWN | 0.61 | 0.68 | 0.35 |
| 12-19 15:17 | +10 stop | HYPE | UP | 0.55 | 0.39 | -1.95 |
| 12-19 15:17 | +20 | HYPE | UP | 0.55 | open |  |
| 12-19 15:17 | +15 | HYPE | UP | 0.55 | open |  |
| 12-19 15:17 | +10 | HYPE | UP | 0.55 | open |  |
| 12-19 15:17 | +5 | HYPE | UP | 0.54 | open |  |
| 12-19 15:17 | +10 stop | XRP | DOWN | 0.66 | 0.77 | 0.81 |

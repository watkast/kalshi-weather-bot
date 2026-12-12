# Range-Scalp Bot

*Updated Sat Dec 12 15:30 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 85009 | 74145 | 10864 (212) | 6 | $-22985.36 | -4.3% |
| **+10¢** | 63120 | 50404 | 12716 (265) | 6 | $-21712.10 | -5.5% |
| **+15¢** | 52830 | 39138 | 13692 (331) | 6 | $-19655.28 | -5.9% |
| **+20¢** | 47016 | 32615 | 14401 (408) | 5 | $-17760.81 | -6.0% |
| **+10¢ (15¢ stop)** | 103099 | 102816 | 283 (172) | 0 | $-37871.59 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-12 15:26 | +10 stop | ETH | DOWN | 0.69 | 0.84 | 1.25 |
| 12-12 15:26 | +20 | ETH | DOWN | 0.69 | 0.89 | 1.78 |
| 12-12 15:26 | +10 | ETH | DOWN | 0.68 | 0.84 | 1.34 |
| 12-12 15:26 | +5 | ETH | DOWN | 0.68 | 0.76 | 0.51 |
| 12-12 15:24 | +10 stop | ETH | UP | 0.54 | 0.31 | -2.63 |
| 12-12 15:24 | +10 stop | SOL | DOWN | 0.65 | 0.79 | 1.12 |
| 12-12 15:24 | +10 stop | NEAR | UP | 0.65 | 0.85 | 1.75 |
| 12-12 15:23 | +10 stop | SOL | UP | 0.64 | 0.28 | -3.92 |
| 12-12 15:23 | +15 | SOL | UP | 0.66 | open |  |
| 12-12 15:23 | +10 | SOL | UP | 0.66 | open |  |
| 12-12 15:23 | +5 | SOL | UP | 0.66 | open |  |
| 12-12 15:23 | +5 | DOGE | UP | 0.46 | 0.67 | 1.76 |
| 12-12 15:21 | +10 stop | DOGE | UP | 0.61 | 0.45 | -1.95 |
| 12-12 15:21 | +10 | DOGE | UP | 0.63 | 0.99 | 3.48 |
| 12-12 15:21 | +5 | DOGE | UP | 0.63 | 0.69 | 0.28 |
| 12-12 15:20 | +10 stop | SOL | DOWN | 0.25 | 0.67 | 3.90 |
| 12-12 15:20 | +15 | SOL | DOWN | 0.25 | 0.67 | 3.90 |
| 12-12 15:20 | +10 | SOL | DOWN | 0.29 | 0.67 | 3.49 |
| 12-12 15:20 | +5 | SOL | DOWN | 0.29 | 0.67 | 3.49 |
| 12-12 15:20 | +10 stop | ZEC | UP | 0.70 | 0.88 | 1.57 |
| 12-12 15:20 | +5 | ETH | DOWN | 0.58 | 0.68 | 0.67 |
| 12-12 15:19 | +10 stop | ETH | DOWN | 0.64 | 0.48 | -1.95 |
| 12-12 15:19 | +15 | ETH | DOWN | 0.64 | 0.84 | 1.73 |
| 12-12 15:19 | +10 | ETH | DOWN | 0.64 | 0.74 | 0.69 |
| 12-12 15:19 | +5 | ETH | DOWN | 0.64 | 0.69 | 0.18 |
| 12-12 15:18 | +15 | BTC | DOWN | 0.65 | open |  |
| 12-12 15:18 | +10 stop | BNB | DOWN | 0.68 | 0.53 | -1.84 |
| 12-12 15:18 | +10 | BNB | DOWN | 0.70 | open |  |
| 12-12 15:18 | +10 stop | BTC | DOWN | 0.64 | 0.12 | -5.45 |
| 12-12 15:18 | +10 | BTC | DOWN | 0.64 | open |  |
| 12-12 15:18 | +5 | BTC | DOWN | 0.70 | open |  |
| 12-12 15:18 | +5 | BNB | DOWN | 0.71 | open |  |
| 12-12 15:17 | +10 stop | SOL | DOWN | 0.66 | 0.77 | 0.81 |
| 12-12 15:17 | +5 | SOL | DOWN | 0.66 | 0.71 | 0.19 |
| 12-12 15:17 | +5 | ETH | DOWN | 0.62 | 0.72 | 0.68 |
| 12-12 15:16 | +5 | BTC | DOWN | 0.57 | 0.62 | 0.15 |
| 12-12 15:16 | +10 stop | HYPE | DOWN | 0.63 | 0.73 | 0.69 |
| 12-12 15:16 | +20 | HYPE | DOWN | 0.63 | 0.84 | 1.83 |
| 12-12 15:16 | +15 | HYPE | DOWN | 0.63 | 0.78 | 1.20 |
| 12-12 15:16 | +10 | HYPE | DOWN | 0.63 | 0.73 | 0.69 |

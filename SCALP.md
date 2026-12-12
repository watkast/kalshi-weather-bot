# Range-Scalp Bot

*Updated Sat Dec 12 01:32 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 84676 | 73853 | 10823 (212) | 1 | $-22893.89 | -4.3% |
| **+10¢** | 62874 | 50208 | 12666 (265) | 2 | $-21610.86 | -5.5% |
| **+15¢** | 52631 | 38988 | 13643 (331) | 3 | $-19599.96 | -5.9% |
| **+20¢** | 46846 | 32500 | 14346 (408) | 3 | $-17656.95 | -6.0% |
| **+10¢ (15¢ stop)** | 102704 | 102421 | 283 (172) | 3 | $-37772.24 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-12 01:31 | +5 | BTC | UP | 0.66 | 0.74 | 0.50 |
| 12-12 01:31 | +10 stop | HYPE | UP | 0.65 | open |  |
| 12-12 01:31 | +20 | HYPE | UP | 0.65 | open |  |
| 12-12 01:31 | +15 | HYPE | UP | 0.66 | open |  |
| 12-12 01:31 | +10 | HYPE | UP | 0.66 | open |  |
| 12-12 01:31 | +5 | HYPE | UP | 0.66 | open |  |
| 12-12 01:31 | +15 | BTC | UP | 0.62 | open |  |
| 12-12 01:31 | +10 | BTC | UP | 0.63 | 0.74 | 0.79 |
| 12-12 01:31 | +5 | BTC | UP | 0.63 | 0.69 | 0.28 |
| 12-12 01:31 | +10 stop | BTC | UP | 0.70 | open |  |
| 12-12 01:31 | +20 | BTC | UP | 0.70 | open |  |
| 12-12 01:31 | +10 stop | ZEC | UP | 0.69 | open |  |
| 12-12 01:31 | +20 | ZEC | UP | 0.68 | open |  |
| 12-12 01:31 | +15 | ZEC | UP | 0.68 | open |  |
| 12-12 01:31 | +10 | ZEC | UP | 0.68 | open |  |
| 12-12 01:31 | +5 | ZEC | UP | 0.68 | 0.74 | 0.30 |
| 12-12 01:24 | +10 stop | HYPE | UP | 0.56 | 0.33 | -2.68 |
| 12-12 01:24 | +20 | HYPE | UP | 0.56 | 0.94 | 3.55 |
| 12-12 01:24 | +15 | HYPE | UP | 0.56 | 0.94 | 3.55 |
| 12-12 01:24 | +10 | HYPE | UP | 0.56 | 0.94 | 3.55 |
| 12-12 01:24 | +5 | HYPE | UP | 0.56 | 0.94 | 3.55 |
| 12-12 01:24 | +10 stop | ZEC | UP | 0.67 | 0.35 | -3.52 |
| 12-12 01:22 | +10 stop | NEAR | DOWN | 0.59 | 0.41 | -2.14 |
| 12-12 01:22 | +5 | NEAR | DOWN | 0.59 | yes | -6.07 |
| 12-12 01:21 | +10 stop | BNB | UP | 0.58 | 0.72 | 1.07 |
| 12-12 01:21 | +10 stop | ZEC | DOWN | 0.63 | 0.46 | -2.05 |
| 12-12 01:21 | +10 stop | ETH | UP | 0.71 | 0.91 | 1.76 |
| 12-12 01:20 | +10 stop | ZEC | DOWN | 0.56 | 0.69 | 0.97 |
| 12-12 01:19 | +10 stop | SOL | UP | 0.55 | 0.79 | 2.10 |
| 12-12 01:19 | +5 | XRP | UP | 0.67 | 0.74 | 0.40 |
| 12-12 01:19 | +10 stop | DOGE | UP | 0.68 | 0.80 | 0.92 |
| 12-12 01:19 | +10 | BTC | UP | 0.61 | 0.76 | 1.20 |
| 12-12 01:19 | +10 stop | BNB | UP | 0.57 | 0.67 | 0.66 |
| 12-12 01:18 | +10 stop | DOGE | UP | 0.59 | 0.69 | 0.68 |
| 12-12 01:18 | +10 stop | BTC | UP | 0.56 | 0.66 | 0.66 |
| 12-12 01:17 | +10 stop | XRP | UP | 0.64 | 0.74 | 0.69 |
| 12-12 01:17 | +20 | XRP | UP | 0.64 | 0.93 | 2.68 |
| 12-12 01:17 | +15 | XRP | UP | 0.64 | 0.80 | 1.31 |
| 12-12 01:17 | +10 | XRP | UP | 0.64 | 0.74 | 0.69 |
| 12-12 01:17 | +5 | XRP | UP | 0.64 | 0.72 | 0.48 |

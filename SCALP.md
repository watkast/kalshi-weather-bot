# Range-Scalp Bot

*Updated Wed Dec 23 05:21 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 96981 | 84592 | 12389 (251) | 7 | $-26153.01 | -4.3% |
| **+10¢** | 71796 | 57302 | 14494 (307) | 8 | $-24773.81 | -5.5% |
| **+15¢** | 60100 | 44508 | 15592 (391) | 8 | $-22222.59 | -5.9% |
| **+20¢** | 53437 | 37035 | 16402 (482) | 8 | $-20083.85 | -6.0% |
| **+10¢ (15¢ stop)** | 117025 | 116683 | 342 (203) | 2 | $-42188.55 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-23 05:20 | +5 | HYPE | UP | 0.64 | open |  |
| 12-23 05:19 | +10 stop | XRP | DOWN | 0.71 | open |  |
| 12-23 05:18 | +10 stop | BNB | DOWN | 0.64 | 0.74 | 0.69 |
| 12-23 05:18 | +5 | NEAR | DOWN | 0.70 | 0.82 | 0.94 |
| 12-23 05:18 | +10 stop | DOGE | DOWN | 0.62 | 0.72 | 0.68 |
| 12-23 05:18 | +10 stop | ETH | DOWN | 0.63 | 0.76 | 1.00 |
| 12-23 05:18 | +10 stop | BTC | DOWN | 0.62 | 0.73 | 0.79 |
| 12-23 05:18 | +10 stop | SOL | DOWN | 0.63 | 0.74 | 0.79 |
| 12-23 05:18 | +10 stop | XRP | UP | 0.50 | 0.35 | -1.84 |
| 12-23 05:17 | +10 stop | ZEC | DOWN | 0.65 | 0.82 | 1.43 |
| 12-23 05:17 | +20 | ZEC | DOWN | 0.65 | 0.87 | 1.96 |
| 12-23 05:17 | +15 | ZEC | DOWN | 0.65 | 0.82 | 1.43 |
| 12-23 05:17 | +10 | ZEC | DOWN | 0.65 | 0.82 | 1.43 |
| 12-23 05:17 | +5 | ZEC | DOWN | 0.65 | 0.70 | 0.19 |
| 12-23 05:16 | +10 stop | XRP | UP | 0.69 | 0.54 | -1.83 |
| 12-23 05:16 | +20 | XRP | UP | 0.69 | open |  |
| 12-23 05:16 | +15 | XRP | UP | 0.69 | open |  |
| 12-23 05:16 | +10 | XRP | UP | 0.69 | open |  |
| 12-23 05:16 | +5 | XRP | UP | 0.69 | open |  |
| 12-23 05:16 | +10 stop | ETH | UP | 0.61 | 0.45 | -1.95 |
| 12-23 05:16 | +20 | ETH | UP | 0.61 | open |  |
| 12-23 05:16 | +15 | ETH | UP | 0.61 | open |  |
| 12-23 05:16 | +10 | ETH | UP | 0.61 | open |  |
| 12-23 05:16 | +5 | ETH | UP | 0.61 | open |  |
| 12-23 05:16 | +10 stop | BNB | UP | 0.63 | 0.46 | -2.05 |
| 12-23 05:16 | +20 | BNB | UP | 0.62 | open |  |
| 12-23 05:16 | +15 | BNB | UP | 0.61 | open |  |
| 12-23 05:16 | +10 | BNB | UP | 0.61 | open |  |
| 12-23 05:16 | +5 | BNB | UP | 0.61 | open |  |
| 12-23 05:16 | +10 stop | NEAR | UP | 0.52 | 0.36 | -1.95 |
| 12-23 05:16 | +20 | NEAR | UP | 0.52 | open |  |
| 12-23 05:16 | +15 | NEAR | UP | 0.52 | open |  |
| 12-23 05:16 | +10 | NEAR | UP | 0.52 | open |  |
| 12-23 05:16 | +5 | NEAR | UP | 0.52 | 0.61 | 0.55 |
| 12-23 05:16 | +10 stop | DOGE | UP | 0.62 | 0.47 | -1.85 |
| 12-23 05:16 | +20 | DOGE | UP | 0.62 | open |  |
| 12-23 05:16 | +15 | DOGE | UP | 0.62 | open |  |
| 12-23 05:16 | +10 | DOGE | UP | 0.62 | open |  |
| 12-23 05:16 | +5 | DOGE | UP | 0.62 | open |  |
| 12-23 05:16 | +10 stop | SOL | UP | 0.60 | 0.41 | -2.24 |

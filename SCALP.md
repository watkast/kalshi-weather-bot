# Range-Scalp Bot

*Updated Wed Dec 23 04:20 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 96914 | 84542 | 12372 (251) | 5 | $-26072.67 | -4.3% |
| **+10¢** | 71746 | 57272 | 14474 (307) | 6 | $-24678.71 | -5.5% |
| **+15¢** | 60058 | 44486 | 15572 (391) | 9 | $-22133.04 | -5.9% |
| **+20¢** | 53399 | 37017 | 16382 (482) | 9 | $-19998.98 | -6.0% |
| **+10¢ (15¢ stop)** | 116941 | 116599 | 342 (203) | 5 | $-42162.52 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-23 04:20 | +5 | BNB | DOWN | 0.51 | open |  |
| 12-23 04:19 | +5 | BNB | DOWN | 0.57 | 0.67 | 0.66 |
| 12-23 04:19 | +5 | BTC | DOWN | 0.63 | open |  |
| 12-23 04:19 | +5 | XRP | DOWN | 0.66 | open |  |
| 12-23 04:19 | +5 | ETH | DOWN | 0.69 | open |  |
| 12-23 04:19 | +10 stop | DOGE | DOWN | 0.66 | open |  |
| 12-23 04:19 | +10 stop | BNB | DOWN | 0.68 | 0.49 | -2.24 |
| 12-23 04:19 | +10 stop | NEAR | DOWN | 0.61 | 0.37 | -2.74 |
| 12-23 04:18 | +10 stop | BTC | DOWN | 0.61 | open |  |
| 12-23 04:18 | +10 stop | ZEC | UP | 0.60 | open |  |
| 12-23 04:18 | +10 stop | DOGE | UP | 0.59 | 0.36 | -2.61 |
| 12-23 04:17 | +5 | ZEC | UP | 0.61 | 0.67 | 0.27 |
| 12-23 04:17 | +10 stop | ETH | DOWN | 0.63 | open |  |
| 12-23 04:17 | +20 | ETH | DOWN | 0.63 | open |  |
| 12-23 04:17 | +15 | ETH | DOWN | 0.63 | open |  |
| 12-23 04:17 | +10 | ETH | DOWN | 0.63 | open |  |
| 12-23 04:17 | +5 | ETH | DOWN | 0.63 | 0.70 | 0.38 |
| 12-23 04:17 | +10 stop | SOL | DOWN | 0.63 | 0.74 | 0.79 |
| 12-23 04:17 | +20 | SOL | DOWN | 0.63 | open |  |
| 12-23 04:17 | +15 | SOL | DOWN | 0.63 | open |  |
| 12-23 04:17 | +10 | SOL | DOWN | 0.63 | 0.74 | 0.79 |
| 12-23 04:17 | +5 | SOL | DOWN | 0.63 | 0.74 | 0.79 |
| 12-23 04:16 | +10 stop | BNB | DOWN | 0.61 | 0.46 | -1.85 |
| 12-23 04:16 | +20 | BNB | DOWN | 0.61 | open |  |
| 12-23 04:16 | +15 | BNB | DOWN | 0.61 | open |  |
| 12-23 04:16 | +10 | BNB | DOWN | 0.61 | open |  |
| 12-23 04:16 | +5 | BNB | DOWN | 0.61 | 0.66 | 0.17 |
| 12-23 04:16 | +10 stop | NEAR | DOWN | 0.61 | 0.45 | -1.95 |
| 12-23 04:16 | +20 | NEAR | DOWN | 0.61 | open |  |
| 12-23 04:16 | +15 | NEAR | DOWN | 0.61 | open |  |
| 12-23 04:16 | +10 | NEAR | DOWN | 0.61 | open |  |
| 12-23 04:16 | +5 | NEAR | DOWN | 0.61 | open |  |
| 12-23 04:16 | +10 stop | DOGE | DOWN | 0.60 | 0.41 | -2.24 |
| 12-23 04:16 | +20 | DOGE | DOWN | 0.60 | open |  |
| 12-23 04:16 | +15 | DOGE | DOWN | 0.60 | open |  |
| 12-23 04:16 | +10 | DOGE | DOWN | 0.60 | 0.73 | 0.99 |
| 12-23 04:16 | +5 | DOGE | DOWN | 0.60 | 0.73 | 0.99 |
| 12-23 04:16 | +10 stop | HYPE | DOWN | 0.67 | 0.77 | 0.71 |
| 12-23 04:16 | +20 | HYPE | DOWN | 0.67 | open |  |
| 12-23 04:16 | +15 | HYPE | DOWN | 0.67 | open |  |

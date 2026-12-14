# Range-Scalp Bot

*Updated Mon Dec 14 14:25 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 86427 | 75378 | 11049 (216) | 2 | $-23387.56 | -4.3% |
| **+10¢** | 64171 | 51245 | 12926 (270) | 2 | $-22031.51 | -5.5% |
| **+15¢** | 53704 | 39785 | 13919 (339) | 3 | $-19954.22 | -5.9% |
| **+20¢** | 47786 | 33140 | 14646 (417) | 3 | $-18082.11 | -6.0% |
| **+10¢ (15¢ stop)** | 104791 | 104503 | 288 (175) | 0 | $-38353.54 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-14 14:24 | +5 | BTC | DOWN | 0.57 | 0.63 | 0.25 |
| 12-14 14:23 | +10 stop | BTC | DOWN | 0.69 | 0.51 | -2.13 |
| 12-14 14:22 | +10 stop | BTC | DOWN | 0.63 | 0.46 | -2.05 |
| 12-14 14:22 | +10 | BTC | DOWN | 0.63 | open |  |
| 12-14 14:22 | +5 | BTC | DOWN | 0.63 | 0.69 | 0.28 |
| 12-14 14:21 | +10 | ETH | UP | 0.71 | 0.82 | 0.84 |
| 12-14 14:19 | +10 stop | SOL | DOWN | 0.58 | 0.78 | 1.69 |
| 12-14 14:19 | +10 stop | BNB | DOWN | 0.71 | 0.81 | 0.74 |
| 12-14 14:19 | +10 | BNB | DOWN | 0.71 | 0.81 | 0.74 |
| 12-14 14:19 | +5 | BNB | DOWN | 0.71 | 0.80 | 0.63 |
| 12-14 14:19 | +10 stop | ZEC | DOWN | 0.66 | 0.82 | 1.29 |
| 12-14 14:19 | +20 | ZEC | DOWN | 0.66 | 0.88 | 1.96 |
| 12-14 14:19 | +15 | ZEC | DOWN | 0.66 | 0.82 | 1.33 |
| 12-14 14:19 | +10 | ZEC | DOWN | 0.66 | 0.82 | 1.33 |
| 12-14 14:19 | +5 | ZEC | DOWN | 0.66 | 0.82 | 1.33 |
| 12-14 14:18 | +10 stop | HYPE | UP | 0.52 | 0.63 | 0.75 |
| 12-14 14:18 | +10 | HYPE | UP | 0.52 | 0.63 | 0.75 |
| 12-14 14:18 | +10 stop | NEAR | DOWN | 0.70 | 0.81 | 0.82 |
| 12-14 14:18 | +10 | NEAR | DOWN | 0.70 | 0.81 | 0.79 |
| 12-14 14:18 | +5 | NEAR | DOWN | 0.70 | 0.79 | 0.58 |
| 12-14 14:18 | +5 | BNB | DOWN | 0.63 | 0.68 | 0.17 |
| 12-14 14:17 | +10 stop | SOL | DOWN | 0.59 | 0.69 | 0.68 |
| 12-14 14:17 | +10 stop | DOGE | DOWN | 0.57 | 0.74 | 1.38 |
| 12-14 14:17 | +20 | DOGE | DOWN | 0.57 | 0.81 | 2.11 |
| 12-14 14:17 | +15 | DOGE | DOWN | 0.57 | 0.74 | 1.38 |
| 12-14 14:17 | +10 | DOGE | DOWN | 0.57 | 0.74 | 1.38 |
| 12-14 14:17 | +5 | DOGE | DOWN | 0.57 | 0.65 | 0.46 |
| 12-14 14:17 | +10 stop | BTC | DOWN | 0.66 | 0.77 | 0.81 |
| 12-14 14:17 | +20 | BTC | DOWN | 0.66 | open |  |
| 12-14 14:17 | +15 | BTC | DOWN | 0.66 | open |  |
| 12-14 14:17 | +10 | BTC | DOWN | 0.66 | 0.77 | 0.81 |
| 12-14 14:17 | +5 | BTC | DOWN | 0.66 | 0.74 | 0.50 |
| 12-14 14:17 | +10 stop | BNB | DOWN | 0.58 | 0.68 | 0.66 |
| 12-14 14:17 | +20 | BNB | DOWN | 0.58 | 0.80 | 1.90 |
| 12-14 14:17 | +15 | BNB | DOWN | 0.58 | 0.80 | 1.90 |
| 12-14 14:17 | +10 | BNB | DOWN | 0.58 | 0.68 | 0.66 |
| 12-14 14:17 | +5 | BNB | DOWN | 0.58 | 0.63 | 0.15 |
| 12-14 14:17 | +5 | HYPE | UP | 0.63 | open |  |
| 12-14 14:17 | +5 | ETH | UP | 0.65 | 0.70 | 0.19 |
| 12-14 14:17 | +10 stop | SOL | UP | 0.59 | 0.44 | -1.85 |

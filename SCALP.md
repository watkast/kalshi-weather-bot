# Range-Scalp Bot

*Updated Thu Dec 17 00:20 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 87811 | 76564 | 11247 (224) | 0 | $-23842.80 | -4.3% |
| **+10¢** | 65172 | 52030 | 13142 (279) | 3 | $-22397.40 | -5.5% |
| **+15¢** | 54549 | 40403 | 14146 (353) | 4 | $-20209.03 | -5.9% |
| **+20¢** | 48548 | 33667 | 14881 (433) | 5 | $-18265.05 | -6.0% |
| **+10¢ (15¢ stop)** | 106336 | 106036 | 300 (182) | 0 | $-38799.39 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-17 00:20 | +10 stop | NEAR | DOWN | 0.48 | 0.58 | 0.65 |
| 12-17 00:20 | +10 | NEAR | DOWN | 0.48 | 0.58 | 0.65 |
| 12-17 00:20 | +5 | NEAR | DOWN | 0.48 | 0.58 | 0.65 |
| 12-17 00:19 | +10 stop | NEAR | UP | 0.45 | 0.58 | 0.95 |
| 12-17 00:19 | +20 | NEAR | UP | 0.44 | open |  |
| 12-17 00:19 | +15 | NEAR | UP | 0.45 | open |  |
| 12-17 00:19 | +10 | NEAR | UP | 0.45 | 0.58 | 0.94 |
| 12-17 00:19 | +5 | NEAR | UP | 0.45 | 0.58 | 0.94 |
| 12-17 00:19 | +5 | ETH | DOWN | 0.71 | 0.78 | 0.42 |
| 12-17 00:19 | +10 stop | XRP | DOWN | 0.65 | 0.79 | 1.12 |
| 12-17 00:18 | +5 | SOL | DOWN | 0.69 | 0.77 | 0.52 |
| 12-17 00:18 | +5 | DOGE | DOWN | 0.59 | 0.68 | 0.58 |
| 12-17 00:18 | +5 | XRP | DOWN | 0.65 | 0.74 | 0.60 |
| 12-17 00:18 | +15 | ZEC | DOWN | 0.70 | 0.96 | 2.44 |
| 12-17 00:17 | +10 stop | ETH | DOWN | 0.62 | 0.78 | 1.30 |
| 12-17 00:17 | +20 | ETH | DOWN | 0.62 | 0.82 | 1.72 |
| 12-17 00:17 | +15 | ETH | DOWN | 0.62 | 0.78 | 1.30 |
| 12-17 00:17 | +10 | ETH | DOWN | 0.62 | 0.78 | 1.30 |
| 12-17 00:17 | +5 | ETH | DOWN | 0.62 | 0.67 | 0.17 |
| 12-17 00:17 | +10 stop | ZEC | DOWN | 0.68 | 0.78 | 0.71 |
| 12-17 00:17 | +10 | ZEC | DOWN | 0.68 | 0.78 | 0.71 |
| 12-17 00:17 | +5 | ZEC | DOWN | 0.68 | 0.77 | 0.58 |
| 12-17 00:17 | +10 stop | SOL | DOWN | 0.63 | 0.77 | 1.10 |
| 12-17 00:17 | +20 | SOL | DOWN | 0.63 | open |  |
| 12-17 00:17 | +15 | SOL | DOWN | 0.63 | 0.78 | 1.20 |
| 12-17 00:17 | +10 | SOL | DOWN | 0.63 | 0.77 | 1.10 |
| 12-17 00:17 | +5 | SOL | DOWN | 0.63 | 0.68 | 0.17 |
| 12-17 00:17 | +5 | BNB | DOWN | 0.63 | 0.69 | 0.28 |
| 12-17 00:17 | +10 stop | DOGE | UP | 0.49 | 0.31 | -2.13 |
| 12-17 00:17 | +20 | DOGE | UP | 0.49 | open |  |
| 12-17 00:17 | +15 | DOGE | UP | 0.49 | open |  |
| 12-17 00:17 | +10 | DOGE | UP | 0.49 | open |  |
| 12-17 00:17 | +5 | DOGE | UP | 0.49 | 0.54 | 0.14 |
| 12-17 00:17 | +10 stop | XRP | UP | 0.53 | 0.33 | -2.34 |
| 12-17 00:17 | +20 | XRP | UP | 0.53 | open |  |
| 12-17 00:17 | +15 | XRP | UP | 0.53 | open |  |
| 12-17 00:17 | +10 | XRP | UP | 0.53 | open |  |
| 12-17 00:17 | +5 | XRP | UP | 0.53 | 0.59 | 0.25 |
| 12-17 00:17 | +10 stop | ZEC | UP | 0.44 | 0.55 | 0.74 |
| 12-17 00:17 | +10 | ZEC | UP | 0.44 | 0.55 | 0.74 |

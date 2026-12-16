# Range-Scalp Bot

*Updated Wed Dec 16 07:26 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 87110 | 75970 | 11140 (219) | 5 | $-23568.62 | -4.3% |
| **+10¢** | 64662 | 51632 | 13030 (273) | 5 | $-22198.67 | -5.5% |
| **+15¢** | 54124 | 40094 | 14030 (347) | 6 | $-20055.70 | -5.9% |
| **+20¢** | 48172 | 33415 | 14757 (427) | 6 | $-18096.71 | -6.0% |
| **+10¢ (15¢ stop)** | 105553 | 105261 | 292 (177) | 0 | $-38605.05 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-16 07:23 | +10 stop | ZEC | UP | 0.58 | 0.68 | 0.66 |
| 12-16 07:22 | +10 stop | ZEC | UP | 0.58 | 0.69 | 0.77 |
| 12-16 07:21 | +10 stop | XRP | DOWN | 0.50 | 0.63 | 0.95 |
| 12-16 07:21 | +5 | DOGE | UP | 0.61 | 0.69 | 0.48 |
| 12-16 07:21 | +10 stop | NEAR | DOWN | 0.54 | 0.26 | -3.12 |
| 12-16 07:21 | +10 | NEAR | DOWN | 0.54 | open |  |
| 12-16 07:21 | +5 | NEAR | DOWN | 0.61 | open |  |
| 12-16 07:21 | +10 stop | ZEC | DOWN | 0.70 | 0.53 | -2.03 |
| 12-16 07:20 | +5 | DOGE | UP | 0.59 | 0.64 | 0.18 |
| 12-16 07:20 | +10 stop | BNB | UP | 0.69 | 0.92 | 2.11 |
| 12-16 07:20 | +10 stop | NEAR | DOWN | 0.50 | 0.62 | 0.85 |
| 12-16 07:20 | +20 | NEAR | DOWN | 0.50 | open |  |
| 12-16 07:20 | +15 | NEAR | DOWN | 0.50 | open |  |
| 12-16 07:20 | +10 | NEAR | DOWN | 0.50 | 0.62 | 0.85 |
| 12-16 07:20 | +5 | NEAR | DOWN | 0.50 | 0.58 | 0.44 |
| 12-16 07:20 | +10 stop | BTC | UP | 0.65 | 0.92 | 2.46 |
| 12-16 07:19 | +5 | DOGE | UP | 0.59 | 0.66 | 0.35 |
| 12-16 07:19 | +10 stop | ETH | UP | 0.67 | 0.77 | 0.71 |
| 12-16 07:19 | +5 | BNB | DOWN | 0.55 | open |  |
| 12-16 07:18 | +10 stop | ZEC | DOWN | 0.68 | 0.51 | -2.04 |
| 12-16 07:18 | +10 stop | XRP | DOWN | 0.62 | 0.45 | -2.01 |
| 12-16 07:18 | +20 | XRP | DOWN | 0.62 | open |  |
| 12-16 07:18 | +15 | XRP | DOWN | 0.62 | open |  |
| 12-16 07:18 | +10 | XRP | DOWN | 0.62 | open |  |
| 12-16 07:18 | +5 | XRP | DOWN | 0.61 | open |  |
| 12-16 07:18 | +5 | SOL | UP | 0.58 | 0.65 | 0.36 |
| 12-16 07:17 | +10 stop | BTC | DOWN | 0.63 | 0.48 | -1.85 |
| 12-16 07:17 | +10 | BTC | DOWN | 0.63 | open |  |
| 12-16 07:17 | +10 stop | ETH | DOWN | 0.54 | 0.38 | -1.95 |
| 12-16 07:17 | +20 | ETH | DOWN | 0.54 | open |  |
| 12-16 07:17 | +15 | ETH | DOWN | 0.54 | open |  |
| 12-16 07:17 | +10 | ETH | DOWN | 0.54 | open |  |
| 12-16 07:17 | +5 | ETH | DOWN | 0.54 | open |  |
| 12-16 07:17 | +10 stop | BNB | DOWN | 0.62 | 0.45 | -2.01 |
| 12-16 07:17 | +20 | BNB | DOWN | 0.62 | open |  |
| 12-16 07:17 | +15 | BNB | DOWN | 0.62 | open |  |
| 12-16 07:17 | +10 | BNB | DOWN | 0.60 | open |  |
| 12-16 07:17 | +5 | BNB | DOWN | 0.60 | 0.67 | 0.40 |
| 12-16 07:17 | +5 | BTC | DOWN | 0.65 | open |  |
| 12-16 07:16 | +10 stop | SOL | UP | 0.50 | 0.65 | 1.18 |

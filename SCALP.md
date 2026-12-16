# Range-Scalp Bot

*Updated Wed Dec 16 20:21 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 87648 | 76424 | 11224 (224) | 7 | $-23774.05 | -4.3% |
| **+10¢** | 65061 | 51941 | 13120 (279) | 6 | $-22356.85 | -5.5% |
| **+15¢** | 54454 | 40329 | 14125 (353) | 6 | $-20196.06 | -5.9% |
| **+20¢** | 48467 | 33608 | 14859 (433) | 6 | $-18241.70 | -6.0% |
| **+10¢ (15¢ stop)** | 106156 | 105856 | 300 (182) | 5 | $-38777.51 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-16 20:20 | +15 | BNB | DOWN | 0.67 | open |  |
| 12-16 20:20 | +5 | HYPE | UP | 0.67 | 0.72 | 0.19 |
| 12-16 20:20 | +10 stop | XRP | DOWN | 0.70 | open |  |
| 12-16 20:20 | +20 | XRP | DOWN | 0.70 | open |  |
| 12-16 20:20 | +15 | XRP | DOWN | 0.70 | open |  |
| 12-16 20:20 | +10 | XRP | DOWN | 0.70 | open |  |
| 12-16 20:20 | +10 stop | BNB | DOWN | 0.67 | open |  |
| 12-16 20:20 | +10 stop | BTC | DOWN | 0.65 | open |  |
| 12-16 20:20 | +10 stop | SOL | DOWN | 0.70 | open |  |
| 12-16 20:19 | +5 | ZEC | DOWN | 0.67 | 0.72 | 0.19 |
| 12-16 20:19 | +10 stop | ETH | DOWN | 0.59 | 0.72 | 1.00 |
| 12-16 20:19 | +10 stop | DOGE | DOWN | 0.62 | 0.77 | 1.20 |
| 12-16 20:19 | +10 | DOGE | DOWN | 0.63 | 0.77 | 1.11 |
| 12-16 20:19 | +10 stop | XRP | DOWN | 0.58 | 0.74 | 1.28 |
| 12-16 20:19 | +10 | XRP | DOWN | 0.58 | 0.74 | 1.28 |
| 12-16 20:19 | +10 stop | ZEC | DOWN | 0.61 | 0.72 | 0.78 |
| 12-16 20:18 | +10 stop | BTC | UP | 0.64 | 0.46 | -2.15 |
| 12-16 20:18 | +10 | BTC | UP | 0.64 | open |  |
| 12-16 20:18 | +5 | DOGE | UP | 0.56 | open |  |
| 12-16 20:18 | +5 | BTC | UP | 0.64 | open |  |
| 12-16 20:17 | +10 stop | BNB | UP | 0.62 | 0.46 | -1.95 |
| 12-16 20:17 | +10 | BNB | UP | 0.62 | open |  |
| 12-16 20:17 | +5 | BNB | UP | 0.62 | open |  |
| 12-16 20:17 | +10 stop | ETH | UP | 0.62 | 0.41 | -2.44 |
| 12-16 20:17 | +10 | ETH | UP | 0.62 | open |  |
| 12-16 20:17 | +5 | ETH | UP | 0.62 | open |  |
| 12-16 20:17 | +10 stop | HYPE | UP | 0.54 | 0.67 | 0.96 |
| 12-16 20:17 | +20 | HYPE | UP | 0.54 | 0.75 | 1.78 |
| 12-16 20:17 | +15 | HYPE | UP | 0.54 | 0.72 | 1.47 |
| 12-16 20:17 | +10 | HYPE | UP | 0.54 | 0.67 | 0.96 |
| 12-16 20:17 | +5 | HYPE | UP | 0.54 | 0.59 | 0.15 |
| 12-16 20:17 | +5 | NEAR | UP | 0.58 | open |  |
| 12-16 20:17 | +10 stop | BTC | UP | 0.54 | 0.64 | 0.65 |
| 12-16 20:17 | +20 | BTC | UP | 0.54 | open |  |
| 12-16 20:17 | +15 | BTC | UP | 0.54 | open |  |
| 12-16 20:17 | +10 | BTC | UP | 0.54 | 0.64 | 0.65 |
| 12-16 20:17 | +5 | BTC | UP | 0.54 | 0.59 | 0.15 |
| 12-16 20:16 | +10 stop | SOL | UP | 0.64 | 0.48 | -1.95 |
| 12-16 20:16 | +20 | SOL | UP | 0.64 | open |  |
| 12-16 20:16 | +15 | SOL | UP | 0.64 | open |  |

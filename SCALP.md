# Range-Scalp Bot

*Updated Sat Dec 05 14:10 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 79450 | 69288 | 10162 (183) | 2 | $-21627.68 | -4.3% |
| **+10¢** | 59070 | 47177 | 11893 (229) | 4 | $-20474.08 | -5.5% |
| **+15¢** | 49479 | 36678 | 12801 (290) | 4 | $-18436.68 | -5.9% |
| **+20¢** | 44041 | 30569 | 13472 (364) | 4 | $-16714.50 | -6.0% |
| **+10¢ (15¢ stop)** | 96566 | 96324 | 242 (145) | 0 | $-35765.70 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-05 14:08 | +10 stop | HYPE | UP | 0.70 | 0.51 | -2.23 |
| 12-05 14:07 | +10 stop | SOL | UP | 0.64 | 0.85 | 1.84 |
| 12-05 14:07 | +10 stop | DOGE | UP | 0.52 | 0.76 | 2.09 |
| 12-05 14:07 | +5 | DOGE | UP | 0.52 | 0.60 | 0.45 |
| 12-05 14:07 | +10 stop | HYPE | DOWN | 0.68 | 0.41 | -3.03 |
| 12-05 14:07 | +10 | HYPE | DOWN | 0.69 | open |  |
| 12-05 14:07 | +5 | HYPE | DOWN | 0.69 | open |  |
| 12-05 14:07 | +5 | ZEC | UP | 0.46 | 0.60 | 1.05 |
| 12-05 14:07 | +10 stop | HYPE | DOWN | 0.58 | 0.68 | 0.66 |
| 12-05 14:07 | +15 | HYPE | DOWN | 0.58 | open |  |
| 12-05 14:07 | +10 | HYPE | DOWN | 0.58 | 0.68 | 0.66 |
| 12-05 14:07 | +5 | HYPE | DOWN | 0.58 | 0.68 | 0.66 |
| 12-05 14:06 | +10 stop | SOL | DOWN | 0.51 | 0.62 | 0.75 |
| 12-05 14:06 | +10 stop | DOGE | DOWN | 0.55 | 0.68 | 0.96 |
| 12-05 14:06 | +5 | ZEC | UP | 0.49 | 0.61 | 0.85 |
| 12-05 14:06 | +10 stop | ETH | UP | 0.46 | 0.66 | 1.66 |
| 12-05 14:05 | +5 | XRP | UP | 0.70 | 0.76 | 0.32 |
| 12-05 14:04 | +5 | NEAR | DOWN | 0.71 | 0.77 | 0.32 |
| 12-05 14:04 | +5 | BTC | UP | 0.69 | 0.82 | 1.04 |
| 12-05 14:03 | +10 stop | ZEC | UP | 0.58 | 0.78 | 1.69 |
| 12-05 14:03 | +20 | ZEC | UP | 0.58 | 0.78 | 1.69 |
| 12-05 14:03 | +15 | ZEC | UP | 0.58 | 0.78 | 1.69 |
| 12-05 14:03 | +10 | ZEC | UP | 0.58 | 0.78 | 1.69 |
| 12-05 14:03 | +5 | ZEC | UP | 0.58 | 0.64 | 0.25 |
| 12-05 14:03 | +10 stop | HYPE | UP | 0.53 | 0.29 | -2.73 |
| 12-05 14:02 | +10 stop | ETH | UP | 0.66 | 0.51 | -1.84 |
| 12-05 14:02 | +20 | ETH | UP | 0.67 | 0.87 | 1.76 |
| 12-05 14:02 | +15 | ETH | UP | 0.68 | 0.87 | 1.66 |
| 12-05 14:02 | +10 | ETH | UP | 0.68 | 0.87 | 1.66 |
| 12-05 14:02 | +5 | ETH | UP | 0.69 | 0.75 | 0.31 |
| 12-05 14:02 | +10 stop | SOL | UP | 0.57 | 0.38 | -2.25 |
| 12-05 14:02 | +10 stop | DOGE | UP | 0.57 | 0.36 | -2.48 |
| 12-05 14:02 | +10 stop | BTC | UP | 0.68 | 0.50 | -2.14 |
| 12-05 14:01 | +10 stop | BNB | UP | 0.69 | 0.47 | -2.53 |
| 12-05 14:01 | +20 | BNB | UP | 0.69 | 0.89 | 1.78 |
| 12-05 14:01 | +15 | BNB | UP | 0.68 | 0.87 | 1.66 |
| 12-05 14:01 | +10 | BNB | UP | 0.68 | 0.87 | 1.66 |
| 12-05 14:01 | +5 | BNB | UP | 0.68 | 0.87 | 1.66 |
| 12-05 14:01 | +5 | BTC | UP | 0.66 | 0.71 | 0.19 |
| 12-05 14:01 | +10 stop | XRP | UP | 0.70 | 0.55 | -1.83 |

# Range-Scalp Bot

*Updated Thu Dec 17 15:24 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 88455 | 77135 | 11320 (229) | 0 | $-23922.27 | -4.3% |
| **+10¢** | 65647 | 52421 | 13226 (284) | 0 | $-22439.54 | -5.4% |
| **+15¢** | 54951 | 40714 | 14237 (361) | 0 | $-20195.52 | -5.9% |
| **+20¢** | 48905 | 33933 | 14972 (442) | 0 | $-18187.03 | -5.9% |
| **+10¢ (15¢ stop)** | 107086 | 106782 | 304 (185) | 0 | $-38942.04 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-17 15:17 | +15 | SOL | DOWN | 0.68 | 0.84 | 1.34 |
| 12-17 15:17 | +10 stop | XRP | DOWN | 0.59 | 0.71 | 0.88 |
| 12-17 15:17 | +10 | XRP | DOWN | 0.60 | 0.71 | 0.78 |
| 12-17 15:17 | +5 | XRP | DOWN | 0.59 | 0.65 | 0.22 |
| 12-17 15:17 | +10 stop | NEAR | DOWN | 0.61 | 0.73 | 0.89 |
| 12-17 15:17 | +20 | NEAR | DOWN | 0.61 | 0.85 | 2.14 |
| 12-17 15:17 | +15 | NEAR | DOWN | 0.61 | 0.77 | 1.30 |
| 12-17 15:17 | +10 | NEAR | DOWN | 0.61 | 0.73 | 0.89 |
| 12-17 15:17 | +5 | NEAR | DOWN | 0.61 | 0.73 | 0.89 |
| 12-17 15:17 | +10 stop | SOL | DOWN | 0.65 | 0.76 | 0.81 |
| 12-17 15:17 | +10 | SOL | DOWN | 0.66 | 0.76 | 0.71 |
| 12-17 15:17 | +5 | SOL | DOWN | 0.66 | 0.71 | 0.19 |
| 12-17 15:17 | +10 stop | DOGE | DOWN | 0.60 | 0.70 | 0.69 |
| 12-17 15:17 | +20 | DOGE | DOWN | 0.60 | 0.84 | 2.14 |
| 12-17 15:17 | +15 | DOGE | DOWN | 0.60 | 0.77 | 1.41 |
| 12-17 15:17 | +10 | DOGE | DOWN | 0.59 | 0.70 | 0.75 |
| 12-17 15:17 | +5 | DOGE | DOWN | 0.59 | 0.70 | 0.75 |
| 12-17 15:16 | +5 | ETH | DOWN | 0.68 | 0.74 | 0.30 |
| 12-17 15:16 | +5 | BNB | DOWN | 0.61 | 0.71 | 0.68 |
| 12-17 15:16 | +10 stop | HYPE | DOWN | 0.67 | 0.77 | 0.71 |
| 12-17 15:16 | +20 | HYPE | DOWN | 0.67 | 0.88 | 1.86 |
| 12-17 15:16 | +15 | HYPE | DOWN | 0.67 | 0.84 | 1.44 |
| 12-17 15:16 | +10 | HYPE | DOWN | 0.67 | 0.77 | 0.71 |
| 12-17 15:16 | +5 | HYPE | DOWN | 0.67 | 0.75 | 0.50 |
| 12-17 15:16 | +10 stop | ZEC | DOWN | 0.67 | 0.80 | 1.02 |
| 12-17 15:16 | +20 | ZEC | DOWN | 0.65 | 0.87 | 1.96 |
| 12-17 15:16 | +15 | ZEC | DOWN | 0.65 | 0.80 | 1.26 |
| 12-17 15:16 | +10 | ZEC | DOWN | 0.65 | 0.76 | 0.85 |
| 12-17 15:16 | +5 | ZEC | DOWN | 0.65 | 0.72 | 0.43 |
| 12-17 15:16 | +10 stop | BNB | DOWN | 0.52 | 0.71 | 1.57 |
| 12-17 15:16 | +20 | BNB | DOWN | 0.51 | 0.71 | 1.67 |
| 12-17 15:16 | +15 | BNB | DOWN | 0.51 | 0.71 | 1.67 |
| 12-17 15:16 | +10 | BNB | DOWN | 0.51 | 0.61 | 0.65 |
| 12-17 15:16 | +5 | BNB | DOWN | 0.51 | 0.58 | 0.34 |
| 12-17 15:16 | +10 stop | SOL | DOWN | 0.47 | 0.57 | 0.64 |
| 12-17 15:16 | +20 | SOL | DOWN | 0.47 | 0.67 | 1.66 |
| 12-17 15:16 | +15 | SOL | DOWN | 0.47 | 0.66 | 1.56 |
| 12-17 15:16 | +10 | SOL | DOWN | 0.47 | 0.57 | 0.64 |
| 12-17 15:16 | +5 | SOL | DOWN | 0.47 | 0.54 | 0.34 |
| 12-17 15:16 | +10 stop | XRP | DOWN | 0.46 | 0.59 | 0.95 |

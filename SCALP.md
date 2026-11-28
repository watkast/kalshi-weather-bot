# Range-Scalp Bot

*Updated Sat Nov 28 13:15 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 74730 | 65215 | 9515 (171) | 1 | $-19942.86 | -4.2% |
| **+10¢** | 55671 | 44557 | 11114 (217) | 1 | $-18561.99 | -5.3% |
| **+15¢** | 46609 | 34641 | 11968 (275) | 1 | $-16614.53 | -5.7% |
| **+20¢** | 41471 | 28869 | 12602 (343) | 1 | $-15021.12 | -5.8% |
| **+10¢ (15¢ stop)** | 90949 | 90729 | 220 (136) | 0 | $-33599.20 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 11-28 13:13 | +10 stop | DOGE | DOWN | 0.50 | 0.64 | 1.05 |
| 11-28 13:13 | +20 | DOGE | DOWN | 0.50 | 1.00 | 4.79 |
| 11-28 13:13 | +15 | DOGE | DOWN | 0.50 | 0.68 | 1.46 |
| 11-28 13:13 | +10 | DOGE | DOWN | 0.53 | 0.64 | 0.75 |
| 11-28 13:13 | +5 | DOGE | DOWN | 0.53 | 0.64 | 0.75 |
| 11-28 13:10 | +10 stop | BNB | UP | 0.55 | 0.77 | 1.89 |
| 11-28 13:08 | +10 stop | HYPE | UP | 0.62 | 0.75 | 0.99 |
| 11-28 13:08 | +10 stop | BTC | UP | 0.57 | 0.69 | 0.87 |
| 11-28 13:08 | +10 stop | ETH | UP | 0.69 | 0.87 | 1.57 |
| 11-28 13:08 | +10 stop | BNB | UP | 0.61 | 0.44 | -2.03 |
| 11-28 13:07 | +10 stop | DOGE | DOWN | 0.64 | 0.75 | 0.79 |
| 11-28 13:07 | +15 | DOGE | DOWN | 0.66 | 0.86 | 1.75 |
| 11-28 13:07 | +10 | DOGE | DOWN | 0.70 | 0.86 | 1.36 |
| 11-28 13:07 | +5 | DOGE | DOWN | 0.70 | 0.75 | 0.21 |
| 11-28 13:07 | +10 stop | ZEC | DOWN | 0.58 | 0.41 | -2.05 |
| 11-28 13:07 | +10 stop | BNB | DOWN | 0.44 | 0.63 | 1.55 |
| 11-28 13:07 | +10 stop | ETH | DOWN | 0.55 | 0.65 | 0.68 |
| 11-28 13:07 | +10 stop | HYPE | DOWN | 0.56 | 0.28 | -3.13 |
| 11-28 13:06 | +5 | ETH | UP | 0.63 | 0.68 | 0.17 |
| 11-28 13:06 | +10 stop | BTC | UP | 0.62 | 0.26 | -3.91 |
| 11-28 13:06 | +15 | BTC | UP | 0.62 | 0.86 | 2.14 |
| 11-28 13:06 | +10 | BTC | UP | 0.62 | 0.76 | 1.10 |
| 11-28 13:06 | +5 | BTC | UP | 0.62 | 0.69 | 0.38 |
| 11-28 13:06 | +10 stop | SOL | DOWN | 0.70 | 0.85 | 1.26 |
| 11-28 13:06 | +20 | SOL | DOWN | 0.70 | 0.92 | 1.95 |
| 11-28 13:06 | +15 | SOL | DOWN | 0.71 | 0.92 | 1.87 |
| 11-28 13:06 | +10 | SOL | DOWN | 0.70 | 0.85 | 1.26 |
| 11-28 13:06 | +10 stop | BNB | UP | 0.58 | 0.31 | -3.03 |
| 11-28 13:06 | +20 | BNB | UP | 0.58 | 0.80 | 1.90 |
| 11-28 13:06 | +15 | BNB | UP | 0.58 | 0.77 | 1.59 |
| 11-28 13:06 | +10 | BNB | UP | 0.58 | 0.77 | 1.59 |
| 11-28 13:06 | +5 | BNB | UP | 0.58 | 0.77 | 1.59 |
| 11-28 13:05 | +10 stop | ZEC | DOWN | 0.52 | 0.65 | 0.96 |
| 11-28 13:05 | +10 | DOGE | DOWN | 0.56 | 0.73 | 1.38 |
| 11-28 13:05 | +10 stop | DOGE | DOWN | 0.65 | 0.75 | 0.70 |
| 11-28 13:05 | +5 | DOGE | DOWN | 0.65 | 0.73 | 0.50 |
| 11-28 13:05 | +10 stop | ETH | UP | 0.59 | 0.44 | -1.87 |
| 11-28 13:05 | +15 | ETH | UP | 0.60 | 0.77 | 1.44 |
| 11-28 13:05 | +10 | ETH | UP | 0.60 | 0.72 | 0.92 |
| 11-28 13:05 | +5 | ETH | UP | 0.60 | 0.67 | 0.37 |

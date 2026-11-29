# Range-Scalp Bot

*Updated Sun Nov 29 21:28 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 75896 | 66187 | 9709 (172) | 0 | $-20628.56 | -4.3% |
| **+10¢** | 56531 | 45205 | 11326 (219) | 0 | $-19187.78 | -5.4% |
| **+15¢** | 47334 | 35141 | 12193 (278) | 0 | $-17197.45 | -5.8% |
| **+20¢** | 42119 | 29292 | 12827 (347) | 0 | $-15504.20 | -5.9% |
| **+10¢ (15¢ stop)** | 92412 | 92188 | 224 (136) | 0 | $-34232.57 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 11-29 21:21 | +10 stop | NEAR | DOWN | 0.67 | 0.79 | 0.94 |
| 11-29 21:21 | +5 | NEAR | DOWN | 0.63 | 0.70 | 0.38 |
| 11-29 21:20 | +10 stop | BTC | DOWN | 0.58 | 0.73 | 1.18 |
| 11-29 21:20 | +10 stop | SOL | DOWN | 0.60 | 0.75 | 1.19 |
| 11-29 21:20 | +10 stop | DOGE | UP | 0.62 | 0.44 | -2.15 |
| 11-29 21:19 | +10 stop | BNB | UP | 0.64 | 0.42 | -2.55 |
| 11-29 21:19 | +10 stop | XRP | DOWN | 0.66 | 0.78 | 0.91 |
| 11-29 21:19 | +10 | XRP | DOWN | 0.65 | 0.78 | 1.01 |
| 11-29 21:19 | +5 | XRP | DOWN | 0.65 | 0.71 | 0.29 |
| 11-29 21:19 | +10 stop | BTC | DOWN | 0.70 | 0.48 | -2.53 |
| 11-29 21:19 | +10 | BTC | DOWN | 0.70 | 0.85 | 1.26 |
| 11-29 21:19 | +5 | BTC | DOWN | 0.70 | 0.85 | 1.26 |
| 11-29 21:19 | +5 | ZEC | DOWN | 0.67 | 0.72 | 0.19 |
| 11-29 21:19 | +10 stop | NEAR | DOWN | 0.58 | 0.70 | 0.87 |
| 11-29 21:18 | +10 stop | ETH | DOWN | 0.54 | 0.73 | 1.58 |
| 11-29 21:17 | +10 stop | BTC | DOWN | 0.59 | 0.75 | 1.29 |
| 11-29 21:17 | +20 | BTC | DOWN | 0.59 | 0.85 | 2.34 |
| 11-29 21:17 | +15 | BTC | DOWN | 0.61 | 0.85 | 2.14 |
| 11-29 21:17 | +10 | BTC | DOWN | 0.61 | 0.75 | 1.09 |
| 11-29 21:17 | +5 | BTC | DOWN | 0.61 | 0.66 | 0.17 |
| 11-29 21:17 | +10 stop | HYPE | DOWN | 0.54 | 0.66 | 0.86 |
| 11-29 21:17 | +20 | HYPE | DOWN | 0.56 | 0.77 | 1.79 |
| 11-29 21:17 | +15 | HYPE | DOWN | 0.56 | 0.77 | 1.79 |
| 11-29 21:17 | +10 | HYPE | DOWN | 0.55 | 0.66 | 0.76 |
| 11-29 21:17 | +5 | HYPE | DOWN | 0.54 | 0.66 | 0.86 |
| 11-29 21:17 | +10 stop | ZEC | DOWN | 0.63 | 0.75 | 0.89 |
| 11-29 21:17 | +20 | ZEC | DOWN | 0.63 | 0.85 | 1.94 |
| 11-29 21:17 | +15 | ZEC | DOWN | 0.61 | 0.82 | 1.82 |
| 11-29 21:17 | +10 | ZEC | DOWN | 0.63 | 0.75 | 0.85 |
| 11-29 21:17 | +5 | ZEC | DOWN | 0.63 | 0.72 | 0.54 |
| 11-29 21:17 | +10 stop | XRP | DOWN | 0.60 | 0.70 | 0.68 |
| 11-29 21:17 | +20 | XRP | DOWN | 0.60 | 0.83 | 2.03 |
| 11-29 21:17 | +15 | XRP | DOWN | 0.60 | 0.78 | 1.50 |
| 11-29 21:17 | +10 | XRP | DOWN | 0.60 | 0.70 | 0.68 |
| 11-29 21:17 | +5 | XRP | DOWN | 0.60 | 0.70 | 0.68 |
| 11-29 21:17 | +5 | ETH | DOWN | 0.54 | 0.62 | 0.45 |
| 11-29 21:16 | +10 stop | BNB | DOWN | 0.63 | 0.44 | -2.25 |
| 11-29 21:16 | +20 | BNB | DOWN | 0.63 | 0.87 | 2.15 |
| 11-29 21:16 | +15 | BNB | DOWN | 0.63 | 0.78 | 1.20 |
| 11-29 21:16 | +10 | BNB | DOWN | 0.62 | 0.78 | 1.25 |

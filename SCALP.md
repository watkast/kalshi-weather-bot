# Range-Scalp Bot

*Updated Sat Dec 19 19:46 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 92033 | 80275 | 11758 (237) | 0 | $-24771.17 | -4.3% |
| **+10¢** | 68240 | 54485 | 13755 (294) | 0 | $-23356.95 | -5.4% |
| **+15¢** | 57126 | 42322 | 14804 (375) | 0 | $-20983.41 | -5.9% |
| **+20¢** | 50830 | 35264 | 15566 (459) | 0 | $-18884.46 | -5.9% |
| **+10¢ (15¢ stop)** | 111279 | 110960 | 319 (192) | 0 | $-40331.05 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-19 19:43 | +10 stop | DOGE | DOWN | 0.66 | 0.51 | -1.84 |
| 12-19 19:42 | +20 | BTC | DOWN | 0.52 | yes | -5.38 |
| 12-19 19:42 | +15 | BTC | DOWN | 0.52 | yes | -5.38 |
| 12-19 19:42 | +10 stop | BTC | DOWN | 0.69 | 0.43 | -2.93 |
| 12-19 19:42 | +10 | BTC | DOWN | 0.69 | yes | -7.05 |
| 12-19 19:42 | +5 | BTC | DOWN | 0.70 | yes | -7.15 |
| 12-19 19:40 | +10 stop | HYPE | DOWN | 0.67 | 0.51 | -1.94 |
| 12-19 19:40 | +20 | HYPE | DOWN | 0.67 | 0.91 | 2.22 |
| 12-19 19:40 | +15 | HYPE | DOWN | 0.67 | 0.85 | 1.55 |
| 12-19 19:40 | +10 | HYPE | DOWN | 0.67 | 0.85 | 1.55 |
| 12-19 19:40 | +5 | HYPE | DOWN | 0.67 | 0.73 | 0.30 |
| 12-19 19:40 | +10 stop | DOGE | UP | 0.40 | 0.19 | -2.38 |
| 12-19 19:39 | +10 stop | BNB | DOWN | 0.52 | 0.65 | 0.96 |
| 12-19 19:39 | +10 stop | SOL | DOWN | 0.54 | 0.39 | -1.85 |
| 12-19 19:39 | +5 | BTC | UP | 0.68 | 0.79 | 0.82 |
| 12-19 19:39 | +10 stop | DOGE | DOWN | 0.55 | 0.37 | -2.15 |
| 12-19 19:39 | +10 stop | ETH | DOWN | 0.61 | 0.22 | -4.20 |
| 12-19 19:37 | +10 stop | BTC | UP | 0.62 | 0.79 | 1.41 |
| 12-19 19:37 | +10 | BTC | UP | 0.62 | 0.79 | 1.41 |
| 12-19 19:37 | +5 | BTC | UP | 0.62 | 0.71 | 0.58 |
| 12-19 19:36 | +5 | BTC | UP | 0.62 | 0.68 | 0.27 |
| 12-19 19:36 | +10 stop | BNB | UP | 0.57 | 0.35 | -2.54 |
| 12-19 19:36 | +15 | BNB | UP | 0.56 | 0.72 | 1.27 |
| 12-19 19:35 | +5 | SOL | UP | 0.68 | no | -6.96 |
| 12-19 19:35 | +10 stop | DOGE | DOWN | 0.55 | 0.65 | 0.66 |
| 12-19 19:34 | +10 stop | XRP | UP | 0.67 | 0.50 | -2.04 |
| 12-19 19:34 | +5 | ETH | DOWN | 0.61 | 0.79 | 1.51 |
| 12-19 19:34 | +10 stop | BNB | DOWN | 0.63 | 0.45 | -2.15 |
| 12-19 19:34 | +10 | BNB | DOWN | 0.63 | 0.76 | 1.00 |
| 12-19 19:34 | +5 | BNB | DOWN | 0.63 | 0.76 | 1.00 |
| 12-19 19:33 | +10 stop | SOL | UP | 0.65 | 0.45 | -2.34 |
| 12-19 19:33 | +10 | SOL | UP | 0.65 | no | -6.66 |
| 12-19 19:33 | +5 | SOL | UP | 0.65 | 0.72 | 0.39 |
| 12-19 19:33 | +5 | ZEC | DOWN | 0.62 | 0.70 | 0.49 |
| 12-19 19:32 | +10 stop | BTC | UP | 0.56 | 0.68 | 0.86 |
| 12-19 19:32 | +10 | BTC | UP | 0.58 | 0.68 | 0.66 |
| 12-19 19:32 | +5 | BTC | UP | 0.58 | 0.65 | 0.36 |
| 12-19 19:32 | +10 stop | ETH | DOWN | 0.62 | 0.46 | -1.95 |
| 12-19 19:32 | +20 | ETH | DOWN | 0.62 | 0.83 | 1.83 |
| 12-19 19:32 | +15 | ETH | DOWN | 0.62 | 0.79 | 1.41 |

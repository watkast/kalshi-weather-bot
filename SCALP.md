# Range-Scalp Bot

*Updated Tue Dec 08 08:45 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 82383 | 71842 | 10541 (195) | 0 | $-22425.18 | -4.3% |
| **+10¢** | 61222 | 48890 | 12332 (243) | 0 | $-21194.16 | -5.5% |
| **+15¢** | 51269 | 38000 | 13269 (307) | 0 | $-19091.85 | -5.9% |
| **+20¢** | 45635 | 31672 | 13963 (382) | 0 | $-17303.62 | -6.0% |
| **+10¢ (15¢ stop)** | 100064 | 99802 | 262 (156) | 0 | $-36970.61 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-08 08:43 | +10 | ETH | UP | 0.66 | 0.79 | 1.02 |
| 12-08 08:43 | +10 stop | ETH | UP | 0.63 | 0.79 | 1.31 |
| 12-08 08:43 | +5 | ETH | UP | 0.64 | 0.79 | 1.21 |
| 12-08 08:42 | +10 stop | BNB | UP | 0.68 | 0.89 | 1.92 |
| 12-08 08:42 | +10 | BNB | UP | 0.68 | 0.89 | 1.92 |
| 12-08 08:42 | +5 | BNB | UP | 0.68 | 0.89 | 1.92 |
| 12-08 08:41 | +5 | BTC | DOWN | 0.70 | 0.76 | 0.32 |
| 12-08 08:41 | +10 stop | XRP | UP | 0.54 | 0.68 | 1.06 |
| 12-08 08:40 | +10 stop | BNB | DOWN | 0.62 | 0.77 | 1.15 |
| 12-08 08:40 | +20 | BNB | DOWN | 0.62 | yes | -6.42 |
| 12-08 08:40 | +15 | BNB | DOWN | 0.62 | yes | -6.42 |
| 12-08 08:40 | +10 | BNB | DOWN | 0.63 | 0.77 | 1.11 |
| 12-08 08:40 | +5 | BNB | DOWN | 0.63 | 0.70 | 0.39 |
| 12-08 08:40 | +10 stop | BTC | DOWN | 0.62 | 0.73 | 0.79 |
| 12-08 08:39 | +5 | BTC | DOWN | 0.59 | 0.69 | 0.68 |
| 12-08 08:39 | +10 stop | XRP | UP | 0.59 | 0.42 | -2.05 |
| 12-08 08:39 | +10 stop | ETH | UP | 0.55 | 0.23 | -3.51 |
| 12-08 08:39 | +20 | ETH | UP | 0.56 | 0.79 | 2.00 |
| 12-08 08:39 | +15 | ETH | UP | 0.56 | 0.79 | 2.00 |
| 12-08 08:39 | +10 | ETH | UP | 0.56 | 0.68 | 0.86 |
| 12-08 08:39 | +5 | ETH | UP | 0.56 | 0.61 | 0.15 |
| 12-08 08:39 | +5 | BTC | UP | 0.58 | 0.67 | 0.56 |
| 12-08 08:39 | +10 stop | DOGE | UP | 0.67 | 0.85 | 1.55 |
| 12-08 08:38 | +10 stop | SOL | UP | 0.53 | 0.38 | -1.85 |
| 12-08 08:37 | +10 stop | BTC | UP | 0.67 | 0.45 | -2.54 |
| 12-08 08:37 | +20 | BTC | UP | 0.66 | 1.00 | 3.20 |
| 12-08 08:37 | +15 | BTC | UP | 0.66 | 1.00 | 3.20 |
| 12-08 08:37 | +10 | BTC | UP | 0.66 | 0.80 | 1.12 |
| 12-08 08:37 | +5 | BTC | UP | 0.66 | 0.75 | 0.60 |
| 12-08 08:35 | +10 stop | SOL | UP | 0.67 | 0.78 | 0.81 |
| 12-08 08:35 | +10 stop | XRP | UP | 0.63 | 0.75 | 0.88 |
| 12-08 08:35 | +5 | ZEC | DOWN | 0.67 | 0.73 | 0.30 |
| 12-08 08:34 | +10 stop | NEAR | UP | 0.60 | 0.73 | 0.99 |
| 12-08 08:34 | +10 stop | DOGE | UP | 0.68 | 0.80 | 0.92 |
| 12-08 08:33 | +10 stop | HYPE | UP | 0.62 | 0.73 | 0.79 |
| 12-08 08:32 | +5 | XRP | DOWN | 0.61 | yes | -6.27 |
| 12-08 08:32 | +10 stop | SOL | DOWN | 0.60 | 0.39 | -2.44 |
| 12-08 08:32 | +20 | SOL | DOWN | 0.60 | yes | -6.17 |
| 12-08 08:32 | +15 | SOL | DOWN | 0.60 | yes | -6.17 |
| 12-08 08:32 | +10 | SOL | DOWN | 0.60 | yes | -6.17 |

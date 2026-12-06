# Range-Scalp Bot

*Updated Sun Dec 06 17:25 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 80816 | 70485 | 10331 (184) | 0 | $-21962.04 | -4.3% |
| **+10¢** | 60084 | 47989 | 12095 (229) | 0 | $-20831.50 | -5.5% |
| **+15¢** | 50340 | 37322 | 13018 (291) | 0 | $-18771.25 | -5.9% |
| **+20¢** | 44801 | 31106 | 13695 (365) | 0 | $-16985.42 | -6.0% |
| **+10¢ (15¢ stop)** | 98176 | 97931 | 245 (146) | 0 | $-36267.85 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-06 17:23 | +10 stop | SOL | DOWN | 0.59 | 0.85 | 2.36 |
| 12-06 17:23 | +20 | SOL | DOWN | 0.58 | 0.85 | 2.44 |
| 12-06 17:23 | +15 | SOL | DOWN | 0.58 | 0.85 | 2.44 |
| 12-06 17:23 | +10 | SOL | DOWN | 0.58 | 0.85 | 2.44 |
| 12-06 17:23 | +5 | SOL | DOWN | 0.58 | 0.85 | 2.44 |
| 12-06 17:19 | +5 | XRP | DOWN | 0.62 | 0.80 | 1.51 |
| 12-06 17:19 | +5 | ETH | DOWN | 0.60 | 0.65 | 0.17 |
| 12-06 17:18 | +5 | XRP | DOWN | 0.63 | 0.69 | 0.28 |
| 12-06 17:18 | +5 | NEAR | DOWN | 0.67 | 0.72 | 0.19 |
| 12-06 17:18 | +10 stop | BTC | DOWN | 0.58 | 0.69 | 0.77 |
| 12-06 17:18 | +5 | BTC | DOWN | 0.57 | 0.66 | 0.56 |
| 12-06 17:18 | +5 | BNB | DOWN | 0.67 | 0.75 | 0.50 |
| 12-06 17:18 | +5 | ETH | DOWN | 0.54 | 0.61 | 0.35 |
| 12-06 17:18 | +10 stop | BTC | DOWN | 0.56 | 0.66 | 0.66 |
| 12-06 17:18 | +20 | BTC | DOWN | 0.57 | 0.80 | 2.00 |
| 12-06 17:18 | +15 | BTC | DOWN | 0.57 | 0.80 | 2.00 |
| 12-06 17:18 | +10 | BTC | DOWN | 0.57 | 0.69 | 0.87 |
| 12-06 17:18 | +5 | BTC | DOWN | 0.57 | 0.66 | 0.56 |
| 12-06 17:17 | +10 stop | BNB | DOWN | 0.67 | 0.78 | 0.81 |
| 12-06 17:17 | +15 | BNB | DOWN | 0.67 | 0.86 | 1.65 |
| 12-06 17:17 | +10 | BNB | DOWN | 0.67 | 0.78 | 0.81 |
| 12-06 17:17 | +5 | BNB | DOWN | 0.67 | 0.72 | 0.19 |
| 12-06 17:17 | +5 | NEAR | DOWN | 0.70 | 0.75 | 0.21 |
| 12-06 17:17 | +10 stop | XRP | DOWN | 0.64 | 0.80 | 1.31 |
| 12-06 17:17 | +10 | XRP | DOWN | 0.64 | 0.80 | 1.31 |
| 12-06 17:17 | +5 | XRP | DOWN | 0.64 | 0.70 | 0.28 |
| 12-06 17:17 | +10 stop | SOL | DOWN | 0.67 | 0.78 | 0.81 |
| 12-06 17:17 | +10 | SOL | DOWN | 0.67 | 0.78 | 0.81 |
| 12-06 17:17 | +5 | SOL | DOWN | 0.67 | 0.73 | 0.30 |
| 12-06 17:17 | +5 | ETH | DOWN | 0.56 | 0.62 | 0.25 |
| 12-06 17:17 | +10 stop | ETH | DOWN | 0.58 | 0.76 | 1.49 |
| 12-06 17:17 | +20 | ETH | DOWN | 0.58 | 0.81 | 2.01 |
| 12-06 17:17 | +15 | ETH | DOWN | 0.58 | 0.76 | 1.49 |
| 12-06 17:17 | +10 | ETH | DOWN | 0.58 | 0.76 | 1.49 |
| 12-06 17:17 | +5 | ETH | DOWN | 0.58 | 0.67 | 0.56 |
| 12-06 17:16 | +10 stop | HYPE | DOWN | 0.58 | 0.70 | 0.87 |
| 12-06 17:16 | +20 | HYPE | DOWN | 0.58 | 0.82 | 2.11 |
| 12-06 17:16 | +15 | HYPE | DOWN | 0.58 | 0.73 | 1.18 |
| 12-06 17:16 | +10 | HYPE | DOWN | 0.58 | 0.70 | 0.87 |
| 12-06 17:16 | +5 | HYPE | DOWN | 0.58 | 0.70 | 0.87 |

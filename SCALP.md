# Range-Scalp Bot

*Updated Wed Dec 16 09:19 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 87271 | 76108 | 11163 (219) | 0 | $-23639.60 | -4.3% |
| **+10¢** | 64790 | 51740 | 13050 (273) | 0 | $-22210.60 | -5.5% |
| **+15¢** | 54225 | 40174 | 14051 (347) | 0 | $-20054.14 | -5.9% |
| **+20¢** | 48264 | 33485 | 14779 (427) | 0 | $-18083.01 | -6.0% |
| **+10¢ (15¢ stop)** | 105723 | 105431 | 292 (177) | 0 | $-38618.69 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-16 09:17 | +5 | ZEC | DOWN | 0.71 | 0.89 | 1.58 |
| 12-16 09:17 | +10 stop | SOL | DOWN | 0.66 | 0.88 | 1.97 |
| 12-16 09:17 | +20 | SOL | DOWN | 0.66 | 0.88 | 1.97 |
| 12-16 09:17 | +15 | SOL | DOWN | 0.66 | 0.88 | 1.97 |
| 12-16 09:17 | +10 | SOL | DOWN | 0.66 | 0.88 | 1.97 |
| 12-16 09:17 | +5 | SOL | DOWN | 0.66 | 0.88 | 1.97 |
| 12-16 09:16 | +5 | HYPE | DOWN | 0.66 | 0.73 | 0.40 |
| 12-16 09:16 | +10 stop | BNB | DOWN | 0.64 | 0.79 | 1.20 |
| 12-16 09:16 | +20 | BNB | DOWN | 0.64 | 0.91 | 2.43 |
| 12-16 09:16 | +15 | BNB | DOWN | 0.64 | 0.79 | 1.21 |
| 12-16 09:16 | +10 | BNB | DOWN | 0.64 | 0.79 | 1.21 |
| 12-16 09:16 | +5 | BNB | DOWN | 0.64 | 0.69 | 0.18 |
| 12-16 09:16 | +10 stop | ETH | DOWN | 0.69 | 0.80 | 0.83 |
| 12-16 09:16 | +20 | ETH | DOWN | 0.68 | 0.92 | 2.14 |
| 12-16 09:16 | +15 | ETH | DOWN | 0.67 | 0.92 | 2.24 |
| 12-16 09:16 | +10 | ETH | DOWN | 0.67 | 0.77 | 0.71 |
| 12-16 09:16 | +5 | ETH | DOWN | 0.67 | 0.73 | 0.30 |
| 12-16 09:16 | +10 stop | HYPE | DOWN | 0.56 | 0.68 | 0.85 |
| 12-16 09:16 | +20 | HYPE | DOWN | 0.56 | 0.85 | 2.62 |
| 12-16 09:16 | +15 | HYPE | DOWN | 0.56 | 0.73 | 1.37 |
| 12-16 09:16 | +10 | HYPE | DOWN | 0.56 | 0.68 | 0.85 |
| 12-16 09:16 | +5 | HYPE | DOWN | 0.56 | 0.61 | 0.19 |
| 12-16 09:16 | +10 stop | DOGE | DOWN | 0.64 | 0.76 | 0.91 |
| 12-16 09:16 | +20 | DOGE | DOWN | 0.64 | 0.91 | 2.45 |
| 12-16 09:16 | +15 | DOGE | DOWN | 0.64 | 0.79 | 1.22 |
| 12-16 09:16 | +10 | DOGE | DOWN | 0.64 | 0.76 | 0.91 |
| 12-16 09:16 | +5 | DOGE | DOWN | 0.64 | 0.71 | 0.39 |
| 12-16 09:16 | +10 stop | BTC | DOWN | 0.68 | 0.78 | 0.71 |
| 12-16 09:16 | +20 | BTC | DOWN | 0.68 | 0.96 | 2.58 |
| 12-16 09:16 | +15 | BTC | DOWN | 0.68 | 0.85 | 1.45 |
| 12-16 09:16 | +10 | BTC | DOWN | 0.68 | 0.78 | 0.71 |
| 12-16 09:16 | +5 | BTC | DOWN | 0.68 | 0.76 | 0.51 |
| 12-16 09:16 | +10 stop | ZEC | DOWN | 0.56 | 0.70 | 1.07 |
| 12-16 09:16 | +20 | ZEC | DOWN | 0.56 | 0.89 | 3.05 |
| 12-16 09:16 | +15 | ZEC | DOWN | 0.56 | 0.89 | 3.05 |
| 12-16 09:16 | +10 | ZEC | DOWN | 0.56 | 0.70 | 1.07 |
| 12-16 09:16 | +5 | ZEC | DOWN | 0.56 | 0.65 | 0.56 |
| 12-16 09:11 | +10 stop | ZEC | DOWN | 0.58 | 0.75 | 1.42 |
| 12-16 09:11 | +20 | ZEC | DOWN | 0.57 | yes | -5.87 |
| 12-16 09:11 | +15 | ZEC | DOWN | 0.57 | 0.75 | 1.43 |

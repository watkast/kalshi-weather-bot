# Range-Scalp Bot

*Updated Sat Dec 05 02:23 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 79280 | 69158 | 10122 (177) | 0 | $-21496.96 | -4.3% |
| **+10¢** | 58949 | 47101 | 11848 (223) | 0 | $-20332.17 | -5.5% |
| **+15¢** | 49376 | 36623 | 12753 (284) | 0 | $-18277.53 | -5.9% |
| **+20¢** | 43939 | 30516 | 13423 (357) | 1 | $-16579.34 | -6.0% |
| **+10¢ (15¢ stop)** | 96384 | 96148 | 236 (139) | 0 | $-35721.09 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-05 02:19 | +10 stop | DOGE | DOWN | 0.58 | 0.68 | 0.66 |
| 12-05 02:19 | +15 | DOGE | DOWN | 0.56 | 0.71 | 1.17 |
| 12-05 02:19 | +10 | DOGE | DOWN | 0.56 | 0.68 | 0.86 |
| 12-05 02:19 | +5 | DOGE | DOWN | 0.56 | 0.62 | 0.25 |
| 12-05 02:18 | +10 stop | BNB | DOWN | 0.64 | 0.75 | 0.81 |
| 12-05 02:18 | +15 | BNB | DOWN | 0.64 | 0.79 | 1.23 |
| 12-05 02:18 | +10 | BNB | DOWN | 0.64 | 0.75 | 0.81 |
| 12-05 02:18 | +5 | BNB | DOWN | 0.63 | 0.75 | 0.89 |
| 12-05 02:17 | +5 | HYPE | DOWN | 0.67 | 0.72 | 0.19 |
| 12-05 02:17 | +10 stop | DOGE | DOWN | 0.60 | 0.75 | 1.19 |
| 12-05 02:17 | +20 | DOGE | DOWN | 0.59 | open |  |
| 12-05 02:17 | +15 | DOGE | DOWN | 0.59 | 0.75 | 1.29 |
| 12-05 02:17 | +10 | DOGE | DOWN | 0.59 | 0.75 | 1.29 |
| 12-05 02:17 | +5 | DOGE | DOWN | 0.59 | 0.65 | 0.27 |
| 12-05 02:17 | +10 stop | HYPE | DOWN | 0.58 | 0.69 | 0.77 |
| 12-05 02:17 | +20 | HYPE | DOWN | 0.58 | 0.78 | 1.69 |
| 12-05 02:17 | +15 | HYPE | DOWN | 0.59 | 0.76 | 1.40 |
| 12-05 02:17 | +10 | HYPE | DOWN | 0.59 | 0.69 | 0.68 |
| 12-05 02:17 | +5 | HYPE | DOWN | 0.59 | 0.65 | 0.27 |
| 12-05 02:16 | +10 stop | ZEC | DOWN | 0.66 | 0.79 | 1.02 |
| 12-05 02:16 | +20 | ZEC | DOWN | 0.66 | 0.89 | 2.07 |
| 12-05 02:16 | +15 | ZEC | DOWN | 0.66 | 0.81 | 1.23 |
| 12-05 02:16 | +10 | ZEC | DOWN | 0.66 | 0.79 | 1.02 |
| 12-05 02:16 | +5 | ZEC | DOWN | 0.66 | 0.75 | 0.60 |
| 12-05 02:16 | +10 stop | ETH | DOWN | 0.65 | 0.80 | 1.22 |
| 12-05 02:16 | +20 | ETH | DOWN | 0.64 | 0.87 | 2.05 |
| 12-05 02:16 | +15 | ETH | DOWN | 0.64 | 0.80 | 1.31 |
| 12-05 02:16 | +10 | ETH | DOWN | 0.64 | 0.80 | 1.31 |
| 12-05 02:16 | +5 | ETH | DOWN | 0.64 | 0.73 | 0.59 |
| 12-05 02:16 | +10 stop | BTC | DOWN | 0.61 | 0.75 | 1.09 |
| 12-05 02:16 | +20 | BTC | DOWN | 0.61 | 0.83 | 1.93 |
| 12-05 02:16 | +15 | BTC | DOWN | 0.61 | 0.77 | 1.30 |
| 12-05 02:16 | +10 | BTC | DOWN | 0.61 | 0.75 | 1.09 |
| 12-05 02:16 | +5 | BTC | DOWN | 0.61 | 0.75 | 1.09 |
| 12-05 02:16 | +10 stop | XRP | DOWN | 0.64 | 0.74 | 0.69 |
| 12-05 02:16 | +20 | XRP | DOWN | 0.64 | 0.87 | 2.05 |
| 12-05 02:16 | +15 | XRP | DOWN | 0.64 | 0.79 | 1.21 |
| 12-05 02:16 | +10 | XRP | DOWN | 0.64 | 0.74 | 0.69 |
| 12-05 02:16 | +5 | XRP | DOWN | 0.64 | 0.74 | 0.69 |
| 12-05 02:16 | +10 stop | BNB | DOWN | 0.52 | 0.70 | 1.47 |

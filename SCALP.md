# Range-Scalp Bot

*Updated Mon Dec 21 20:25 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 95157 | 83007 | 12150 (249) | 0 | $-25521.83 | -4.3% |
| **+10¢** | 70485 | 56269 | 14216 (305) | 0 | $-24174.24 | -5.5% |
| **+15¢** | 58985 | 43696 | 15289 (387) | 1 | $-21648.22 | -5.9% |
| **+20¢** | 52458 | 36382 | 16076 (474) | 3 | $-19500.60 | -5.9% |
| **+10¢ (15¢ stop)** | 114926 | 114598 | 328 (198) | 0 | $-41558.82 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-21 20:25 | +10 stop | SOL | DOWN | 0.68 | 0.81 | 1.03 |
| 12-21 20:23 | +10 stop | ZEC | UP | 0.46 | 0.22 | -2.71 |
| 12-21 20:23 | +5 | ZEC | UP | 0.46 | 0.54 | 0.44 |
| 12-21 20:23 | +10 | ETH | DOWN | 0.61 | 0.79 | 1.51 |
| 12-21 20:23 | +5 | ETH | DOWN | 0.61 | 0.66 | 0.17 |
| 12-21 20:23 | +10 stop | BNB | DOWN | 0.59 | 0.77 | 1.50 |
| 12-21 20:23 | +20 | BNB | DOWN | 0.59 | 0.84 | 2.23 |
| 12-21 20:23 | +15 | BNB | DOWN | 0.59 | 0.77 | 1.50 |
| 12-21 20:23 | +10 | BNB | DOWN | 0.59 | 0.77 | 1.50 |
| 12-21 20:23 | +5 | BNB | DOWN | 0.59 | 0.77 | 1.50 |
| 12-21 20:23 | +10 stop | XRP | DOWN | 0.65 | 0.80 | 1.22 |
| 12-21 20:23 | +20 | XRP | DOWN | 0.65 | open |  |
| 12-21 20:23 | +15 | XRP | DOWN | 0.65 | 0.80 | 1.22 |
| 12-21 20:23 | +10 | XRP | DOWN | 0.65 | 0.80 | 1.22 |
| 12-21 20:23 | +5 | XRP | DOWN | 0.65 | 0.80 | 1.22 |
| 12-21 20:22 | +10 stop | BTC | DOWN | 0.48 | 0.65 | 1.36 |
| 12-21 20:22 | +10 | BTC | DOWN | 0.48 | 0.65 | 1.36 |
| 12-21 20:22 | +5 | BTC | DOWN | 0.48 | 0.57 | 0.54 |
| 12-21 20:22 | +5 | ZEC | DOWN | 0.51 | 0.63 | 0.85 |
| 12-21 20:22 | +10 stop | ETH | DOWN | 0.63 | 0.79 | 1.28 |
| 12-21 20:22 | +20 | ETH | DOWN | 0.63 | 0.88 | 2.21 |
| 12-21 20:22 | +15 | ETH | DOWN | 0.63 | 0.79 | 1.31 |
| 12-21 20:22 | +10 | ETH | DOWN | 0.63 | 0.73 | 0.69 |
| 12-21 20:22 | +5 | ETH | DOWN | 0.63 | 0.73 | 0.69 |
| 12-21 20:22 | +10 stop | SOL | DOWN | 0.57 | 0.42 | -1.86 |
| 12-21 20:22 | +10 | SOL | DOWN | 0.58 | 0.81 | 2.02 |
| 12-21 20:22 | +5 | SOL | DOWN | 0.58 | 0.66 | 0.47 |
| 12-21 20:22 | +10 stop | BTC | DOWN | 0.56 | 0.68 | 0.86 |
| 12-21 20:22 | +20 | BTC | DOWN | 0.56 | 0.76 | 1.69 |
| 12-21 20:22 | +15 | BTC | DOWN | 0.56 | 0.76 | 1.69 |
| 12-21 20:22 | +10 | BTC | DOWN | 0.56 | 0.68 | 0.86 |
| 12-21 20:22 | +5 | BTC | DOWN | 0.56 | 0.68 | 0.86 |
| 12-21 20:20 | +10 stop | ZEC | DOWN | 0.68 | 0.51 | -2.02 |
| 12-21 20:20 | +20 | ZEC | DOWN | 0.68 | open |  |
| 12-21 20:20 | +15 | ZEC | DOWN | 0.68 | open |  |
| 12-21 20:20 | +10 | ZEC | DOWN | 0.68 | 0.79 | 0.84 |
| 12-21 20:20 | +5 | ZEC | DOWN | 0.68 | 0.74 | 0.32 |
| 12-21 20:17 | +5 | ETH | DOWN | 0.67 | 0.76 | 0.62 |
| 12-21 20:17 | +10 stop | ETH | DOWN | 0.58 | 0.76 | 1.49 |
| 12-21 20:17 | +20 | ETH | DOWN | 0.58 | 0.78 | 1.69 |

# Range-Scalp Bot

*Updated Sun Dec 27 12:27 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 103152 | 90031 | 13121 (270) | 2 | $-27410.88 | -4.2% |
| **+10¢** | 76239 | 60852 | 15387 (329) | 2 | $-26212.28 | -5.5% |
| **+15¢** | 63767 | 47235 | 16532 (413) | 2 | $-23408.01 | -5.9% |
| **+20¢** | 56731 | 39330 | 17401 (513) | 2 | $-21096.53 | -5.9% |
| **+10¢ (15¢ stop)** | 124100 | 123734 | 366 (219) | 0 | $-44115.63 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-27 12:18 | +10 stop | NEAR | DOWN | 0.67 | 0.79 | 0.92 |
| 12-27 12:17 | +10 | DOGE | DOWN | 0.70 | 0.80 | 0.73 |
| 12-27 12:17 | +5 | BNB | DOWN | 0.64 | 0.76 | 0.90 |
| 12-27 12:17 | +5 | DOGE | DOWN | 0.69 | 0.78 | 0.62 |
| 12-27 12:17 | +10 stop | ZEC | DOWN | 0.66 | 0.80 | 1.12 |
| 12-27 12:17 | +20 | ZEC | DOWN | 0.66 | 0.88 | 1.96 |
| 12-27 12:17 | +15 | ZEC | DOWN | 0.66 | 0.85 | 1.65 |
| 12-27 12:17 | +10 | ZEC | DOWN | 0.66 | 0.80 | 1.12 |
| 12-27 12:17 | +5 | ZEC | DOWN | 0.66 | 0.73 | 0.40 |
| 12-27 12:17 | +10 stop | HYPE | DOWN | 0.58 | 0.71 | 0.97 |
| 12-27 12:17 | +20 | HYPE | DOWN | 0.58 | 0.89 | 2.85 |
| 12-27 12:17 | +15 | HYPE | DOWN | 0.58 | 0.73 | 1.18 |
| 12-27 12:17 | +10 | HYPE | DOWN | 0.58 | 0.71 | 0.97 |
| 12-27 12:17 | +5 | HYPE | DOWN | 0.58 | 0.65 | 0.36 |
| 12-27 12:16 | +10 stop | DOGE | DOWN | 0.59 | 0.69 | 0.68 |
| 12-27 12:16 | +20 | DOGE | DOWN | 0.58 | 0.78 | 1.69 |
| 12-27 12:16 | +15 | DOGE | DOWN | 0.58 | 0.78 | 1.69 |
| 12-27 12:16 | +10 | DOGE | DOWN | 0.58 | 0.68 | 0.66 |
| 12-27 12:16 | +5 | DOGE | DOWN | 0.58 | 0.63 | 0.15 |
| 12-27 12:16 | +10 stop | ETH | DOWN | 0.61 | 0.75 | 1.09 |
| 12-27 12:16 | +20 | ETH | DOWN | 0.61 | 0.83 | 1.93 |
| 12-27 12:16 | +15 | ETH | DOWN | 0.61 | 0.80 | 1.61 |
| 12-27 12:16 | +10 | ETH | DOWN | 0.61 | 0.75 | 1.09 |
| 12-27 12:16 | +5 | ETH | DOWN | 0.61 | 0.75 | 1.09 |
| 12-27 12:16 | +10 stop | BTC | DOWN | 0.59 | 0.69 | 0.68 |
| 12-27 12:16 | +20 | BTC | DOWN | 0.59 | 0.79 | 1.71 |
| 12-27 12:16 | +15 | BTC | DOWN | 0.59 | 0.77 | 1.50 |
| 12-27 12:16 | +10 | BTC | DOWN | 0.59 | 0.69 | 0.68 |
| 12-27 12:16 | +5 | BTC | DOWN | 0.62 | 0.69 | 0.38 |
| 12-27 12:16 | +10 stop | SOL | DOWN | 0.69 | 0.80 | 0.83 |
| 12-27 12:16 | +20 | SOL | DOWN | 0.69 | 0.95 | 2.44 |
| 12-27 12:16 | +15 | SOL | DOWN | 0.69 | 0.85 | 1.36 |
| 12-27 12:16 | +10 | SOL | DOWN | 0.69 | 0.80 | 0.83 |
| 12-27 12:16 | +5 | SOL | DOWN | 0.69 | 0.80 | 0.83 |
| 12-27 12:16 | +10 stop | BNB | DOWN | 0.53 | 0.66 | 0.96 |
| 12-27 12:16 | +20 | BNB | DOWN | 0.53 | 0.76 | 1.99 |
| 12-27 12:16 | +15 | BNB | DOWN | 0.53 | 0.76 | 1.99 |
| 12-27 12:16 | +10 | BNB | DOWN | 0.53 | 0.66 | 0.96 |
| 12-27 12:16 | +5 | BNB | DOWN | 0.54 | 0.60 | 0.25 |
| 12-27 12:16 | +10 stop | NEAR | UP | 0.71 | 0.53 | -2.13 |

# Range-Scalp Bot

*Updated Sun Dec 27 22:40 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 103878 | 90663 | 13215 (270) | 0 | $-27663.52 | -4.2% |
| **+10¢** | 76772 | 61277 | 15495 (329) | 0 | $-26431.78 | -5.5% |
| **+15¢** | 64206 | 47559 | 16647 (413) | 0 | $-23590.99 | -5.9% |
| **+20¢** | 57128 | 39611 | 17517 (513) | 0 | $-21235.08 | -5.9% |
| **+10¢ (15¢ stop)** | 124963 | 124596 | 367 (219) | 0 | $-44350.01 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-27 22:33 | +10 stop | HYPE | DOWN | 0.60 | 0.75 | 1.19 |
| 12-27 22:33 | +10 stop | ZEC | DOWN | 0.65 | 0.77 | 0.91 |
| 12-27 22:33 | +20 | ZEC | DOWN | 0.65 | 0.89 | 2.17 |
| 12-27 22:33 | +15 | ZEC | DOWN | 0.65 | 0.80 | 1.22 |
| 12-27 22:33 | +10 | ZEC | DOWN | 0.65 | 0.77 | 0.91 |
| 12-27 22:33 | +5 | ZEC | DOWN | 0.65 | 0.77 | 0.91 |
| 12-27 22:32 | +10 stop | HYPE | UP | 0.39 | 0.54 | 1.15 |
| 12-27 22:32 | +5 | SOL | DOWN | 0.56 | 0.70 | 1.07 |
| 12-27 22:32 | +10 stop | BTC | DOWN | 0.55 | 0.65 | 0.66 |
| 12-27 22:32 | +10 stop | BNB | DOWN | 0.64 | 0.84 | 1.73 |
| 12-27 22:32 | +20 | BNB | DOWN | 0.64 | 0.84 | 1.73 |
| 12-27 22:32 | +15 | BNB | DOWN | 0.64 | 0.84 | 1.73 |
| 12-27 22:32 | +10 | BNB | DOWN | 0.64 | 0.84 | 1.73 |
| 12-27 22:32 | +5 | BNB | DOWN | 0.64 | 0.84 | 1.73 |
| 12-27 22:32 | +5 | NEAR | DOWN | 0.65 | 0.78 | 1.01 |
| 12-27 22:32 | +5 | SOL | DOWN | 0.56 | 0.61 | 0.15 |
| 12-27 22:31 | +10 stop | DOGE | DOWN | 0.66 | 0.51 | -1.84 |
| 12-27 22:31 | +20 | DOGE | DOWN | 0.66 | 0.92 | 2.36 |
| 12-27 22:31 | +15 | DOGE | DOWN | 0.66 | 0.81 | 1.23 |
| 12-27 22:31 | +10 | DOGE | DOWN | 0.66 | 0.79 | 1.02 |
| 12-27 22:31 | +5 | DOGE | DOWN | 0.66 | 0.73 | 0.40 |
| 12-27 22:31 | +10 stop | ETH | DOWN | 0.62 | 0.46 | -1.95 |
| 12-27 22:31 | +20 | ETH | DOWN | 0.62 | 0.82 | 1.72 |
| 12-27 22:30 | +10 stop | BTC | DOWN | 0.64 | 0.49 | -1.85 |
| 12-27 22:30 | +20 | BTC | DOWN | 0.68 | 0.89 | 1.87 |
| 12-27 22:30 | +15 | BTC | DOWN | 0.68 | 0.89 | 1.87 |
| 12-27 22:30 | +10 | BTC | DOWN | 0.68 | 0.79 | 0.82 |
| 12-27 22:30 | +5 | BTC | DOWN | 0.68 | 0.79 | 0.82 |
| 12-27 22:30 | +15 | ETH | DOWN | 0.69 | 0.92 | 2.08 |
| 12-27 22:30 | +10 | ETH | DOWN | 0.67 | 0.77 | 0.71 |
| 12-27 22:30 | +5 | ETH | DOWN | 0.67 | 0.77 | 0.71 |
| 12-27 22:30 | +10 stop | HYPE | DOWN | 0.69 | 0.52 | -2.03 |
| 12-27 22:30 | +20 | HYPE | DOWN | 0.69 | 0.90 | 1.89 |
| 12-27 22:30 | +15 | HYPE | DOWN | 0.69 | 0.84 | 1.25 |
| 12-27 22:30 | +10 | HYPE | DOWN | 0.69 | 0.79 | 0.73 |
| 12-27 22:30 | +5 | HYPE | DOWN | 0.69 | 0.75 | 0.31 |
| 12-27 22:30 | +10 stop | NEAR | DOWN | 0.66 | 0.78 | 0.91 |
| 12-27 22:30 | +20 | NEAR | DOWN | 0.66 | 0.86 | 1.75 |
| 12-27 22:30 | +15 | NEAR | DOWN | 0.66 | 0.81 | 1.23 |
| 12-27 22:30 | +10 | NEAR | DOWN | 0.65 | 0.78 | 1.01 |

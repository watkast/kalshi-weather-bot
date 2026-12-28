# Range-Scalp Bot

*Updated Mon Dec 28 02:45 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 104100 | 90848 | 13252 (270) | 0 | $-27790.21 | -4.2% |
| **+10¢** | 76941 | 61403 | 15538 (329) | 0 | $-26558.37 | -5.5% |
| **+15¢** | 64358 | 47668 | 16690 (413) | 0 | $-23686.50 | -5.9% |
| **+20¢** | 57270 | 39709 | 17561 (513) | 0 | $-21305.81 | -5.9% |
| **+10¢ (15¢ stop)** | 125249 | 124882 | 367 (219) | 0 | $-44425.92 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-28 02:40 | +10 stop | ZEC | DOWN | 0.50 | 0.60 | 0.65 |
| 12-28 02:40 | +10 | ZEC | DOWN | 0.50 | 0.60 | 0.65 |
| 12-28 02:40 | +5 | ZEC | DOWN | 0.50 | 0.60 | 0.65 |
| 12-28 02:35 | +10 stop | ZEC | DOWN | 0.68 | 0.80 | 0.92 |
| 12-28 02:34 | +5 | NEAR | DOWN | 0.69 | 0.76 | 0.42 |
| 12-28 02:31 | +5 | HYPE | DOWN | 0.69 | 0.77 | 0.52 |
| 12-28 02:31 | +10 stop | NEAR | DOWN | 0.71 | 0.83 | 0.95 |
| 12-28 02:31 | +20 | NEAR | DOWN | 0.71 | 0.91 | 1.82 |
| 12-28 02:31 | +15 | NEAR | DOWN | 0.71 | 0.86 | 1.26 |
| 12-28 02:31 | +10 | NEAR | DOWN | 0.70 | 0.83 | 1.05 |
| 12-28 02:31 | +5 | NEAR | DOWN | 0.70 | 0.76 | 0.32 |
| 12-28 02:31 | +10 stop | ZEC | DOWN | 0.69 | 0.54 | -1.83 |
| 12-28 02:31 | +20 | ZEC | DOWN | 0.69 | 0.94 | 2.36 |
| 12-28 02:31 | +15 | ZEC | DOWN | 0.69 | 0.94 | 2.36 |
| 12-28 02:31 | +10 | ZEC | DOWN | 0.69 | 0.80 | 0.83 |
| 12-28 02:31 | +5 | ZEC | DOWN | 0.69 | 0.74 | 0.21 |
| 12-28 02:30 | +10 stop | BNB | DOWN | 0.54 | 0.69 | 1.17 |
| 12-28 02:30 | +20 | BNB | DOWN | 0.54 | 0.74 | 1.68 |
| 12-28 02:30 | +15 | BNB | DOWN | 0.57 | 0.73 | 1.28 |
| 12-28 02:30 | +10 | BNB | DOWN | 0.59 | 0.69 | 0.68 |
| 12-28 02:30 | +5 | BNB | DOWN | 0.59 | 0.69 | 0.68 |
| 12-28 02:30 | +10 stop | BTC | DOWN | 0.60 | 0.70 | 0.68 |
| 12-28 02:30 | +20 | BTC | DOWN | 0.60 | 0.81 | 1.82 |
| 12-28 02:30 | +15 | BTC | DOWN | 0.60 | 0.77 | 1.40 |
| 12-28 02:30 | +10 | BTC | DOWN | 0.60 | 0.70 | 0.68 |
| 12-28 02:30 | +5 | BTC | DOWN | 0.60 | 0.67 | 0.37 |
| 12-28 02:30 | +10 stop | ETH | DOWN | 0.60 | 0.74 | 1.09 |
| 12-28 02:30 | +20 | ETH | DOWN | 0.60 | 0.84 | 2.13 |
| 12-28 02:30 | +15 | ETH | DOWN | 0.60 | 0.76 | 1.30 |
| 12-28 02:30 | +10 | ETH | DOWN | 0.60 | 0.74 | 1.09 |
| 12-28 02:30 | +5 | ETH | DOWN | 0.60 | 0.67 | 0.37 |
| 12-28 02:30 | +10 stop | HYPE | DOWN | 0.60 | 0.71 | 0.78 |
| 12-28 02:30 | +20 | HYPE | DOWN | 0.60 | 0.81 | 1.82 |
| 12-28 02:30 | +15 | HYPE | DOWN | 0.60 | 0.77 | 1.40 |
| 12-28 02:30 | +10 | HYPE | DOWN | 0.60 | 0.71 | 0.78 |
| 12-28 02:30 | +5 | HYPE | DOWN | 0.60 | 0.69 | 0.58 |
| 12-28 02:30 | +10 stop | SOL | DOWN | 0.62 | 0.72 | 0.68 |
| 12-28 02:30 | +20 | SOL | DOWN | 0.62 | 0.82 | 1.72 |
| 12-28 02:30 | +15 | SOL | DOWN | 0.62 | 0.78 | 1.30 |
| 12-28 02:30 | +10 | SOL | DOWN | 0.62 | 0.72 | 0.68 |

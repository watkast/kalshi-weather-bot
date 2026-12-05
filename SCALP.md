# Range-Scalp Bot

*Updated Sat Dec 05 15:42 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 79531 | 69367 | 10164 (183) | 0 | $-21598.84 | -4.3% |
| **+10¢** | 59135 | 47237 | 11898 (229) | 0 | $-20446.47 | -5.5% |
| **+15¢** | 49530 | 36724 | 12806 (290) | 0 | $-18396.41 | -5.9% |
| **+20¢** | 44090 | 30613 | 13477 (364) | 0 | $-16658.08 | -6.0% |
| **+10¢ (15¢ stop)** | 96646 | 96404 | 242 (145) | 0 | $-35741.63 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-05 15:32 | +10 stop | NEAR | DOWN | 0.71 | 0.83 | 0.95 |
| 12-05 15:32 | +20 | NEAR | DOWN | 0.71 | 0.92 | 1.90 |
| 12-05 15:32 | +15 | NEAR | DOWN | 0.71 | 0.88 | 1.47 |
| 12-05 15:32 | +10 | NEAR | DOWN | 0.71 | 0.83 | 0.95 |
| 12-05 15:32 | +5 | NEAR | DOWN | 0.71 | 0.76 | 0.22 |
| 12-05 15:32 | +10 stop | ZEC | DOWN | 0.69 | 0.80 | 0.83 |
| 12-05 15:32 | +10 | ZEC | DOWN | 0.69 | 0.80 | 0.83 |
| 12-05 15:32 | +5 | ZEC | DOWN | 0.68 | 0.76 | 0.51 |
| 12-05 15:31 | +10 stop | HYPE | DOWN | 0.60 | 0.76 | 1.30 |
| 12-05 15:31 | +20 | HYPE | DOWN | 0.60 | 0.81 | 1.79 |
| 12-05 15:31 | +15 | HYPE | DOWN | 0.61 | 0.80 | 1.58 |
| 12-05 15:31 | +10 | HYPE | DOWN | 0.61 | 0.76 | 1.17 |
| 12-05 15:31 | +5 | HYPE | DOWN | 0.61 | 0.67 | 0.24 |
| 12-05 15:31 | +10 stop | BTC | DOWN | 0.64 | 0.79 | 1.21 |
| 12-05 15:31 | +20 | BTC | DOWN | 0.64 | 0.89 | 2.26 |
| 12-05 15:31 | +15 | BTC | DOWN | 0.64 | 0.79 | 1.21 |
| 12-05 15:31 | +10 | BTC | DOWN | 0.63 | 0.79 | 1.31 |
| 12-05 15:31 | +5 | BTC | DOWN | 0.63 | 0.79 | 1.31 |
| 12-05 15:31 | +5 | XRP | DOWN | 0.65 | 0.74 | 0.60 |
| 12-05 15:30 | +10 stop | ZEC | DOWN | 0.61 | 0.71 | 0.68 |
| 12-05 15:30 | +20 | ZEC | DOWN | 0.61 | 0.83 | 1.93 |
| 12-05 15:30 | +15 | ZEC | DOWN | 0.60 | 0.76 | 1.30 |
| 12-05 15:30 | +10 | ZEC | DOWN | 0.59 | 0.71 | 0.88 |
| 12-05 15:30 | +5 | ZEC | DOWN | 0.59 | 0.71 | 0.88 |
| 12-05 15:30 | +10 stop | XRP | DOWN | 0.59 | 0.69 | 0.68 |
| 12-05 15:30 | +20 | XRP | DOWN | 0.59 | 0.82 | 2.02 |
| 12-05 15:30 | +15 | XRP | DOWN | 0.59 | 0.74 | 1.19 |
| 12-05 15:30 | +10 | XRP | DOWN | 0.59 | 0.69 | 0.68 |
| 12-05 15:30 | +5 | XRP | DOWN | 0.59 | 0.65 | 0.27 |
| 12-05 15:30 | +10 stop | DOGE | DOWN | 0.64 | 0.75 | 0.79 |
| 12-05 15:30 | +20 | DOGE | DOWN | 0.64 | 0.84 | 1.73 |
| 12-05 15:30 | +15 | DOGE | DOWN | 0.64 | 0.84 | 1.73 |
| 12-05 15:30 | +10 | DOGE | DOWN | 0.64 | 0.75 | 0.79 |
| 12-05 15:30 | +5 | DOGE | DOWN | 0.64 | 0.71 | 0.38 |
| 12-05 15:30 | +10 stop | ETH | DOWN | 0.64 | 0.74 | 0.69 |
| 12-05 15:30 | +20 | ETH | DOWN | 0.63 | 0.84 | 1.83 |
| 12-05 15:30 | +15 | ETH | DOWN | 0.63 | 0.80 | 1.41 |
| 12-05 15:30 | +10 | ETH | DOWN | 0.63 | 0.74 | 0.79 |
| 12-05 15:30 | +5 | ETH | DOWN | 0.63 | 0.68 | 0.17 |
| 12-05 15:19 | +10 stop | ZEC | UP | 0.68 | 0.53 | -1.84 |

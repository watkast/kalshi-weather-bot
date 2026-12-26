# Range-Scalp Bot

*Updated Sat Dec 26 04:29 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 101057 | 88191 | 12866 (263) | 0 | $-26922.98 | -4.2% |
| **+10¢** | 74730 | 59653 | 15077 (321) | 0 | $-25673.06 | -5.5% |
| **+15¢** | 62520 | 46317 | 16203 (405) | 0 | $-22930.55 | -5.8% |
| **+20¢** | 55608 | 38549 | 17059 (504) | 0 | $-20705.39 | -5.9% |
| **+10¢ (15¢ stop)** | 121651 | 121291 | 360 (214) | 0 | $-43383.15 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-26 04:21 | +10 stop | HYPE | DOWN | 0.69 | 0.79 | 0.73 |
| 12-26 04:20 | +5 | SOL | DOWN | 0.71 | 0.83 | 0.95 |
| 12-26 04:20 | +10 stop | ETH | DOWN | 0.69 | 0.84 | 1.25 |
| 12-26 04:20 | +15 | ETH | DOWN | 0.69 | 0.84 | 1.25 |
| 12-26 04:20 | +10 | ETH | DOWN | 0.69 | 0.84 | 1.25 |
| 12-26 04:20 | +5 | ETH | DOWN | 0.69 | 0.76 | 0.42 |
| 12-26 04:19 | +10 stop | HYPE | DOWN | 0.55 | 0.68 | 0.96 |
| 12-26 04:19 | +5 | SOL | DOWN | 0.58 | 0.67 | 0.56 |
| 12-26 04:19 | +5 | BNB | DOWN | 0.65 | 0.71 | 0.29 |
| 12-26 04:18 | +10 stop | HYPE | DOWN | 0.50 | 0.63 | 0.95 |
| 12-26 04:18 | +10 stop | ZEC | DOWN | 0.69 | 0.84 | 1.26 |
| 12-26 04:18 | +10 | ZEC | DOWN | 0.69 | 0.84 | 1.26 |
| 12-26 04:18 | +5 | ZEC | DOWN | 0.69 | 0.84 | 1.26 |
| 12-26 04:18 | +5 | BNB | DOWN | 0.56 | 0.68 | 0.86 |
| 12-26 04:18 | +5 | BTC | DOWN | 0.63 | 0.79 | 1.31 |
| 12-26 04:18 | +10 stop | NEAR | DOWN | 0.64 | 0.76 | 0.90 |
| 12-26 04:18 | +10 | NEAR | DOWN | 0.64 | 0.76 | 0.90 |
| 12-26 04:18 | +5 | NEAR | DOWN | 0.64 | 0.76 | 0.90 |
| 12-26 04:18 | +10 stop | SOL | DOWN | 0.59 | 0.83 | 2.13 |
| 12-26 04:18 | +10 | SOL | DOWN | 0.59 | 0.83 | 2.13 |
| 12-26 04:18 | +5 | SOL | DOWN | 0.60 | 0.65 | 0.17 |
| 12-26 04:17 | +10 stop | ETH | DOWN | 0.62 | 0.76 | 1.10 |
| 12-26 04:17 | +10 | ETH | DOWN | 0.62 | 0.76 | 1.10 |
| 12-26 04:17 | +15 | HYPE | DOWN | 0.57 | 0.74 | 1.38 |
| 12-26 04:17 | +5 | BNB | DOWN | 0.61 | 0.67 | 0.27 |
| 12-26 04:17 | +10 stop | XRP | DOWN | 0.61 | 0.73 | 0.89 |
| 12-26 04:17 | +10 | XRP | DOWN | 0.61 | 0.73 | 0.89 |
| 12-26 04:17 | +5 | ETH | DOWN | 0.71 | 0.76 | 0.22 |
| 12-26 04:17 | +10 stop | HYPE | DOWN | 0.71 | 0.56 | -1.83 |
| 12-26 04:17 | +10 | HYPE | DOWN | 0.71 | 0.84 | 1.05 |
| 12-26 04:17 | +5 | XRP | DOWN | 0.68 | 0.73 | 0.20 |
| 12-26 04:16 | +5 | HYPE | DOWN | 0.69 | 0.74 | 0.21 |
| 12-26 04:16 | +10 stop | ZEC | DOWN | 0.63 | 0.76 | 1.00 |
| 12-26 04:16 | +20 | ZEC | DOWN | 0.63 | 0.84 | 1.83 |
| 12-26 04:16 | +15 | ZEC | DOWN | 0.62 | 0.84 | 1.93 |
| 12-26 04:16 | +10 | ZEC | DOWN | 0.62 | 0.76 | 1.10 |
| 12-26 04:16 | +5 | ZEC | DOWN | 0.62 | 0.67 | 0.17 |
| 12-26 04:15 | +10 stop | ETH | DOWN | 0.57 | 0.67 | 0.66 |
| 12-26 04:15 | +20 | ETH | DOWN | 0.57 | 0.84 | 2.42 |
| 12-26 04:15 | +15 | ETH | DOWN | 0.57 | 0.76 | 1.59 |

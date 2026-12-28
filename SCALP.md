# Range-Scalp Bot

*Updated Mon Dec 28 10:45 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 104658 | 91338 | 13320 (271) | 0 | $-27910.96 | -4.2% |
| **+10¢** | 77363 | 61750 | 15613 (331) | 0 | $-26640.61 | -5.5% |
| **+15¢** | 64704 | 47925 | 16779 (415) | 0 | $-23809.52 | -5.9% |
| **+20¢** | 57589 | 39934 | 17655 (515) | 0 | $-21404.33 | -5.9% |
| **+10¢ (15¢ stop)** | 125905 | 125538 | 367 (219) | 0 | $-44546.37 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-28 10:33 | +5 | XRP | DOWN | 0.68 | 0.77 | 0.61 |
| 12-28 10:33 | +5 | BTC | DOWN | 0.68 | 0.85 | 1.45 |
| 12-28 10:32 | +10 stop | BTC | DOWN | 0.67 | 0.85 | 1.55 |
| 12-28 10:32 | +5 | ETH | DOWN | 0.70 | 0.83 | 1.05 |
| 12-28 10:32 | +10 stop | DOGE | DOWN | 0.66 | 0.79 | 1.02 |
| 12-28 10:32 | +20 | DOGE | DOWN | 0.66 | 0.89 | 2.07 |
| 12-28 10:31 | +10 stop | HYPE | DOWN | 0.64 | 0.80 | 1.31 |
| 12-28 10:31 | +20 | HYPE | DOWN | 0.64 | 0.84 | 1.73 |
| 12-28 10:31 | +15 | HYPE | DOWN | 0.64 | 0.80 | 1.31 |
| 12-28 10:31 | +10 | HYPE | DOWN | 0.64 | 0.80 | 1.31 |
| 12-28 10:31 | +5 | HYPE | DOWN | 0.64 | 0.70 | 0.28 |
| 12-28 10:31 | +10 stop | SOL | DOWN | 0.65 | 0.50 | -1.84 |
| 12-28 10:31 | +20 | SOL | DOWN | 0.65 | 0.86 | 1.85 |
| 12-28 10:31 | +15 | SOL | DOWN | 0.65 | 0.86 | 1.85 |
| 12-28 10:31 | +10 | SOL | DOWN | 0.65 | 0.75 | 0.70 |
| 12-28 10:31 | +5 | SOL | DOWN | 0.65 | 0.70 | 0.19 |
| 12-28 10:31 | +15 | DOGE | DOWN | 0.71 | 0.89 | 1.58 |
| 12-28 10:31 | +10 | DOGE | DOWN | 0.71 | 0.85 | 1.16 |
| 12-28 10:31 | +5 | DOGE | DOWN | 0.71 | 0.79 | 0.53 |
| 12-28 10:31 | +10 stop | BTC | DOWN | 0.68 | 0.51 | -2.04 |
| 12-28 10:31 | +20 | BTC | DOWN | 0.66 | 0.89 | 2.07 |
| 12-28 10:31 | +15 | BTC | DOWN | 0.64 | 0.85 | 1.84 |
| 12-28 10:31 | +10 | BTC | DOWN | 0.61 | 0.85 | 2.14 |
| 12-28 10:31 | +5 | BTC | DOWN | 0.61 | 0.66 | 0.17 |
| 12-28 10:31 | +10 stop | ETH | DOWN | 0.64 | 0.83 | 1.63 |
| 12-28 10:31 | +20 | ETH | DOWN | 0.64 | 0.84 | 1.73 |
| 12-28 10:31 | +15 | ETH | DOWN | 0.64 | 0.83 | 1.63 |
| 12-28 10:31 | +10 | ETH | DOWN | 0.64 | 0.83 | 1.63 |
| 12-28 10:31 | +5 | ETH | DOWN | 0.64 | 0.70 | 0.28 |
| 12-28 10:31 | +10 stop | NEAR | DOWN | 0.62 | 0.72 | 0.68 |
| 12-28 10:31 | +20 | NEAR | DOWN | 0.62 | 0.86 | 2.14 |
| 12-28 10:31 | +15 | NEAR | DOWN | 0.62 | 0.81 | 1.62 |
| 12-28 10:31 | +10 | NEAR | DOWN | 0.62 | 0.72 | 0.68 |
| 12-28 10:31 | +5 | NEAR | DOWN | 0.62 | 0.69 | 0.38 |
| 12-28 10:31 | +10 stop | XRP | DOWN | 0.61 | 0.77 | 1.30 |
| 12-28 10:31 | +20 | XRP | DOWN | 0.62 | 0.91 | 2.65 |
| 12-28 10:31 | +15 | XRP | DOWN | 0.62 | 0.77 | 1.20 |
| 12-28 10:31 | +10 | XRP | DOWN | 0.62 | 0.77 | 1.20 |
| 12-28 10:31 | +5 | XRP | DOWN | 0.62 | 0.69 | 0.38 |
| 12-28 10:31 | +10 stop | ZEC | DOWN | 0.66 | 0.77 | 0.81 |

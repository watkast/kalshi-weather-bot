# Range-Scalp Bot

*Updated Mon Dec 28 01:55 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 104055 | 90803 | 13252 (270) | 0 | $-27820.96 | -4.3% |
| **+10¢** | 76909 | 61373 | 15536 (329) | 0 | $-26587.98 | -5.5% |
| **+15¢** | 64330 | 47642 | 16688 (413) | 0 | $-23719.92 | -5.9% |
| **+20¢** | 57243 | 39684 | 17559 (513) | 0 | $-21350.60 | -6.0% |
| **+10¢ (15¢ stop)** | 125207 | 124840 | 367 (219) | 0 | $-44433.80 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-28 01:50 | +10 stop | ZEC | DOWN | 0.66 | 0.82 | 1.33 |
| 12-28 01:50 | +20 | ZEC | DOWN | 0.66 | 0.88 | 1.96 |
| 12-28 01:50 | +15 | ZEC | DOWN | 0.66 | 0.82 | 1.33 |
| 12-28 01:50 | +10 | ZEC | DOWN | 0.66 | 0.82 | 1.33 |
| 12-28 01:50 | +5 | ZEC | DOWN | 0.66 | 0.73 | 0.40 |
| 12-28 01:46 | +10 stop | BNB | DOWN | 0.63 | 0.82 | 1.62 |
| 12-28 01:46 | +20 | BNB | DOWN | 0.63 | 0.85 | 1.94 |
| 12-28 01:46 | +15 | BNB | DOWN | 0.64 | 0.82 | 1.52 |
| 12-28 01:46 | +10 | BNB | DOWN | 0.65 | 0.82 | 1.43 |
| 12-28 01:46 | +5 | BNB | DOWN | 0.65 | 0.70 | 0.19 |
| 12-28 01:46 | +10 stop | BTC | DOWN | 0.58 | 0.73 | 1.18 |
| 12-28 01:46 | +20 | BTC | DOWN | 0.58 | 0.83 | 2.22 |
| 12-28 01:46 | +15 | BTC | DOWN | 0.59 | 0.76 | 1.40 |
| 12-28 01:46 | +10 | BTC | DOWN | 0.59 | 0.73 | 1.09 |
| 12-28 01:46 | +5 | BTC | DOWN | 0.59 | 0.73 | 1.09 |
| 12-28 01:46 | +10 stop | DOGE | DOWN | 0.67 | 0.77 | 0.71 |
| 12-28 01:46 | +20 | DOGE | DOWN | 0.67 | 0.88 | 1.86 |
| 12-28 01:46 | +15 | DOGE | DOWN | 0.67 | 0.84 | 1.44 |
| 12-28 01:46 | +10 | DOGE | DOWN | 0.67 | 0.77 | 0.71 |
| 12-28 01:46 | +5 | DOGE | DOWN | 0.67 | 0.77 | 0.71 |
| 12-28 01:46 | +10 stop | ETH | DOWN | 0.67 | 0.80 | 1.02 |
| 12-28 01:46 | +20 | ETH | DOWN | 0.67 | 0.94 | 2.44 |
| 12-28 01:46 | +15 | ETH | DOWN | 0.67 | 0.84 | 1.44 |
| 12-28 01:46 | +10 | ETH | DOWN | 0.67 | 0.80 | 1.02 |
| 12-28 01:46 | +5 | ETH | DOWN | 0.67 | 0.80 | 1.02 |
| 12-28 01:46 | +10 stop | HYPE | DOWN | 0.68 | 0.79 | 0.82 |
| 12-28 01:46 | +20 | HYPE | DOWN | 0.68 | 0.91 | 2.05 |
| 12-28 01:46 | +15 | HYPE | DOWN | 0.69 | 0.85 | 1.40 |
| 12-28 01:46 | +10 | HYPE | DOWN | 0.69 | 0.79 | 0.77 |
| 12-28 01:46 | +5 | HYPE | DOWN | 0.69 | 0.79 | 0.77 |
| 12-28 01:46 | +10 stop | NEAR | DOWN | 0.67 | 0.77 | 0.71 |
| 12-28 01:46 | +20 | NEAR | DOWN | 0.67 | 0.88 | 1.86 |
| 12-28 01:46 | +15 | NEAR | DOWN | 0.67 | 0.82 | 1.23 |
| 12-28 01:46 | +10 | NEAR | DOWN | 0.67 | 0.77 | 0.71 |
| 12-28 01:46 | +5 | NEAR | DOWN | 0.67 | 0.72 | 0.19 |
| 12-28 01:46 | +10 stop | SOL | DOWN | 0.67 | 0.77 | 0.71 |
| 12-28 01:46 | +20 | SOL | DOWN | 0.67 | 0.89 | 1.97 |
| 12-28 01:46 | +15 | SOL | DOWN | 0.67 | 0.83 | 1.34 |
| 12-28 01:46 | +10 | SOL | DOWN | 0.67 | 0.77 | 0.71 |
| 12-28 01:46 | +5 | SOL | DOWN | 0.67 | 0.77 | 0.71 |

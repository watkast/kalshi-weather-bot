# Range-Scalp Bot

*Updated Mon Nov 30 14:16 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 76522 | 66729 | 9793 (172) | 0 | $-20853.59 | -4.3% |
| **+10¢** | 56982 | 45545 | 11437 (219) | 0 | $-19499.80 | -5.4% |
| **+15¢** | 47719 | 35410 | 12309 (279) | 0 | $-17482.09 | -5.8% |
| **+20¢** | 42463 | 29513 | 12950 (348) | 0 | $-15806.21 | -5.9% |
| **+10¢ (15¢ stop)** | 93189 | 92960 | 229 (138) | 0 | $-34582.21 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 11-30 14:12 | +20 | BNB | DOWN | 0.68 | 0.90 | 1.97 |
| 11-30 14:12 | +15 | BNB | DOWN | 0.68 | 0.90 | 1.97 |
| 11-30 14:12 | +10 stop | BNB | DOWN | 0.71 | 0.90 | 1.68 |
| 11-30 14:12 | +10 | BNB | DOWN | 0.68 | 0.90 | 1.97 |
| 11-30 14:12 | +5 | BNB | DOWN | 0.68 | 0.77 | 0.61 |
| 11-30 14:07 | +10 stop | ZEC | DOWN | 0.70 | 0.80 | 0.73 |
| 11-30 14:06 | +5 | BNB | DOWN | 0.69 | 0.75 | 0.31 |
| 11-30 14:06 | +10 stop | HYPE | DOWN | 0.70 | 0.82 | 0.94 |
| 11-30 14:06 | +10 | HYPE | DOWN | 0.70 | 0.82 | 0.94 |
| 11-30 14:06 | +5 | HYPE | DOWN | 0.71 | 0.77 | 0.32 |
| 11-30 14:05 | +10 stop | NEAR | DOWN | 0.67 | 0.79 | 0.92 |
| 11-30 14:04 | +10 stop | ZEC | UP | 0.62 | 0.42 | -2.35 |
| 11-30 14:04 | +10 stop | HYPE | DOWN | 0.55 | 0.66 | 0.76 |
| 11-30 14:04 | +15 | HYPE | DOWN | 0.56 | 0.71 | 1.18 |
| 11-30 14:04 | +10 | HYPE | DOWN | 0.53 | 0.66 | 0.91 |
| 11-30 14:04 | +5 | HYPE | DOWN | 0.53 | 0.66 | 0.91 |
| 11-30 14:04 | +10 stop | ETH | DOWN | 0.68 | 0.83 | 1.24 |
| 11-30 14:04 | +10 | ETH | DOWN | 0.68 | 0.83 | 1.24 |
| 11-30 14:04 | +10 stop | DOGE | DOWN | 0.66 | 0.77 | 0.81 |
| 11-30 14:04 | +10 | DOGE | DOWN | 0.67 | 0.77 | 0.71 |
| 11-30 14:03 | +10 stop | NEAR | DOWN | 0.63 | 0.47 | -1.95 |
| 11-30 14:03 | +10 | NEAR | DOWN | 0.63 | 0.79 | 1.31 |
| 11-30 14:03 | +5 | XRP | DOWN | 0.70 | 0.81 | 0.84 |
| 11-30 14:03 | +10 stop | ZEC | DOWN | 0.62 | 0.41 | -2.44 |
| 11-30 14:03 | +20 | ZEC | DOWN | 0.62 | 0.86 | 2.14 |
| 11-30 14:03 | +15 | ZEC | DOWN | 0.62 | 0.80 | 1.51 |
| 11-30 14:03 | +10 | ZEC | DOWN | 0.62 | 0.76 | 1.10 |
| 11-30 14:03 | +5 | ZEC | DOWN | 0.62 | 0.68 | 0.27 |
| 11-30 14:03 | +10 stop | BNB | DOWN | 0.61 | 0.75 | 1.09 |
| 11-30 14:03 | +20 | BNB | DOWN | 0.61 | 0.82 | 1.82 |
| 11-30 14:03 | +15 | BNB | DOWN | 0.61 | 0.76 | 1.20 |
| 11-30 14:03 | +10 | BNB | DOWN | 0.61 | 0.75 | 1.09 |
| 11-30 14:03 | +5 | BNB | DOWN | 0.61 | 0.67 | 0.27 |
| 11-30 14:03 | +5 | NEAR | DOWN | 0.64 | 0.79 | 1.21 |
| 11-30 14:03 | +5 | DOGE | DOWN | 0.68 | 0.77 | 0.61 |
| 11-30 14:03 | +5 | ETH | DOWN | 0.70 | 0.76 | 0.32 |
| 11-30 14:03 | +10 stop | SOL | DOWN | 0.62 | 0.72 | 0.69 |
| 11-30 14:03 | +20 | SOL | DOWN | 0.61 | 0.81 | 1.72 |
| 11-30 14:03 | +15 | SOL | DOWN | 0.62 | 0.79 | 1.42 |
| 11-30 14:03 | +10 | SOL | DOWN | 0.61 | 0.72 | 0.78 |

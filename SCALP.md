# Range-Scalp Bot

*Updated Wed Dec 30 06:43 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 106623 | 93030 | 13593 (281) | 1 | $-28551.79 | -4.3% |
| **+10¢** | 78827 | 62891 | 15936 (350) | 2 | $-27204.66 | -5.5% |
| **+15¢** | 65919 | 48789 | 17130 (440) | 2 | $-24391.11 | -5.9% |
| **+20¢** | 58664 | 40646 | 18018 (542) | 2 | $-21934.43 | -6.0% |
| **+10¢ (15¢ stop)** | 128260 | 127879 | 381 (229) | 0 | $-45308.39 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-30 06:39 | +10 stop | NEAR | DOWN | 0.59 | 0.78 | 1.60 |
| 12-30 06:34 | +10 | NEAR | DOWN | 0.57 | 0.78 | 1.79 |
| 12-30 06:33 | +10 stop | ZEC | DOWN | 0.61 | 0.73 | 0.89 |
| 12-30 06:33 | +10 stop | ETH | DOWN | 0.71 | 0.81 | 0.74 |
| 12-30 06:33 | +10 stop | SOL | DOWN | 0.70 | 0.86 | 1.36 |
| 12-30 06:33 | +10 | SOL | DOWN | 0.70 | 0.86 | 1.36 |
| 12-30 06:32 | +10 stop | BTC | DOWN | 0.65 | 0.78 | 1.01 |
| 12-30 06:32 | +20 | BTC | DOWN | 0.64 | 0.86 | 1.94 |
| 12-30 06:32 | +15 | BTC | DOWN | 0.64 | 0.82 | 1.52 |
| 12-30 06:32 | +10 | BTC | DOWN | 0.64 | 0.78 | 1.10 |
| 12-30 06:32 | +5 | BTC | DOWN | 0.64 | 0.72 | 0.48 |
| 12-30 06:32 | +5 | ETH | DOWN | 0.62 | 0.69 | 0.38 |
| 12-30 06:32 | +5 | NEAR | DOWN | 0.65 | 0.78 | 0.97 |
| 12-30 06:32 | +10 stop | XRP | DOWN | 0.70 | 0.84 | 1.15 |
| 12-30 06:32 | +10 | XRP | DOWN | 0.70 | 0.84 | 1.15 |
| 12-30 06:32 | +5 | SOL | DOWN | 0.65 | 0.70 | 0.19 |
| 12-30 06:32 | +5 | NEAR | DOWN | 0.61 | 0.66 | 0.17 |
| 12-30 06:32 | +10 stop | BNB | DOWN | 0.67 | 0.81 | 1.13 |
| 12-30 06:32 | +20 | BNB | DOWN | 0.67 | 0.89 | 1.97 |
| 12-30 06:32 | +15 | BNB | DOWN | 0.67 | 0.86 | 1.65 |
| 12-30 06:32 | +10 | BNB | DOWN | 0.67 | 0.81 | 1.13 |
| 12-30 06:32 | +5 | BNB | DOWN | 0.67 | 0.72 | 0.19 |
| 12-30 06:32 | +5 | DOGE | DOWN | 0.64 | 0.71 | 0.38 |
| 12-30 06:32 | +10 stop | HYPE | DOWN | 0.58 | 0.69 | 0.77 |
| 12-30 06:32 | +20 | HYPE | DOWN | 0.58 | 0.81 | 2.01 |
| 12-30 06:32 | +15 | HYPE | DOWN | 0.58 | 0.73 | 1.18 |
| 12-30 06:32 | +10 | HYPE | DOWN | 0.58 | 0.69 | 0.77 |
| 12-30 06:32 | +5 | HYPE | DOWN | 0.58 | 0.64 | 0.25 |
| 12-30 06:32 | +5 | XRP | DOWN | 0.63 | 0.69 | 0.28 |
| 12-30 06:31 | +10 stop | DOGE | DOWN | 0.55 | 0.71 | 1.27 |
| 12-30 06:31 | +20 | DOGE | DOWN | 0.55 | 0.75 | 1.68 |
| 12-30 06:31 | +15 | DOGE | DOWN | 0.55 | 0.71 | 1.27 |
| 12-30 06:31 | +10 | DOGE | DOWN | 0.56 | 0.71 | 1.18 |
| 12-30 06:31 | +5 | DOGE | DOWN | 0.56 | 0.62 | 0.26 |
| 12-30 06:31 | +10 stop | SOL | DOWN | 0.50 | 0.60 | 0.65 |
| 12-30 06:31 | +20 | SOL | DOWN | 0.50 | 0.70 | 1.67 |
| 12-30 06:31 | +15 | SOL | DOWN | 0.50 | 0.70 | 1.67 |
| 12-30 06:31 | +10 | SOL | DOWN | 0.50 | 0.60 | 0.65 |
| 12-30 06:31 | +5 | SOL | DOWN | 0.48 | 0.55 | 0.35 |
| 12-30 06:31 | +10 stop | XRP | DOWN | 0.53 | 0.64 | 0.76 |

# Range-Scalp Bot

*Updated Sun Dec 20 05:27 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 92729 | 80890 | 11839 (241) | 0 | $-24878.32 | -4.3% |
| **+10¢** | 68759 | 54911 | 13848 (298) | 0 | $-23444.47 | -5.4% |
| **+15¢** | 57555 | 42655 | 14900 (381) | 0 | $-20981.29 | -5.8% |
| **+20¢** | 51196 | 35532 | 15664 (465) | 0 | $-18864.57 | -5.9% |
| **+10¢ (15¢ stop)** | 112115 | 111792 | 323 (194) | 0 | $-40552.89 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-20 05:19 | +10 stop | DOGE | DOWN | 0.71 | 0.84 | 1.05 |
| 12-20 05:19 | +10 | DOGE | DOWN | 0.71 | 0.84 | 1.05 |
| 12-20 05:18 | +5 | DOGE | DOWN | 0.62 | 0.67 | 0.17 |
| 12-20 05:18 | +10 stop | BTC | DOWN | 0.64 | 0.79 | 1.21 |
| 12-20 05:18 | +20 | BTC | DOWN | 0.64 | 0.85 | 1.84 |
| 12-20 05:18 | +15 | BTC | DOWN | 0.64 | 0.79 | 1.21 |
| 12-20 05:18 | +10 | BTC | DOWN | 0.65 | 0.79 | 1.12 |
| 12-20 05:18 | +5 | BTC | DOWN | 0.65 | 0.73 | 0.50 |
| 12-20 05:18 | +5 | HYPE | DOWN | 0.66 | 0.76 | 0.71 |
| 12-20 05:17 | +10 stop | DOGE | DOWN | 0.52 | 0.62 | 0.65 |
| 12-20 05:17 | +20 | DOGE | DOWN | 0.52 | 0.73 | 1.78 |
| 12-20 05:17 | +15 | DOGE | DOWN | 0.52 | 0.67 | 1.16 |
| 12-20 05:17 | +10 | DOGE | DOWN | 0.52 | 0.62 | 0.65 |
| 12-20 05:17 | +5 | DOGE | DOWN | 0.52 | 0.60 | 0.45 |
| 12-20 05:17 | +10 stop | HYPE | DOWN | 0.60 | 0.70 | 0.68 |
| 12-20 05:17 | +20 | HYPE | DOWN | 0.60 | 0.84 | 2.13 |
| 12-20 05:17 | +15 | HYPE | DOWN | 0.60 | 0.76 | 1.30 |
| 12-20 05:17 | +10 | HYPE | DOWN | 0.60 | 0.70 | 0.68 |
| 12-20 05:17 | +5 | HYPE | DOWN | 0.60 | 0.65 | 0.17 |
| 12-20 05:16 | +10 stop | NEAR | DOWN | 0.63 | 0.74 | 0.79 |
| 12-20 05:16 | +20 | NEAR | DOWN | 0.62 | 0.82 | 1.72 |
| 12-20 05:16 | +15 | NEAR | DOWN | 0.62 | 0.78 | 1.30 |
| 12-20 05:16 | +10 | NEAR | DOWN | 0.62 | 0.74 | 0.89 |
| 12-20 05:16 | +5 | NEAR | DOWN | 0.62 | 0.71 | 0.58 |
| 12-20 05:16 | +10 stop | ETH | DOWN | 0.64 | 0.79 | 1.21 |
| 12-20 05:16 | +20 | ETH | DOWN | 0.63 | 0.86 | 2.04 |
| 12-20 05:16 | +15 | ETH | DOWN | 0.62 | 0.79 | 1.41 |
| 12-20 05:16 | +10 | ETH | DOWN | 0.62 | 0.79 | 1.41 |
| 12-20 05:16 | +5 | ETH | DOWN | 0.62 | 0.79 | 1.41 |
| 12-20 05:16 | +10 stop | XRP | DOWN | 0.55 | 0.74 | 1.58 |
| 12-20 05:16 | +20 | XRP | DOWN | 0.55 | 0.75 | 1.68 |
| 12-20 05:16 | +15 | XRP | DOWN | 0.55 | 0.74 | 1.58 |
| 12-20 05:16 | +10 | XRP | DOWN | 0.55 | 0.74 | 1.56 |
| 12-20 05:16 | +5 | XRP | DOWN | 0.55 | 0.74 | 1.56 |
| 12-20 05:16 | +10 stop | SOL | DOWN | 0.62 | 0.88 | 2.35 |
| 12-20 05:16 | +20 | SOL | DOWN | 0.62 | 0.88 | 2.35 |
| 12-20 05:16 | +15 | SOL | DOWN | 0.62 | 0.88 | 2.35 |
| 12-20 05:16 | +10 | SOL | DOWN | 0.62 | 0.88 | 2.35 |
| 12-20 05:16 | +5 | SOL | DOWN | 0.62 | 0.88 | 2.35 |
| 12-20 05:15 | +10 stop | ZEC | DOWN | 0.70 | 0.82 | 0.94 |

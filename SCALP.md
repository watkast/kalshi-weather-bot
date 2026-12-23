# Range-Scalp Bot

*Updated Wed Dec 23 16:44 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 97583 | 85127 | 12456 (251) | 4 | $-26268.16 | -4.3% |
| **+10¢** | 72233 | 57653 | 14580 (307) | 3 | $-24930.86 | -5.5% |
| **+15¢** | 60475 | 44796 | 15679 (391) | 2 | $-22303.67 | -5.9% |
| **+20¢** | 53773 | 37283 | 16490 (483) | 4 | $-20093.04 | -6.0% |
| **+10¢ (15¢ stop)** | 117729 | 117387 | 342 (203) | 0 | $-42392.59 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-23 16:43 | +10 stop | SOL | DOWN | 0.63 | 0.78 | 1.20 |
| 12-23 16:43 | +20 | SOL | DOWN | 0.63 | open |  |
| 12-23 16:43 | +15 | SOL | DOWN | 0.63 | 0.78 | 1.20 |
| 12-23 16:43 | +10 | SOL | DOWN | 0.63 | 0.78 | 1.20 |
| 12-23 16:43 | +5 | SOL | DOWN | 0.63 | 0.78 | 1.20 |
| 12-23 16:42 | +15 | NEAR | DOWN | 0.44 | 0.59 | 1.15 |
| 12-23 16:42 | +10 | NEAR | DOWN | 0.44 | 0.68 | 2.06 |
| 12-23 16:41 | +5 | NEAR | DOWN | 0.71 | open |  |
| 12-23 16:41 | +10 stop | NEAR | DOWN | 0.68 | 0.39 | -3.23 |
| 12-23 16:40 | +10 stop | BTC | DOWN | 0.67 | 0.84 | 1.44 |
| 12-23 16:40 | +10 stop | SOL | UP | 0.60 | 0.45 | -1.85 |
| 12-23 16:40 | +10 stop | HYPE | DOWN | 0.71 | 0.82 | 0.84 |
| 12-23 16:39 | +10 stop | DOGE | UP | 0.55 | 0.37 | -2.13 |
| 12-23 16:39 | +5 | DOGE | UP | 0.55 | open |  |
| 12-23 16:39 | +10 | BTC | UP | 0.60 | open |  |
| 12-23 16:39 | +10 | BTC | UP | 0.56 | 0.66 | 0.66 |
| 12-23 16:39 | +10 stop | HYPE | UP | 0.60 | 0.42 | -2.15 |
| 12-23 16:38 | +5 | BTC | UP | 0.69 | open |  |
| 12-23 16:38 | +10 stop | ZEC | DOWN | 0.68 | 0.79 | 0.83 |
| 12-23 16:38 | +20 | ZEC | DOWN | 0.68 | 0.89 | 1.88 |
| 12-23 16:38 | +15 | ZEC | DOWN | 0.68 | 0.84 | 1.35 |
| 12-23 16:38 | +10 | ZEC | DOWN | 0.68 | 0.79 | 0.83 |
| 12-23 16:38 | +5 | ZEC | DOWN | 0.68 | 0.77 | 0.62 |
| 12-23 16:38 | +10 stop | BTC | UP | 0.69 | 0.48 | -2.43 |
| 12-23 16:38 | +10 stop | BNB | DOWN | 0.68 | 0.78 | 0.71 |
| 12-23 16:38 | +20 | BNB | DOWN | 0.68 | 0.91 | 2.08 |
| 12-23 16:38 | +15 | BNB | DOWN | 0.69 | 0.85 | 1.37 |
| 12-23 16:38 | +10 | BNB | DOWN | 0.69 | 0.85 | 1.37 |
| 12-23 16:38 | +5 | BNB | DOWN | 0.69 | 0.74 | 0.22 |
| 12-23 16:37 | +10 stop | HYPE | UP | 0.59 | 0.71 | 0.88 |
| 12-23 16:36 | +10 stop | DOGE | UP | 0.68 | 0.78 | 0.73 |
| 12-23 16:36 | +10 stop | SOL | UP | 0.55 | 0.70 | 1.17 |
| 12-23 16:36 | +5 | ZEC | DOWN | 0.66 | 0.72 | 0.29 |
| 12-23 16:36 | +5 | DOGE | UP | 0.58 | 0.65 | 0.36 |
| 12-23 16:36 | +10 stop | ETH | UP | 0.62 | 0.78 | 1.30 |
| 12-23 16:36 | +5 | ETH | UP | 0.62 | 0.67 | 0.17 |
| 12-23 16:35 | +10 stop | XRP | UP | 0.68 | 0.80 | 0.92 |
| 12-23 16:35 | +5 | ETH | DOWN | 0.47 | 0.54 | 0.34 |
| 12-23 16:35 | +5 | ZEC | DOWN | 0.49 | 0.65 | 1.26 |
| 12-23 16:34 | +5 | ETH | DOWN | 0.59 | 0.66 | 0.37 |

# Range-Scalp Bot

*Updated Thu Dec 17 18:39 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 88714 | 77369 | 11345 (229) | 1 | $-23941.99 | -4.3% |
| **+10¢** | 65818 | 52555 | 13263 (285) | 1 | $-22506.92 | -5.4% |
| **+15¢** | 55094 | 40822 | 14272 (362) | 3 | $-20222.13 | -5.9% |
| **+20¢** | 49034 | 34025 | 15009 (443) | 3 | $-18209.37 | -5.9% |
| **+10¢ (15¢ stop)** | 107407 | 107103 | 304 (185) | 1 | $-39104.49 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-17 18:39 | +10 stop | ETH | UP | 0.64 | open |  |
| 12-17 18:38 | +10 stop | BTC | DOWN | 0.60 | 0.74 | 1.09 |
| 12-17 18:37 | +10 stop | BNB | DOWN | 0.51 | 0.65 | 1.06 |
| 12-17 18:37 | +10 stop | SOL | DOWN | 0.66 | 0.77 | 0.81 |
| 12-17 18:37 | +10 | SOL | DOWN | 0.66 | 0.77 | 0.81 |
| 12-17 18:37 | +5 | SOL | DOWN | 0.66 | 0.71 | 0.19 |
| 12-17 18:34 | +10 stop | XRP | UP | 0.50 | 0.25 | -2.82 |
| 12-17 18:34 | +15 | DOGE | DOWN | 0.65 | 0.80 | 1.25 |
| 12-17 18:33 | +10 stop | BTC | UP | 0.66 | 0.78 | 0.91 |
| 12-17 18:32 | +5 | NEAR | DOWN | 0.69 | 0.76 | 0.43 |
| 12-17 18:32 | +10 stop | DOGE | DOWN | 0.60 | 0.76 | 1.28 |
| 12-17 18:32 | +10 | DOGE | DOWN | 0.59 | 0.76 | 1.40 |
| 12-17 18:32 | +10 stop | BNB | UP | 0.70 | 0.50 | -2.33 |
| 12-17 18:32 | +5 | SOL | DOWN | 0.53 | 0.66 | 0.96 |
| 12-17 18:32 | +5 | DOGE | DOWN | 0.66 | 0.76 | 0.71 |
| 12-17 18:32 | +10 stop | BTC | UP | 0.63 | 0.74 | 0.79 |
| 12-17 18:31 | +10 stop | NEAR | DOWN | 0.60 | 0.76 | 1.30 |
| 12-17 18:31 | +10 | NEAR | DOWN | 0.60 | 0.76 | 1.30 |
| 12-17 18:31 | +5 | NEAR | DOWN | 0.60 | 0.69 | 0.58 |
| 12-17 18:31 | +10 stop | ZEC | DOWN | 0.68 | 0.78 | 0.71 |
| 12-17 18:31 | +10 | ZEC | DOWN | 0.68 | 0.78 | 0.71 |
| 12-17 18:31 | +5 | ZEC | DOWN | 0.68 | 0.75 | 0.40 |
| 12-17 18:31 | +10 stop | DOGE | DOWN | 0.49 | 0.62 | 0.95 |
| 12-17 18:31 | +20 | DOGE | DOWN | 0.50 | 0.76 | 2.33 |
| 12-17 18:31 | +15 | DOGE | DOWN | 0.50 | 0.66 | 1.26 |
| 12-17 18:31 | +10 | DOGE | DOWN | 0.50 | 0.62 | 0.85 |
| 12-17 18:31 | +5 | DOGE | DOWN | 0.50 | 0.57 | 0.34 |
| 12-17 18:30 | +10 stop | SOL | DOWN | 0.55 | 0.66 | 0.76 |
| 12-17 18:30 | +20 | SOL | DOWN | 0.55 | 0.77 | 1.89 |
| 12-17 18:30 | +15 | SOL | DOWN | 0.56 | 0.71 | 1.17 |
| 12-17 18:30 | +10 | SOL | DOWN | 0.56 | 0.66 | 0.66 |
| 12-17 18:30 | +5 | SOL | DOWN | 0.56 | 0.62 | 0.25 |
| 12-17 18:30 | +10 stop | ZEC | UP | 0.52 | 0.63 | 0.75 |
| 12-17 18:30 | +20 | ZEC | UP | 0.52 | open |  |
| 12-17 18:30 | +15 | ZEC | UP | 0.52 | open |  |
| 12-17 18:30 | +10 | ZEC | UP | 0.52 | 0.63 | 0.75 |
| 12-17 18:30 | +5 | ZEC | UP | 0.52 | 0.63 | 0.75 |
| 12-17 18:30 | +10 stop | HYPE | DOWN | 0.60 | 0.72 | 0.88 |
| 12-17 18:30 | +20 | HYPE | DOWN | 0.60 | 0.81 | 1.82 |
| 12-17 18:30 | +15 | HYPE | DOWN | 0.60 | 0.75 | 1.19 |

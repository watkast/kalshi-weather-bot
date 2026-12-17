# Range-Scalp Bot

*Updated Thu Dec 17 19:38 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 88767 | 77413 | 11354 (229) | 3 | $-23968.37 | -4.3% |
| **+10¢** | 65859 | 52585 | 13274 (285) | 2 | $-22537.27 | -5.4% |
| **+15¢** | 55131 | 40847 | 14284 (362) | 3 | $-20249.80 | -5.9% |
| **+20¢** | 49068 | 34047 | 15021 (443) | 3 | $-18231.48 | -5.9% |
| **+10¢ (15¢ stop)** | 107465 | 107161 | 304 (185) | 0 | $-39112.12 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-17 19:37 | +5 | BTC | UP | 0.66 | 0.74 | 0.50 |
| 12-17 19:36 | +10 stop | HYPE | DOWN | 0.58 | 0.37 | -2.45 |
| 12-17 19:36 | +5 | BTC | UP | 0.53 | 0.58 | 0.14 |
| 12-17 19:35 | +10 stop | BTC | UP | 0.56 | 0.74 | 1.48 |
| 12-17 19:35 | +10 | BTC | UP | 0.57 | 0.74 | 1.38 |
| 12-17 19:35 | +5 | BTC | UP | 0.57 | 0.63 | 0.25 |
| 12-17 19:35 | +10 stop | XRP | UP | 0.58 | 0.75 | 1.38 |
| 12-17 19:35 | +20 | ETH | UP | 0.67 | 0.88 | 1.83 |
| 12-17 19:35 | +10 stop | ETH | UP | 0.62 | 0.76 | 1.10 |
| 12-17 19:35 | +15 | ETH | UP | 0.62 | 0.78 | 1.30 |
| 12-17 19:35 | +10 stop | XRP | UP | 0.50 | 0.64 | 1.05 |
| 12-17 19:34 | +10 stop | BTC | UP | 0.61 | 0.73 | 0.89 |
| 12-17 19:34 | +10 stop | XRP | DOWN | 0.56 | 0.39 | -2.05 |
| 12-17 19:34 | +20 | XRP | DOWN | 0.56 | open |  |
| 12-17 19:34 | +15 | XRP | DOWN | 0.56 | open |  |
| 12-17 19:34 | +10 | XRP | DOWN | 0.56 | open |  |
| 12-17 19:34 | +5 | XRP | DOWN | 0.56 | open |  |
| 12-17 19:33 | +5 | BNB | DOWN | 0.55 | open |  |
| 12-17 19:33 | +10 stop | ETH | DOWN | 0.58 | 0.38 | -2.35 |
| 12-17 19:33 | +10 | ETH | DOWN | 0.58 | open |  |
| 12-17 19:33 | +5 | ETH | DOWN | 0.58 | open |  |
| 12-17 19:32 | +10 stop | HYPE | DOWN | 0.64 | 0.74 | 0.69 |
| 12-17 19:32 | +5 | XRP | DOWN | 0.60 | 0.77 | 1.40 |
| 12-17 19:32 | +15 | ZEC | DOWN | 0.71 | 0.86 | 1.26 |
| 12-17 19:32 | +10 | ZEC | DOWN | 0.71 | 0.83 | 0.95 |
| 12-17 19:32 | +5 | ZEC | DOWN | 0.71 | 0.76 | 0.22 |
| 12-17 19:31 | +10 stop | NEAR | DOWN | 0.65 | 0.76 | 0.81 |
| 12-17 19:31 | +20 | NEAR | DOWN | 0.65 | 0.86 | 1.85 |
| 12-17 19:31 | +15 | NEAR | DOWN | 0.65 | 0.80 | 1.22 |
| 12-17 19:31 | +10 | NEAR | DOWN | 0.65 | 0.76 | 0.81 |
| 12-17 19:31 | +5 | NEAR | DOWN | 0.65 | 0.70 | 0.19 |
| 12-17 19:31 | +10 stop | XRP | DOWN | 0.56 | 0.77 | 1.79 |
| 12-17 19:31 | +20 | XRP | DOWN | 0.56 | 0.77 | 1.79 |
| 12-17 19:31 | +15 | XRP | DOWN | 0.55 | 0.77 | 1.89 |
| 12-17 19:31 | +10 | XRP | DOWN | 0.55 | 0.77 | 1.89 |
| 12-17 19:31 | +5 | XRP | DOWN | 0.55 | 0.61 | 0.25 |
| 12-17 19:31 | +10 stop | SOL | DOWN | 0.56 | 0.81 | 2.21 |
| 12-17 19:31 | +20 | SOL | DOWN | 0.56 | 0.81 | 2.21 |
| 12-17 19:31 | +15 | SOL | DOWN | 0.56 | 0.81 | 2.21 |
| 12-17 19:31 | +10 | SOL | DOWN | 0.56 | 0.81 | 2.21 |

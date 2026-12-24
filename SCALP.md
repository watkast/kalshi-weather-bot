# Range-Scalp Bot

*Updated Thu Dec 24 04:45 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 98345 | 85811 | 12534 (252) | 2 | $-26345.14 | -4.3% |
| **+10¢** | 72787 | 58109 | 14678 (308) | 1 | $-25004.78 | -5.5% |
| **+15¢** | 60943 | 45158 | 15785 (392) | 1 | $-22350.01 | -5.8% |
| **+20¢** | 54188 | 37585 | 16603 (486) | 1 | $-20121.92 | -5.9% |
| **+10¢ (15¢ stop)** | 118596 | 118253 | 343 (203) | 0 | $-42598.62 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-24 04:42 | +10 stop | HYPE | UP | 0.23 | 0.56 | 2.99 |
| 12-24 04:42 | +15 | HYPE | UP | 0.23 | 0.56 | 2.99 |
| 12-24 04:42 | +10 | HYPE | UP | 0.23 | 0.56 | 2.99 |
| 12-24 04:42 | +5 | HYPE | UP | 0.23 | 0.56 | 2.99 |
| 12-24 04:41 | +10 stop | ETH | DOWN | 0.62 | 0.77 | 1.20 |
| 12-24 04:41 | +20 | ETH | DOWN | 0.62 | 0.83 | 1.83 |
| 12-24 04:41 | +15 | ETH | DOWN | 0.63 | 0.83 | 1.73 |
| 12-24 04:41 | +10 | ETH | DOWN | 0.63 | 0.77 | 1.10 |
| 12-24 04:41 | +5 | ETH | DOWN | 0.64 | 0.77 | 1.00 |
| 12-24 04:40 | +10 stop | NEAR | DOWN | 0.53 | 0.32 | -2.44 |
| 12-24 04:40 | +10 stop | BNB | DOWN | 0.56 | 0.71 | 1.17 |
| 12-24 04:40 | +10 | BNB | DOWN | 0.56 | 0.71 | 1.17 |
| 12-24 04:39 | +10 stop | BTC | DOWN | 0.65 | 0.88 | 2.06 |
| 12-24 04:39 | +10 | BTC | DOWN | 0.65 | 0.88 | 2.06 |
| 12-24 04:39 | +5 | BTC | DOWN | 0.65 | 0.73 | 0.50 |
| 12-24 04:39 | +10 stop | HYPE | DOWN | 0.58 | 0.73 | 1.18 |
| 12-24 04:39 | +20 | HYPE | DOWN | 0.58 | 0.82 | 2.11 |
| 12-24 04:39 | +15 | HYPE | DOWN | 0.58 | 0.73 | 1.18 |
| 12-24 04:39 | +10 | HYPE | DOWN | 0.58 | 0.73 | 1.18 |
| 12-24 04:39 | +5 | HYPE | DOWN | 0.58 | 0.65 | 0.36 |
| 12-24 04:39 | +10 stop | NEAR | UP | 0.57 | 0.38 | -2.25 |
| 12-24 04:39 | +10 stop | ETH | DOWN | 0.47 | 0.66 | 1.56 |
| 12-24 04:39 | +20 | ETH | DOWN | 0.47 | 0.76 | 2.59 |
| 12-24 04:39 | +15 | ETH | DOWN | 0.47 | 0.66 | 1.56 |
| 12-24 04:39 | +10 | ETH | DOWN | 0.47 | 0.66 | 1.56 |
| 12-24 04:39 | +5 | ETH | DOWN | 0.47 | 0.66 | 1.56 |
| 12-24 04:39 | +10 stop | BTC | DOWN | 0.58 | 0.68 | 0.66 |
| 12-24 04:39 | +15 | BTC | DOWN | 0.58 | 0.73 | 1.18 |
| 12-24 04:39 | +10 | BTC | DOWN | 0.58 | 0.68 | 0.66 |
| 12-24 04:39 | +5 | BTC | DOWN | 0.58 | 0.68 | 0.66 |
| 12-24 04:39 | +5 | BNB | UP | 0.63 | open |  |
| 12-24 04:37 | +10 stop | NEAR | DOWN | 0.67 | 0.49 | -2.14 |
| 12-24 04:37 | +5 | ZEC | UP | 0.55 | 0.60 | 0.15 |
| 12-24 04:37 | +10 stop | NEAR | UP | 0.47 | 0.57 | 0.64 |
| 12-24 04:37 | +10 stop | ZEC | UP | 0.55 | 0.74 | 1.58 |
| 12-24 04:37 | +20 | ZEC | UP | 0.55 | 0.83 | 2.52 |
| 12-24 04:37 | +15 | ZEC | UP | 0.55 | 0.74 | 1.58 |
| 12-24 04:37 | +10 | ZEC | UP | 0.55 | 0.74 | 1.58 |
| 12-24 04:37 | +5 | ZEC | UP | 0.55 | 0.61 | 0.25 |
| 12-24 04:36 | +10 stop | BNB | DOWN | 0.51 | 0.63 | 0.85 |

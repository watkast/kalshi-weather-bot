# Range-Scalp Bot

*Updated Fri Jan 01 21:37 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 109919 | 95905 | 14014 (291) | 1 | $-29450.33 | -4.3% |
| **+10¢** | 81269 | 64845 | 16424 (362) | 1 | $-28006.48 | -5.5% |
| **+15¢** | 67947 | 50286 | 17661 (457) | 1 | $-25145.55 | -5.9% |
| **+20¢** | 60464 | 41901 | 18563 (560) | 1 | $-22478.99 | -5.9% |
| **+10¢ (15¢ stop)** | 132084 | 131688 | 396 (239) | 0 | $-46430.01 | -5.6% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 01-01 21:35 | +5 | DOGE | UP | 0.67 | 0.72 | 0.19 |
| 01-01 21:35 | +10 stop | HYPE | UP | 0.66 | 0.78 | 0.91 |
| 01-01 21:35 | +10 | HYPE | UP | 0.66 | 0.78 | 0.91 |
| 01-01 21:35 | +10 stop | DOGE | UP | 0.66 | 0.77 | 0.81 |
| 01-01 21:34 | +10 stop | BNB | UP | 0.68 | 0.82 | 1.13 |
| 01-01 21:34 | +5 | ETH | UP | 0.65 | 0.75 | 0.70 |
| 01-01 21:34 | +10 stop | XRP | UP | 0.65 | 0.79 | 1.12 |
| 01-01 21:33 | +10 stop | ZEC | UP | 0.64 | 0.78 | 1.10 |
| 01-01 21:33 | +5 | ETH | DOWN | 0.50 | 0.55 | 0.14 |
| 01-01 21:33 | +10 stop | BTC | DOWN | 0.54 | 0.27 | -3.02 |
| 01-01 21:33 | +10 stop | DOGE | DOWN | 0.62 | 0.47 | -1.85 |
| 01-01 21:33 | +10 stop | ETH | DOWN | 0.50 | 0.31 | -2.23 |
| 01-01 21:33 | +20 | ETH | DOWN | 0.50 | open |  |
| 01-01 21:33 | +15 | ETH | DOWN | 0.51 | open |  |
| 01-01 21:33 | +10 | ETH | DOWN | 0.51 | open |  |
| 01-01 21:33 | +5 | ETH | DOWN | 0.51 | 0.59 | 0.45 |
| 01-01 21:32 | +5 | HYPE | DOWN | 0.63 | open |  |
| 01-01 21:31 | +10 stop | DOGE | UP | 0.55 | 0.38 | -2.05 |
| 01-01 21:31 | +20 | DOGE | UP | 0.56 | 0.77 | 1.79 |
| 01-01 21:31 | +15 | DOGE | UP | 0.56 | 0.72 | 1.27 |
| 01-01 21:31 | +10 | DOGE | UP | 0.56 | 0.72 | 1.27 |
| 01-01 21:31 | +5 | DOGE | UP | 0.56 | 0.64 | 0.45 |
| 01-01 21:31 | +10 stop | BNB | UP | 0.60 | 0.44 | -1.95 |
| 01-01 21:31 | +20 | BNB | UP | 0.60 | 0.82 | 1.92 |
| 01-01 21:31 | +15 | BNB | UP | 0.61 | 0.82 | 1.82 |
| 01-01 21:31 | +10 | BNB | UP | 0.61 | 0.75 | 1.09 |
| 01-01 21:31 | +5 | BNB | UP | 0.61 | 0.67 | 0.28 |
| 01-01 21:31 | +10 stop | BTC | UP | 0.62 | 0.43 | -2.25 |
| 01-01 21:31 | +20 | BTC | UP | 0.61 | 0.82 | 1.82 |
| 01-01 21:31 | +15 | BTC | UP | 0.61 | 0.82 | 1.82 |
| 01-01 21:31 | +10 | BTC | UP | 0.61 | 0.72 | 0.78 |
| 01-01 21:31 | +5 | BTC | UP | 0.61 | 0.72 | 0.78 |
| 01-01 21:31 | +10 stop | HYPE | UP | 0.50 | 0.60 | 0.65 |
| 01-01 21:31 | +20 | HYPE | UP | 0.50 | 0.70 | 1.67 |
| 01-01 21:31 | +15 | HYPE | UP | 0.50 | 0.70 | 1.67 |
| 01-01 21:31 | +10 | HYPE | UP | 0.50 | 0.60 | 0.65 |
| 01-01 21:31 | +5 | HYPE | UP | 0.50 | 0.57 | 0.34 |
| 01-01 21:31 | +10 stop | NEAR | UP | 0.56 | 0.73 | 1.38 |
| 01-01 21:31 | +20 | NEAR | UP | 0.57 | 0.78 | 1.79 |
| 01-01 21:31 | +15 | NEAR | UP | 0.57 | 0.73 | 1.28 |

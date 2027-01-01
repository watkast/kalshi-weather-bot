# Range-Scalp Bot

*Updated Fri Jan 01 00:52 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 108927 | 95027 | 13900 (289) | 4 | $-29241.01 | -4.3% |
| **+10¢** | 80510 | 64213 | 16297 (361) | 4 | $-27901.78 | -5.5% |
| **+15¢** | 67311 | 49788 | 17523 (456) | 4 | $-25080.45 | -5.9% |
| **+20¢** | 59888 | 41467 | 18421 (559) | 4 | $-22506.84 | -6.0% |
| **+10¢ (15¢ stop)** | 130931 | 130535 | 396 (239) | 4 | $-46282.99 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 01-01 00:51 | +10 stop | DOGE | DOWN | 0.67 | open |  |
| 01-01 00:51 | +10 stop | NEAR | UP | 0.58 | open |  |
| 01-01 00:51 | +5 | NEAR | UP | 0.58 | open |  |
| 01-01 00:51 | +10 stop | SOL | DOWN | 0.55 | open |  |
| 01-01 00:50 | +10 stop | NEAR | UP | 0.51 | 0.68 | 1.36 |
| 01-01 00:50 | +5 | NEAR | UP | 0.51 | 0.68 | 1.36 |
| 01-01 00:49 | +10 stop | DOGE | DOWN | 0.64 | 0.74 | 0.69 |
| 01-01 00:49 | +10 stop | SOL | DOWN | 0.53 | 0.64 | 0.72 |
| 01-01 00:49 | +10 stop | BNB | DOWN | 0.67 | 0.82 | 1.23 |
| 01-01 00:49 | +10 | BNB | DOWN | 0.68 | 0.82 | 1.15 |
| 01-01 00:49 | +5 | NEAR | UP | 0.62 | 0.68 | 0.27 |
| 01-01 00:48 | +10 stop | BTC | DOWN | 0.56 | open |  |
| 01-01 00:48 | +5 | BNB | DOWN | 0.64 | 0.74 | 0.69 |
| 01-01 00:48 | +5 | DOGE | UP | 0.55 | open |  |
| 01-01 00:47 | +5 | HYPE | DOWN | 0.67 | 0.74 | 0.40 |
| 01-01 00:47 | +10 stop | BNB | DOWN | 0.53 | 0.63 | 0.65 |
| 01-01 00:47 | +20 | BNB | DOWN | 0.52 | 0.74 | 1.88 |
| 01-01 00:47 | +15 | BNB | DOWN | 0.52 | 0.74 | 1.88 |
| 01-01 00:47 | +10 | BNB | DOWN | 0.52 | 0.63 | 0.75 |
| 01-01 00:47 | +5 | BNB | DOWN | 0.52 | 0.57 | 0.14 |
| 01-01 00:47 | +10 stop | ETH | DOWN | 0.60 | 0.76 | 1.30 |
| 01-01 00:47 | +20 | ETH | DOWN | 0.60 | 0.84 | 2.13 |
| 01-01 00:47 | +15 | ETH | DOWN | 0.60 | 0.76 | 1.30 |
| 01-01 00:47 | +10 | ETH | DOWN | 0.59 | 0.76 | 1.36 |
| 01-01 00:47 | +5 | ETH | DOWN | 0.59 | 0.76 | 1.36 |
| 01-01 00:47 | +10 stop | XRP | DOWN | 0.61 | 0.73 | 0.92 |
| 01-01 00:47 | +20 | XRP | DOWN | 0.61 | 0.83 | 1.96 |
| 01-01 00:47 | +15 | XRP | DOWN | 0.61 | 0.76 | 1.21 |
| 01-01 00:47 | +10 | XRP | DOWN | 0.61 | 0.73 | 0.90 |
| 01-01 00:47 | +5 | XRP | DOWN | 0.61 | 0.69 | 0.51 |
| 01-01 00:46 | +10 stop | NEAR | UP | 0.56 | 0.68 | 0.86 |
| 01-01 00:46 | +10 stop | DOGE | UP | 0.50 | 0.31 | -2.23 |
| 01-01 00:46 | +20 | DOGE | UP | 0.50 | open |  |
| 01-01 00:46 | +15 | DOGE | UP | 0.49 | open |  |
| 01-01 00:46 | +10 | DOGE | UP | 0.51 | open |  |
| 01-01 00:46 | +5 | DOGE | UP | 0.53 | 0.59 | 0.25 |
| 01-01 00:46 | +5 | NEAR | UP | 0.59 | 0.65 | 0.27 |
| 01-01 00:46 | +10 stop | SOL | UP | 0.56 | 0.41 | -1.85 |
| 01-01 00:46 | +20 | SOL | UP | 0.56 | open |  |
| 01-01 00:46 | +15 | SOL | UP | 0.56 | open |  |

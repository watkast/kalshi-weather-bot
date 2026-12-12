# Range-Scalp Bot

*Updated Sat Dec 12 00:20 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 84594 | 73782 | 10812 (212) | 2 | $-22870.71 | -4.3% |
| **+10¢** | 62817 | 50161 | 12656 (265) | 2 | $-21602.31 | -5.5% |
| **+15¢** | 52584 | 38951 | 13633 (331) | 2 | $-19598.73 | -5.9% |
| **+20¢** | 46803 | 32467 | 14336 (408) | 2 | $-17671.36 | -6.0% |
| **+10¢ (15¢ stop)** | 102615 | 102332 | 283 (172) | 1 | $-37750.49 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-12 00:20 | +5 | NEAR | UP | 0.65 | open |  |
| 12-12 00:17 | +10 stop | HYPE | UP | 0.68 | 0.83 | 1.24 |
| 12-12 00:17 | +5 | ETH | UP | 0.69 | 0.74 | 0.21 |
| 12-12 00:17 | +10 stop | ZEC | UP | 0.67 | 0.81 | 1.13 |
| 12-12 00:17 | +20 | ZEC | UP | 0.66 | 0.86 | 1.75 |
| 12-12 00:17 | +15 | ZEC | UP | 0.66 | 0.81 | 1.23 |
| 12-12 00:17 | +10 | ZEC | UP | 0.66 | 0.81 | 1.23 |
| 12-12 00:17 | +5 | ZEC | UP | 0.66 | 0.73 | 0.40 |
| 12-12 00:17 | +5 | NEAR | UP | 0.54 | 0.60 | 0.25 |
| 12-12 00:17 | +10 stop | DOGE | UP | 0.64 | 0.79 | 1.21 |
| 12-12 00:17 | +20 | DOGE | UP | 0.65 | 0.86 | 1.85 |
| 12-12 00:17 | +15 | DOGE | UP | 0.65 | 0.80 | 1.22 |
| 12-12 00:17 | +10 | DOGE | UP | 0.65 | 0.79 | 1.12 |
| 12-12 00:17 | +5 | DOGE | UP | 0.65 | 0.73 | 0.50 |
| 12-12 00:17 | +10 stop | HYPE | DOWN | 0.56 | 0.38 | -2.15 |
| 12-12 00:17 | +20 | HYPE | DOWN | 0.56 | open |  |
| 12-12 00:17 | +15 | HYPE | DOWN | 0.56 | open |  |
| 12-12 00:17 | +10 | HYPE | DOWN | 0.56 | open |  |
| 12-12 00:17 | +5 | HYPE | DOWN | 0.56 | open |  |
| 12-12 00:17 | +10 stop | NEAR | DOWN | 0.46 | open |  |
| 12-12 00:17 | +20 | NEAR | DOWN | 0.46 | open |  |
| 12-12 00:17 | +15 | NEAR | DOWN | 0.46 | open |  |
| 12-12 00:17 | +10 | NEAR | DOWN | 0.46 | open |  |
| 12-12 00:17 | +5 | NEAR | DOWN | 0.46 | 0.54 | 0.44 |
| 12-12 00:16 | +10 stop | BNB | UP | 0.63 | 0.76 | 1.02 |
| 12-12 00:16 | +20 | BNB | UP | 0.62 | 0.86 | 2.14 |
| 12-12 00:16 | +15 | BNB | UP | 0.61 | 0.76 | 1.20 |
| 12-12 00:16 | +10 | BNB | UP | 0.61 | 0.76 | 1.20 |
| 12-12 00:16 | +5 | BNB | UP | 0.61 | 0.76 | 1.20 |
| 12-12 00:16 | +10 stop | ETH | UP | 0.52 | 0.69 | 1.37 |
| 12-12 00:16 | +20 | ETH | UP | 0.52 | 0.74 | 1.88 |
| 12-12 00:16 | +15 | ETH | UP | 0.52 | 0.69 | 1.37 |
| 12-12 00:16 | +10 | ETH | UP | 0.54 | 0.69 | 1.17 |
| 12-12 00:16 | +5 | ETH | UP | 0.54 | 0.61 | 0.35 |
| 12-12 00:16 | +10 stop | SOL | UP | 0.66 | 0.77 | 0.81 |
| 12-12 00:16 | +20 | SOL | UP | 0.66 | 0.86 | 1.75 |
| 12-12 00:16 | +15 | SOL | UP | 0.66 | 0.82 | 1.33 |
| 12-12 00:16 | +10 | SOL | UP | 0.66 | 0.77 | 0.81 |
| 12-12 00:16 | +5 | SOL | UP | 0.66 | 0.77 | 0.81 |
| 12-12 00:16 | +10 stop | XRP | UP | 0.56 | 0.71 | 1.17 |

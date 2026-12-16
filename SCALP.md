# Range-Scalp Bot

*Updated Wed Dec 16 05:54 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 86995 | 75861 | 11134 (218) | 2 | $-23612.54 | -4.3% |
| **+10¢** | 64579 | 51556 | 13023 (272) | 2 | $-22253.96 | -5.5% |
| **+15¢** | 54060 | 40039 | 14021 (346) | 2 | $-20104.64 | -5.9% |
| **+20¢** | 48111 | 33363 | 14748 (426) | 2 | $-18161.17 | -6.0% |
| **+10¢ (15¢ stop)** | 105428 | 105136 | 292 (177) | 0 | $-38547.16 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-16 05:50 | +10 stop | NEAR | DOWN | 0.55 | 0.66 | 0.76 |
| 12-16 05:50 | +10 stop | ZEC | DOWN | 0.58 | 0.74 | 1.28 |
| 12-16 05:49 | +5 | NEAR | UP | 0.48 | open |  |
| 12-16 05:49 | +5 | NEAR | UP | 0.59 | 0.64 | 0.16 |
| 12-16 05:48 | +10 stop | ZEC | UP | 0.59 | 0.41 | -2.13 |
| 12-16 05:48 | +10 | ZEC | UP | 0.59 | open |  |
| 12-16 05:48 | +5 | ZEC | UP | 0.59 | open |  |
| 12-16 05:48 | +5 | NEAR | UP | 0.62 | 0.68 | 0.27 |
| 12-16 05:48 | +5 | BNB | DOWN | 0.64 | 0.73 | 0.59 |
| 12-16 05:47 | +10 stop | ETH | DOWN | 0.69 | 0.82 | 1.04 |
| 12-16 05:47 | +10 | ETH | DOWN | 0.69 | 0.82 | 1.04 |
| 12-16 05:47 | +5 | ETH | DOWN | 0.69 | 0.74 | 0.21 |
| 12-16 05:47 | +10 stop | BNB | DOWN | 0.62 | 0.73 | 0.79 |
| 12-16 05:47 | +10 | BNB | DOWN | 0.62 | 0.73 | 0.79 |
| 12-16 05:47 | +5 | BNB | DOWN | 0.62 | 0.69 | 0.38 |
| 12-16 05:46 | +10 stop | SOL | DOWN | 0.60 | 0.75 | 1.19 |
| 12-16 05:46 | +20 | SOL | DOWN | 0.60 | 0.82 | 1.92 |
| 12-16 05:46 | +15 | SOL | DOWN | 0.60 | 0.75 | 1.19 |
| 12-16 05:46 | +10 | SOL | DOWN | 0.60 | 0.75 | 1.19 |
| 12-16 05:46 | +5 | SOL | DOWN | 0.60 | 0.65 | 0.17 |
| 12-16 05:46 | +10 stop | HYPE | DOWN | 0.66 | 0.77 | 0.81 |
| 12-16 05:46 | +20 | HYPE | DOWN | 0.66 | 0.86 | 1.75 |
| 12-16 05:46 | +15 | HYPE | DOWN | 0.66 | 0.86 | 1.75 |
| 12-16 05:46 | +10 | HYPE | DOWN | 0.66 | 0.77 | 0.81 |
| 12-16 05:46 | +5 | HYPE | DOWN | 0.66 | 0.73 | 0.40 |
| 12-16 05:46 | +10 stop | XRP | DOWN | 0.65 | 0.76 | 0.81 |
| 12-16 05:46 | +20 | XRP | DOWN | 0.65 | 0.87 | 1.96 |
| 12-16 05:46 | +15 | XRP | DOWN | 0.65 | 0.82 | 1.43 |
| 12-16 05:46 | +10 | XRP | DOWN | 0.65 | 0.76 | 0.81 |
| 12-16 05:46 | +5 | XRP | DOWN | 0.65 | 0.76 | 0.81 |
| 12-16 05:46 | +10 stop | DOGE | DOWN | 0.69 | 0.79 | 0.77 |
| 12-16 05:46 | +20 | DOGE | DOWN | 0.69 | 0.91 | 1.97 |
| 12-16 05:46 | +15 | DOGE | DOWN | 0.69 | 0.84 | 1.25 |
| 12-16 05:46 | +10 | DOGE | DOWN | 0.69 | 0.79 | 0.73 |
| 12-16 05:46 | +5 | DOGE | DOWN | 0.69 | 0.74 | 0.21 |
| 12-16 05:46 | +10 stop | BTC | DOWN | 0.70 | 0.80 | 0.73 |
| 12-16 05:46 | +20 | BTC | DOWN | 0.70 | 0.90 | 1.81 |
| 12-16 05:46 | +15 | BTC | DOWN | 0.70 | 0.87 | 1.47 |
| 12-16 05:46 | +10 | BTC | DOWN | 0.70 | 0.80 | 0.73 |
| 12-16 05:46 | +5 | BTC | DOWN | 0.70 | 0.76 | 0.32 |

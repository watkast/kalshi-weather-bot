# Range-Scalp Bot

*Updated Thu Dec 24 21:07 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 99141 | 86488 | 12653 (253) | 3 | $-26696.90 | -4.3% |
| **+10¢** | 73365 | 58544 | 14821 (309) | 3 | $-25422.65 | -5.5% |
| **+15¢** | 61399 | 45468 | 15931 (393) | 7 | $-22746.74 | -5.9% |
| **+20¢** | 54596 | 37834 | 16762 (489) | 8 | $-20552.79 | -6.0% |
| **+10¢ (15¢ stop)** | 119528 | 119185 | 343 (203) | 1 | $-42921.18 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-24 21:07 | +5 | HYPE | DOWN | 0.59 | open |  |
| 12-24 21:05 | +10 stop | HYPE | DOWN | 0.63 | open |  |
| 12-24 21:05 | +10 stop | ZEC | DOWN | 0.55 | 0.72 | 1.37 |
| 12-24 21:05 | +5 | HYPE | DOWN | 0.66 | 0.72 | 0.29 |
| 12-24 21:05 | +15 | ETH | DOWN | 0.71 | open |  |
| 12-24 21:04 | +10 stop | NEAR | DOWN | 0.68 | 0.78 | 0.71 |
| 12-24 21:04 | +5 | DOGE | DOWN | 0.65 | 0.71 | 0.29 |
| 12-24 21:04 | +5 | SOL | DOWN | 0.62 | 0.72 | 0.68 |
| 12-24 21:04 | +10 stop | BTC | DOWN | 0.63 | 0.77 | 1.10 |
| 12-24 21:04 | +10 | BTC | DOWN | 0.63 | 0.77 | 1.10 |
| 12-24 21:04 | +5 | BTC | DOWN | 0.63 | 0.71 | 0.48 |
| 12-24 21:04 | +10 stop | ETH | DOWN | 0.64 | 0.76 | 0.90 |
| 12-24 21:04 | +10 | ETH | DOWN | 0.64 | 0.76 | 0.90 |
| 12-24 21:04 | +5 | ETH | DOWN | 0.64 | 0.71 | 0.38 |
| 12-24 21:04 | +10 stop | BNB | DOWN | 0.60 | 0.70 | 0.68 |
| 12-24 21:04 | +10 | BNB | DOWN | 0.60 | 0.70 | 0.68 |
| 12-24 21:04 | +5 | BNB | DOWN | 0.60 | 0.70 | 0.68 |
| 12-24 21:04 | +10 stop | ZEC | UP | 0.65 | 0.43 | -2.53 |
| 12-24 21:04 | +10 | ZEC | UP | 0.64 | open |  |
| 12-24 21:03 | +10 stop | HYPE | UP | 0.51 | 0.31 | -2.33 |
| 12-24 21:03 | +10 | HYPE | UP | 0.51 | open |  |
| 12-24 21:03 | +5 | HYPE | UP | 0.51 | 0.56 | 0.14 |
| 12-24 21:03 | +10 stop | NEAR | UP | 0.53 | 0.36 | -2.04 |
| 12-24 21:03 | +20 | NEAR | UP | 0.53 | open |  |
| 12-24 21:03 | +15 | NEAR | UP | 0.53 | open |  |
| 12-24 21:03 | +10 | NEAR | UP | 0.53 | open |  |
| 12-24 21:03 | +5 | NEAR | UP | 0.53 | open |  |
| 12-24 21:03 | +5 | ZEC | UP | 0.69 | open |  |
| 12-24 21:03 | +10 stop | XRP | DOWN | 0.68 | 0.85 | 1.45 |
| 12-24 21:03 | +10 | XRP | DOWN | 0.68 | 0.85 | 1.45 |
| 12-24 21:03 | +5 | XRP | DOWN | 0.67 | 0.72 | 0.19 |
| 12-24 21:03 | +10 stop | DOGE | DOWN | 0.55 | 0.71 | 1.27 |
| 12-24 21:03 | +10 | DOGE | DOWN | 0.55 | 0.71 | 1.27 |
| 12-24 21:03 | +5 | DOGE | DOWN | 0.55 | 0.62 | 0.35 |
| 12-24 21:03 | +10 stop | ETH | DOWN | 0.44 | 0.54 | 0.64 |
| 12-24 21:03 | +15 | ETH | DOWN | 0.44 | 0.62 | 1.45 |
| 12-24 21:03 | +10 | ETH | DOWN | 0.44 | 0.54 | 0.64 |
| 12-24 21:03 | +5 | ETH | DOWN | 0.44 | 0.54 | 0.64 |
| 12-24 21:03 | +10 stop | SOL | DOWN | 0.52 | 0.63 | 0.75 |
| 12-24 21:03 | +15 | SOL | DOWN | 0.52 | 0.72 | 1.67 |

# Range-Scalp Bot

*Updated Sat Dec 26 01:15 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 100820 | 87978 | 12842 (263) | 0 | $-26887.40 | -4.2% |
| **+10¢** | 74559 | 59513 | 15046 (321) | 0 | $-25624.20 | -5.5% |
| **+15¢** | 62389 | 46221 | 16168 (405) | 0 | $-22863.76 | -5.8% |
| **+20¢** | 55492 | 38471 | 17021 (504) | 0 | $-20625.96 | -5.9% |
| **+10¢ (15¢ stop)** | 121400 | 121040 | 360 (214) | 0 | $-43339.96 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-26 01:09 | +10 stop | XRP | DOWN | 0.64 | 0.80 | 1.31 |
| 12-26 01:08 | +10 stop | SOL | DOWN | 0.71 | 0.81 | 0.74 |
| 12-26 01:08 | +5 | SOL | DOWN | 0.71 | 0.76 | 0.22 |
| 12-26 01:08 | +10 stop | XRP | UP | 0.67 | 0.45 | -2.54 |
| 12-26 01:07 | +5 | ETH | DOWN | 0.69 | 0.76 | 0.42 |
| 12-26 01:07 | +10 stop | NEAR | DOWN | 0.62 | 0.73 | 0.79 |
| 12-26 01:07 | +20 | NEAR | DOWN | 0.62 | 0.84 | 1.93 |
| 12-26 01:07 | +15 | NEAR | DOWN | 0.63 | 0.81 | 1.52 |
| 12-26 01:06 | +10 stop | XRP | UP | 0.62 | 0.73 | 0.74 |
| 12-26 01:06 | +10 stop | SOL | DOWN | 0.58 | 0.68 | 0.66 |
| 12-26 01:06 | +5 | SOL | DOWN | 0.58 | 0.68 | 0.66 |
| 12-26 01:05 | +10 stop | HYPE | DOWN | 0.67 | 0.82 | 1.23 |
| 12-26 01:04 | +10 stop | NEAR | DOWN | 0.61 | 0.76 | 1.20 |
| 12-26 01:04 | +10 stop | DOGE | DOWN | 0.65 | 0.77 | 0.91 |
| 12-26 01:04 | +10 | DOGE | DOWN | 0.65 | 0.77 | 0.91 |
| 12-26 01:04 | +5 | DOGE | DOWN | 0.66 | 0.77 | 0.81 |
| 12-26 01:04 | +5 | SOL | DOWN | 0.62 | 0.72 | 0.68 |
| 12-26 01:04 | +10 stop | BTC | DOWN | 0.68 | 0.79 | 0.82 |
| 12-26 01:04 | +10 | BTC | DOWN | 0.68 | 0.79 | 0.82 |
| 12-26 01:03 | +5 | ETH | DOWN | 0.64 | 0.73 | 0.59 |
| 12-26 01:03 | +5 | BTC | DOWN | 0.70 | 0.79 | 0.63 |
| 12-26 01:03 | +5 | DOGE | DOWN | 0.61 | 0.66 | 0.17 |
| 12-26 01:03 | +10 stop | SOL | UP | 0.51 | 0.27 | -2.72 |
| 12-26 01:03 | +20 | SOL | UP | 0.51 | no | -5.28 |
| 12-26 01:03 | +15 | SOL | UP | 0.51 | no | -5.28 |
| 12-26 01:03 | +10 | SOL | UP | 0.51 | no | -5.28 |
| 12-26 01:03 | +5 | SOL | UP | 0.51 | 0.58 | 0.34 |
| 12-26 01:02 | +10 stop | ZEC | UP | 0.65 | 0.48 | -2.04 |
| 12-26 01:02 | +10 stop | NEAR | UP | 0.56 | 0.41 | -1.85 |
| 12-26 01:02 | +10 | NEAR | UP | 0.56 | no | -5.78 |
| 12-26 01:02 | +5 | NEAR | UP | 0.56 | no | -5.78 |
| 12-26 01:02 | +5 | ZEC | UP | 0.65 | no | -6.66 |
| 12-26 01:02 | +10 stop | BNB | DOWN | 0.62 | 0.74 | 0.89 |
| 12-26 01:02 | +10 | BNB | DOWN | 0.62 | 0.74 | 0.89 |
| 12-26 01:02 | +5 | BNB | DOWN | 0.61 | 0.74 | 0.99 |
| 12-26 01:02 | +10 stop | HYPE | UP | 0.67 | 0.47 | -2.34 |
| 12-26 01:02 | +20 | HYPE | UP | 0.67 | no | -6.86 |
| 12-26 01:02 | +15 | HYPE | UP | 0.67 | no | -6.86 |
| 12-26 01:02 | +10 | HYPE | UP | 0.67 | no | -6.86 |
| 12-26 01:02 | +5 | HYPE | UP | 0.67 | no | -6.86 |

# Range-Scalp Bot

*Updated Thu Dec 03 01:30 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 77891 | 67926 | 9965 (173) | 2 | $-21249.23 | -4.3% |
| **+10¢** | 57953 | 46297 | 11656 (220) | 2 | $-20017.80 | -5.5% |
| **+15¢** | 48537 | 35987 | 12550 (280) | 2 | $-18038.66 | -5.9% |
| **+20¢** | 43186 | 29981 | 13205 (350) | 2 | $-16370.45 | -6.0% |
| **+10¢ (15¢ stop)** | 94838 | 94609 | 229 (138) | 0 | $-35266.93 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-03 01:22 | +5 | ZEC | UP | 0.69 | 0.76 | 0.42 |
| 12-03 01:21 | +10 stop | HYPE | UP | 0.71 | 0.82 | 0.84 |
| 12-03 01:21 | +5 | HYPE | UP | 0.68 | 0.82 | 1.13 |
| 12-03 01:20 | +5 | HYPE | DOWN | 0.44 | 0.56 | 0.84 |
| 12-03 01:19 | +10 stop | BNB | UP | 0.65 | 0.77 | 0.91 |
| 12-03 01:19 | +10 stop | XRP | UP | 0.58 | 0.74 | 1.28 |
| 12-03 01:18 | +10 stop | BNB | UP | 0.54 | 0.69 | 1.17 |
| 12-03 01:18 | +10 stop | NEAR | DOWN | 0.66 | 0.80 | 1.12 |
| 12-03 01:18 | +10 | NEAR | DOWN | 0.66 | 0.80 | 1.12 |
| 12-03 01:18 | +5 | NEAR | DOWN | 0.66 | 0.73 | 0.40 |
| 12-03 01:17 | +10 stop | SOL | UP | 0.58 | 0.72 | 1.07 |
| 12-03 01:17 | +10 stop | DOGE | UP | 0.59 | 0.72 | 0.95 |
| 12-03 01:17 | +20 | DOGE | UP | 0.59 | 0.80 | 1.78 |
| 12-03 01:17 | +15 | DOGE | UP | 0.59 | 0.78 | 1.57 |
| 12-03 01:17 | +10 | DOGE | UP | 0.59 | 0.72 | 0.95 |
| 12-03 01:17 | +5 | DOGE | UP | 0.59 | 0.66 | 0.34 |
| 12-03 01:16 | +10 stop | NEAR | DOWN | 0.58 | 0.71 | 0.97 |
| 12-03 01:16 | +20 | NEAR | DOWN | 0.58 | 0.80 | 1.90 |
| 12-03 01:16 | +15 | NEAR | DOWN | 0.57 | 0.73 | 1.28 |
| 12-03 01:16 | +10 | NEAR | DOWN | 0.57 | 0.71 | 1.07 |
| 12-03 01:16 | +5 | NEAR | DOWN | 0.57 | 0.62 | 0.15 |
| 12-03 01:16 | +10 stop | XRP | DOWN | 0.70 | 0.53 | -2.03 |
| 12-03 01:16 | +20 | XRP | DOWN | 0.70 | yes | -7.15 |
| 12-03 01:16 | +15 | XRP | DOWN | 0.70 | yes | -7.15 |
| 12-03 01:16 | +10 | XRP | DOWN | 0.71 | yes | -7.25 |
| 12-03 01:16 | +5 | XRP | DOWN | 0.71 | yes | -7.25 |
| 12-03 01:16 | +10 stop | ETH | DOWN | 0.57 | 0.40 | -2.05 |
| 12-03 01:16 | +20 | ETH | DOWN | 0.58 | yes | -5.98 |
| 12-03 01:16 | +15 | ETH | DOWN | 0.58 | yes | -5.98 |
| 12-03 01:16 | +10 | ETH | DOWN | 0.58 | yes | -5.98 |
| 12-03 01:16 | +5 | ETH | DOWN | 0.57 | yes | -5.88 |
| 12-03 01:16 | +10 stop | SOL | DOWN | 0.60 | 0.43 | -2.05 |
| 12-03 01:16 | +20 | SOL | DOWN | 0.60 | yes | -6.17 |
| 12-03 01:16 | +15 | SOL | DOWN | 0.60 | yes | -6.17 |
| 12-03 01:16 | +10 | SOL | DOWN | 0.60 | yes | -6.17 |
| 12-03 01:16 | +5 | SOL | DOWN | 0.60 | yes | -6.17 |
| 12-03 01:16 | +10 stop | ZEC | UP | 0.64 | 0.76 | 0.90 |
| 12-03 01:16 | +20 | ZEC | UP | 0.64 | 0.92 | 2.59 |
| 12-03 01:16 | +15 | ZEC | UP | 0.64 | 0.79 | 1.21 |
| 12-03 01:16 | +10 | ZEC | UP | 0.64 | 0.76 | 0.90 |

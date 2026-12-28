# Range-Scalp Bot

*Updated Mon Dec 28 05:28 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 104271 | 91004 | 13267 (270) | 5 | $-27793.26 | -4.2% |
| **+10¢** | 77066 | 61511 | 15555 (329) | 6 | $-26552.41 | -5.5% |
| **+15¢** | 64458 | 47749 | 16709 (413) | 6 | $-23677.23 | -5.9% |
| **+20¢** | 57365 | 39782 | 17583 (513) | 6 | $-21294.60 | -5.9% |
| **+10¢ (15¢ stop)** | 125481 | 125114 | 367 (219) | 0 | $-44479.55 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-28 05:28 | +10 stop | SOL | UP | 0.38 | 0.61 | 1.96 |
| 12-28 05:26 | +10 stop | HYPE | DOWN | 0.66 | 0.76 | 0.76 |
| 12-28 05:26 | +20 | HYPE | DOWN | 0.66 | 0.93 | 2.50 |
| 12-28 05:26 | +15 | HYPE | DOWN | 0.66 | 0.93 | 2.50 |
| 12-28 05:26 | +10 | HYPE | DOWN | 0.65 | 0.76 | 0.81 |
| 12-28 05:26 | +5 | HYPE | DOWN | 0.65 | 0.74 | 0.60 |
| 12-28 05:23 | +10 stop | SOL | UP | 0.70 | 0.82 | 0.94 |
| 12-28 05:22 | +10 | ZEC | UP | 0.68 | 0.80 | 0.92 |
| 12-28 05:22 | +10 stop | BNB | UP | 0.52 | 0.62 | 0.65 |
| 12-28 05:21 | +10 stop | BTC | UP | 0.57 | 0.70 | 0.97 |
| 12-28 05:21 | +10 stop | ZEC | UP | 0.70 | 0.80 | 0.73 |
| 12-28 05:21 | +5 | ZEC | UP | 0.70 | 0.80 | 0.73 |
| 12-28 05:21 | +10 stop | XRP | UP | 0.71 | 0.81 | 0.74 |
| 12-28 05:21 | +10 stop | SOL | DOWN | 0.60 | 0.38 | -2.54 |
| 12-28 05:21 | +20 | SOL | DOWN | 0.60 | open |  |
| 12-28 05:21 | +15 | SOL | DOWN | 0.60 | open |  |
| 12-28 05:21 | +10 | SOL | DOWN | 0.60 | open |  |
| 12-28 05:21 | +5 | SOL | DOWN | 0.60 | open |  |
| 12-28 05:21 | +10 stop | ETH | UP | 0.64 | 0.77 | 1.00 |
| 12-28 05:20 | +10 stop | BTC | DOWN | 0.60 | 0.45 | -1.85 |
| 12-28 05:20 | +10 | BTC | DOWN | 0.60 | open |  |
| 12-28 05:20 | +5 | BTC | DOWN | 0.60 | open |  |
| 12-28 05:20 | +10 stop | ZEC | DOWN | 0.59 | 0.41 | -2.14 |
| 12-28 05:20 | +10 | XRP | DOWN | 0.59 | open |  |
| 12-28 05:20 | +10 stop | BNB | DOWN | 0.62 | 0.40 | -2.54 |
| 12-28 05:20 | +5 | BTC | DOWN | 0.54 | 0.64 | 0.65 |
| 12-28 05:20 | +10 stop | DOGE | DOWN | 0.58 | 0.36 | -2.55 |
| 12-28 05:20 | +10 stop | XRP | DOWN | 0.59 | 0.37 | -2.54 |
| 12-28 05:19 | +10 stop | DOGE | UP | 0.54 | 0.39 | -1.85 |
| 12-28 05:19 | +10 stop | ETH | UP | 0.63 | 0.48 | -1.85 |
| 12-28 05:19 | +20 | ETH | UP | 0.63 | 0.83 | 1.73 |
| 12-28 05:19 | +15 | ETH | UP | 0.63 | 0.83 | 1.73 |
| 12-28 05:19 | +10 | ETH | UP | 0.63 | 0.73 | 0.69 |
| 12-28 05:19 | +5 | ETH | UP | 0.62 | 0.70 | 0.48 |
| 12-28 05:19 | +5 | XRP | UP | 0.58 | 0.64 | 0.25 |
| 12-28 05:18 | +10 stop | BNB | UP | 0.69 | 0.47 | -2.53 |
| 12-28 05:18 | +10 stop | SOL | DOWN | 0.57 | 0.70 | 0.97 |
| 12-28 05:18 | +10 | SOL | DOWN | 0.56 | 0.70 | 1.07 |
| 12-28 05:18 | +5 | SOL | DOWN | 0.56 | 0.62 | 0.25 |
| 12-28 05:18 | +5 | XRP | DOWN | 0.45 | 0.56 | 0.74 |

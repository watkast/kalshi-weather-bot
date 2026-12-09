# Range-Scalp Bot

*Updated Wed Dec 09 06:31 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 83057 | 72432 | 10625 (197) | 0 | $-22594.69 | -4.3% |
| **+10¢** | 61700 | 49253 | 12447 (245) | 0 | $-21488.89 | -5.5% |
| **+15¢** | 51661 | 38265 | 13396 (311) | 1 | $-19415.50 | -6.0% |
| **+20¢** | 45993 | 31900 | 14093 (386) | 1 | $-17583.61 | -6.1% |
| **+10¢ (15¢ stop)** | 100860 | 100593 | 267 (161) | 0 | $-37352.17 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-09 06:29 | +10 stop | ETH | DOWN | 0.51 | 0.66 | 1.16 |
| 12-09 06:29 | +15 | ETH | DOWN | 0.54 | open |  |
| 12-09 06:29 | +10 | ETH | DOWN | 0.54 | 0.66 | 0.86 |
| 12-09 06:29 | +5 | ETH | DOWN | 0.52 | 0.66 | 1.06 |
| 12-09 06:27 | +10 stop | ZEC | UP | 0.71 | 0.84 | 1.05 |
| 12-09 06:27 | +20 | ZEC | UP | 0.71 | 0.99 | 2.69 |
| 12-09 06:27 | +15 | ZEC | UP | 0.71 | 0.99 | 2.69 |
| 12-09 06:27 | +10 | ZEC | UP | 0.71 | 0.84 | 1.05 |
| 12-09 06:27 | +5 | ZEC | UP | 0.71 | 0.84 | 1.05 |
| 12-09 06:27 | +10 stop | ETH | DOWN | 0.60 | 0.78 | 1.50 |
| 12-09 06:27 | +20 | ETH | DOWN | 0.60 | open |  |
| 12-09 06:27 | +15 | ETH | DOWN | 0.60 | 0.78 | 1.50 |
| 12-09 06:27 | +10 | ETH | DOWN | 0.60 | 0.78 | 1.50 |
| 12-09 06:27 | +5 | ETH | DOWN | 0.59 | 0.78 | 1.60 |
| 12-09 06:26 | +10 stop | HYPE | DOWN | 0.61 | 0.36 | -2.84 |
| 12-09 06:26 | +10 | HYPE | DOWN | 0.61 | yes | -6.27 |
| 12-09 06:26 | +5 | HYPE | DOWN | 0.61 | yes | -6.27 |
| 12-09 06:26 | +10 stop | NEAR | DOWN | 0.68 | 0.87 | 1.68 |
| 12-09 06:25 | +10 stop | NEAR | UP | 0.48 | 0.63 | 1.15 |
| 12-09 06:25 | +10 stop | DOGE | DOWN | 0.57 | 0.42 | -1.86 |
| 12-09 06:25 | +20 | DOGE | DOWN | 0.57 | 0.86 | 2.63 |
| 12-09 06:25 | +15 | DOGE | DOWN | 0.57 | 0.86 | 2.63 |
| 12-09 06:25 | +10 | DOGE | DOWN | 0.57 | 0.86 | 2.63 |
| 12-09 06:25 | +5 | DOGE | DOWN | 0.57 | 0.66 | 0.56 |
| 12-09 06:25 | +10 stop | ETH | DOWN | 0.24 | 0.58 | 3.09 |
| 12-09 06:25 | +10 | ETH | DOWN | 0.24 | 0.58 | 3.09 |
| 12-09 06:25 | +10 stop | HYPE | DOWN | 0.39 | 0.60 | 1.76 |
| 12-09 06:24 | +10 stop | XRP | DOWN | 0.53 | 0.67 | 1.06 |
| 12-09 06:24 | +5 | XRP | DOWN | 0.53 | 0.67 | 1.06 |
| 12-09 06:23 | +10 stop | SOL | DOWN | 0.68 | 0.79 | 0.82 |
| 12-09 06:23 | +15 | SOL | DOWN | 0.69 | 0.84 | 1.25 |
| 12-09 06:23 | +5 | SOL | DOWN | 0.69 | 0.74 | 0.21 |
| 12-09 06:23 | +10 stop | ETH | UP | 0.53 | 0.32 | -2.44 |
| 12-09 06:23 | +5 | ETH | UP | 0.53 | 0.72 | 1.57 |
| 12-09 06:23 | +10 stop | DOGE | UP | 0.51 | 0.35 | -1.94 |
| 12-09 06:22 | +5 | XRP | UP | 0.59 | 0.68 | 0.57 |
| 12-09 06:22 | +5 | ETH | UP | 0.53 | 0.65 | 0.86 |
| 12-09 06:22 | +10 stop | HYPE | UP | 0.63 | 0.39 | -2.74 |
| 12-09 06:22 | +20 | HYPE | UP | 0.63 | 0.97 | 3.25 |
| 12-09 06:22 | +15 | HYPE | UP | 0.63 | 0.97 | 3.25 |

# Range-Scalp Bot

*Updated Sun Dec 13 09:15 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 85610 | 74669 | 10941 (214) | 4 | $-23131.06 | -4.3% |
| **+10¢** | 63566 | 50761 | 12805 (267) | 2 | $-21846.14 | -5.5% |
| **+15¢** | 53195 | 39407 | 13788 (336) | 2 | $-19777.81 | -5.9% |
| **+20¢** | 47329 | 32826 | 14503 (411) | 2 | $-17910.22 | -6.0% |
| **+10¢ (15¢ stop)** | 103818 | 103532 | 286 (174) | 0 | $-38135.50 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-13 09:11 | +10 stop | BTC | DOWN | 0.55 | 0.81 | 2.31 |
| 12-13 09:11 | +10 stop | XRP | UP | 0.65 | 0.37 | -3.13 |
| 12-13 09:10 | +10 stop | BTC | DOWN | 0.55 | 0.67 | 0.86 |
| 12-13 09:09 | +10 stop | HYPE | DOWN | 0.58 | 0.70 | 0.88 |
| 12-13 09:08 | +10 stop | NEAR | UP | 0.57 | 0.41 | -1.92 |
| 12-13 09:08 | +5 | BNB | DOWN | 0.61 | 0.69 | 0.48 |
| 12-13 09:08 | +10 stop | HYPE | UP | 0.54 | 0.36 | -2.15 |
| 12-13 09:07 | +5 | XRP | UP | 0.71 | open |  |
| 12-13 09:07 | +5 | BNB | DOWN | 0.53 | 0.65 | 0.86 |
| 12-13 09:07 | +20 | HYPE | DOWN | 0.55 | 0.93 | 3.58 |
| 12-13 09:07 | +15 | HYPE | DOWN | 0.55 | 0.70 | 1.17 |
| 12-13 09:07 | +10 stop | BNB | DOWN | 0.58 | 0.69 | 0.77 |
| 12-13 09:07 | +10 | BNB | DOWN | 0.58 | 0.69 | 0.77 |
| 12-13 09:07 | +5 | BNB | DOWN | 0.58 | 0.67 | 0.56 |
| 12-13 09:06 | +10 stop | NEAR | DOWN | 0.55 | 0.39 | -1.91 |
| 12-13 09:06 | +10 | NEAR | DOWN | 0.55 | 0.86 | 2.87 |
| 12-13 09:06 | +5 | NEAR | DOWN | 0.55 | 0.86 | 2.87 |
| 12-13 09:06 | +10 stop | XRP | UP | 0.61 | 0.72 | 0.78 |
| 12-13 09:06 | +5 | XRP | UP | 0.61 | 0.66 | 0.17 |
| 12-13 09:06 | +10 stop | BTC | DOWN | 0.54 | 0.65 | 0.76 |
| 12-13 09:06 | +10 | HYPE | DOWN | 0.62 | 0.93 | 2.89 |
| 12-13 09:06 | +10 stop | HYPE | DOWN | 0.64 | 0.43 | -2.44 |
| 12-13 09:05 | +10 stop | ETH | UP | 0.63 | 0.74 | 0.79 |
| 12-13 09:05 | +10 stop | NEAR | UP | 0.60 | 0.42 | -2.15 |
| 12-13 09:05 | +20 | NEAR | UP | 0.60 | no | -6.17 |
| 12-13 09:05 | +5 | NEAR | UP | 0.60 | 0.66 | 0.27 |
| 12-13 09:04 | +10 stop | ZEC | DOWN | 0.71 | 0.88 | 1.47 |
| 12-13 09:04 | +15 | ZEC | DOWN | 0.71 | 0.88 | 1.47 |
| 12-13 09:04 | +10 stop | DOGE | UP | 0.68 | 0.82 | 1.13 |
| 12-13 09:04 | +10 | DOGE | UP | 0.68 | 0.82 | 1.13 |
| 12-13 09:04 | +5 | DOGE | UP | 0.68 | 0.82 | 1.13 |
| 12-13 09:04 | +5 | BNB | DOWN | 0.61 | 0.66 | 0.17 |
| 12-13 09:03 | +10 stop | SOL | UP | 0.52 | 0.75 | 1.98 |
| 12-13 09:03 | +10 stop | HYPE | UP | 0.62 | 0.47 | -1.85 |
| 12-13 09:03 | +10 stop | XRP | UP | 0.58 | 0.71 | 0.97 |
| 12-13 09:03 | +10 stop | BTC | DOWN | 0.64 | 0.48 | -1.95 |
| 12-13 09:03 | +10 | BTC | DOWN | 0.64 | 0.81 | 1.42 |
| 12-13 09:03 | +5 | BTC | DOWN | 0.63 | 0.81 | 1.52 |
| 12-13 09:03 | +10 stop | NEAR | UP | 0.56 | 0.36 | -2.30 |
| 12-13 09:03 | +15 | NEAR | UP | 0.55 | no | -5.71 |

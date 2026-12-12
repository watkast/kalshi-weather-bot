# Range-Scalp Bot

*Updated Sat Dec 12 19:15 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 85304 | 74392 | 10912 (213) | 0 | $-23129.81 | -4.3% |
| **+10¢** | 63342 | 50577 | 12765 (266) | 0 | $-21817.25 | -5.5% |
| **+15¢** | 53011 | 39269 | 13742 (332) | 0 | $-19750.29 | -5.9% |
| **+20¢** | 47173 | 32722 | 14451 (408) | 0 | $-17844.76 | -6.0% |
| **+10¢ (15¢ stop)** | 103428 | 103145 | 283 (172) | 0 | $-37960.59 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-12 19:08 | +10 | HYPE | UP | 0.70 | 0.89 | 1.70 |
| 12-12 19:08 | +10 | ZEC | UP | 0.65 | 0.75 | 0.70 |
| 12-12 19:07 | +10 stop | BTC | UP | 0.60 | 0.74 | 1.09 |
| 12-12 19:07 | +10 stop | ZEC | UP | 0.66 | 0.78 | 0.91 |
| 12-12 19:07 | +5 | HYPE | UP | 0.64 | 0.74 | 0.69 |
| 12-12 19:06 | +10 stop | ETH | UP | 0.62 | 0.73 | 0.79 |
| 12-12 19:06 | +10 stop | SOL | UP | 0.63 | 0.75 | 0.89 |
| 12-12 19:06 | +5 | HYPE | UP | 0.51 | 0.62 | 0.75 |
| 12-12 19:05 | +10 stop | HYPE | UP | 0.63 | 0.74 | 0.81 |
| 12-12 19:05 | +10 stop | BNB | UP | 0.62 | 0.73 | 0.79 |
| 12-12 19:05 | +10 stop | DOGE | DOWN | 0.65 | 0.49 | -1.94 |
| 12-12 19:05 | +5 | DOGE | DOWN | 0.65 | yes | -6.66 |
| 12-12 19:04 | +5 | BTC | DOWN | 0.57 | yes | -5.88 |
| 12-12 19:04 | +15 | SOL | DOWN | 0.62 | yes | -6.37 |
| 12-12 19:04 | +10 stop | ZEC | DOWN | 0.59 | 0.39 | -2.34 |
| 12-12 19:04 | +5 | ZEC | DOWN | 0.59 | yes | -6.07 |
| 12-12 19:04 | +5 | NEAR | UP | 0.71 | 0.77 | 0.32 |
| 12-12 19:04 | +10 stop | HYPE | DOWN | 0.55 | 0.39 | -1.95 |
| 12-12 19:03 | +10 stop | BNB | DOWN | 0.56 | 0.38 | -2.15 |
| 12-12 19:03 | +10 | BNB | DOWN | 0.56 | yes | -5.78 |
| 12-12 19:03 | +10 stop | SOL | DOWN | 0.70 | 0.51 | -2.23 |
| 12-12 19:03 | +10 | SOL | DOWN | 0.70 | yes | -7.15 |
| 12-12 19:03 | +5 | SOL | DOWN | 0.70 | yes | -7.15 |
| 12-12 19:03 | +5 | BNB | DOWN | 0.54 | yes | -5.58 |
| 12-12 19:03 | +10 stop | BTC | DOWN | 0.57 | 0.37 | -2.35 |
| 12-12 19:03 | +20 | BTC | DOWN | 0.57 | yes | -5.88 |
| 12-12 19:03 | +15 | BTC | DOWN | 0.57 | yes | -5.88 |
| 12-12 19:03 | +10 | BTC | DOWN | 0.57 | yes | -5.88 |
| 12-12 19:03 | +5 | BTC | DOWN | 0.57 | 0.63 | 0.25 |
| 12-12 19:03 | +10 stop | ETH | DOWN | 0.58 | 0.41 | -2.05 |
| 12-12 19:03 | +20 | ETH | DOWN | 0.58 | yes | -5.98 |
| 12-12 19:03 | +15 | ETH | DOWN | 0.58 | yes | -5.98 |
| 12-12 19:03 | +10 | ETH | DOWN | 0.58 | yes | -5.98 |
| 12-12 19:03 | +5 | ETH | DOWN | 0.58 | yes | -5.98 |
| 12-12 19:03 | +5 | ZEC | DOWN | 0.61 | 0.66 | 0.17 |
| 12-12 19:03 | +10 stop | NEAR | DOWN | 0.48 | 0.27 | -2.42 |
| 12-12 19:03 | +10 | NEAR | DOWN | 0.48 | yes | -4.98 |
| 12-12 19:03 | +5 | NEAR | DOWN | 0.48 | 0.56 | 0.44 |
| 12-12 19:02 | +5 | DOGE | DOWN | 0.68 | 0.79 | 0.82 |
| 12-12 19:02 | +10 stop | DOGE | DOWN | 0.64 | 0.79 | 1.21 |

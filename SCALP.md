# Range-Scalp Bot

*Updated Sat Dec 12 17:12 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 85142 | 74261 | 10881 (213) | 3 | $-23016.47 | -4.3% |
| **+10¢** | 63229 | 50493 | 12736 (266) | 2 | $-21733.12 | -5.5% |
| **+15¢** | 52921 | 39209 | 13712 (332) | 2 | $-19661.54 | -5.9% |
| **+20¢** | 47093 | 32674 | 14419 (408) | 2 | $-17747.45 | -6.0% |
| **+10¢ (15¢ stop)** | 103246 | 102963 | 283 (172) | 0 | $-37865.83 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-12 17:08 | +10 stop | SOL | DOWN | 0.67 | 0.80 | 1.02 |
| 12-12 17:08 | +10 | HYPE | DOWN | 0.71 | 0.81 | 0.74 |
| 12-12 17:08 | +5 | HYPE | DOWN | 0.71 | 0.81 | 0.74 |
| 12-12 17:07 | +10 stop | BTC | DOWN | 0.65 | 0.75 | 0.70 |
| 12-12 17:07 | +10 stop | ETH | DOWN | 0.66 | 0.77 | 0.81 |
| 12-12 17:07 | +10 stop | ZEC | UP | 0.58 | 0.29 | -3.23 |
| 12-12 17:06 | +10 stop | BNB | DOWN | 0.69 | 0.82 | 1.07 |
| 12-12 17:06 | +20 | BNB | DOWN | 0.69 | 0.91 | 1.96 |
| 12-12 17:06 | +15 | BNB | DOWN | 0.69 | 0.91 | 1.96 |
| 12-12 17:06 | +10 | BNB | DOWN | 0.69 | 0.82 | 1.07 |
| 12-12 17:06 | +5 | BNB | DOWN | 0.69 | 0.74 | 0.24 |
| 12-12 17:06 | +20 | SOL | DOWN | 0.61 | 0.91 | 2.74 |
| 12-12 17:06 | +10 stop | HYPE | DOWN | 0.64 | 0.74 | 0.69 |
| 12-12 17:06 | +15 | HYPE | DOWN | 0.64 | 0.81 | 1.40 |
| 12-12 17:06 | +10 | HYPE | DOWN | 0.63 | 0.74 | 0.79 |
| 12-12 17:06 | +5 | HYPE | DOWN | 0.63 | 0.72 | 0.56 |
| 12-12 17:05 | +10 stop | ZEC | DOWN | 0.51 | 0.33 | -2.14 |
| 12-12 17:05 | +20 | ZEC | DOWN | 0.51 | 0.77 | 2.29 |
| 12-12 17:05 | +15 | ZEC | DOWN | 0.53 | 0.70 | 1.37 |
| 12-12 17:05 | +10 | ZEC | DOWN | 0.54 | 0.70 | 1.27 |
| 12-12 17:05 | +5 | ZEC | DOWN | 0.54 | 0.70 | 1.27 |
| 12-12 17:04 | +10 stop | BTC | DOWN | 0.69 | 0.53 | -1.93 |
| 12-12 17:04 | +10 stop | SOL | DOWN | 0.71 | 0.55 | -1.93 |
| 12-12 17:04 | +15 | SOL | DOWN | 0.71 | 0.91 | 1.76 |
| 12-12 17:04 | +10 | SOL | DOWN | 0.70 | 0.80 | 0.73 |
| 12-12 17:04 | +10 stop | ETH | DOWN | 0.62 | 0.47 | -1.85 |
| 12-12 17:03 | +10 stop | HYPE | DOWN | 0.64 | 0.74 | 0.69 |
| 12-12 17:03 | +20 | HYPE | DOWN | 0.64 | 0.90 | 2.36 |
| 12-12 17:03 | +15 | HYPE | DOWN | 0.64 | 0.79 | 1.21 |
| 12-12 17:03 | +10 | HYPE | DOWN | 0.64 | 0.74 | 0.69 |
| 12-12 17:03 | +5 | HYPE | DOWN | 0.64 | 0.69 | 0.18 |
| 12-12 17:03 | +10 stop | SOL | DOWN | 0.52 | 0.64 | 0.85 |
| 12-12 17:03 | +10 | SOL | DOWN | 0.52 | 0.64 | 0.85 |
| 12-12 17:03 | +5 | DOGE | DOWN | 0.64 | 0.72 | 0.48 |
| 12-12 17:03 | +5 | XRP | DOWN | 0.61 | 0.85 | 2.14 |
| 12-12 17:03 | +5 | ETH | UP | 0.61 | open |  |
| 12-12 17:02 | +5 | ETH | UP | 0.59 | 0.68 | 0.57 |
| 12-12 17:02 | +10 stop | BTC | UP | 0.63 | 0.43 | -2.35 |
| 12-12 17:02 | +20 | BTC | UP | 0.63 | open |  |
| 12-12 17:02 | +15 | BTC | UP | 0.63 | open |  |

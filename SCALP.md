# Range-Scalp Bot

*Updated Sat Dec 26 20:40 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 102023 | 89034 | 12989 (268) | 0 | $-27177.77 | -4.2% |
| **+10¢** | 75438 | 60217 | 15221 (327) | 0 | $-25893.99 | -5.5% |
| **+15¢** | 63104 | 46752 | 16352 (410) | 0 | $-23113.61 | -5.8% |
| **+20¢** | 56140 | 38926 | 17214 (509) | 0 | $-20822.44 | -5.9% |
| **+10¢ (15¢ stop)** | 122801 | 122435 | 366 (219) | 0 | $-43715.54 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-26 20:33 | +5 | HYPE | UP | 0.54 | 0.59 | 0.15 |
| 12-26 20:33 | +10 stop | HYPE | UP | 0.47 | 0.59 | 0.85 |
| 12-26 20:33 | +20 | HYPE | UP | 0.47 | 0.68 | 1.76 |
| 12-26 20:33 | +15 | HYPE | UP | 0.47 | 0.68 | 1.76 |
| 12-26 20:33 | +10 | HYPE | UP | 0.48 | 0.59 | 0.75 |
| 12-26 20:33 | +5 | HYPE | UP | 0.47 | 0.55 | 0.44 |
| 12-26 20:27 | +10 stop | HYPE | UP | 0.71 | 0.81 | 0.74 |
| 12-26 20:25 | +10 stop | SOL | UP | 0.63 | 0.79 | 1.31 |
| 12-26 20:25 | +5 | SOL | UP | 0.63 | 0.71 | 0.48 |
| 12-26 20:25 | +10 stop | ZEC | DOWN | 0.60 | 0.36 | -2.74 |
| 12-26 20:25 | +10 | ZEC | DOWN | 0.60 | 0.76 | 1.30 |
| 12-26 20:25 | +5 | ZEC | DOWN | 0.60 | 0.65 | 0.17 |
| 12-26 20:24 | +10 | BTC | UP | 0.67 | 0.85 | 1.55 |
| 12-26 20:24 | +5 | BTC | UP | 0.67 | 0.85 | 1.55 |
| 12-26 20:24 | +10 stop | NEAR | UP | 0.66 | 0.83 | 1.44 |
| 12-26 20:24 | +10 stop | DOGE | UP | 0.55 | 0.77 | 1.89 |
| 12-26 20:23 | +5 | HYPE | DOWN | 0.69 | 0.99 | 2.80 |
| 12-26 20:23 | +10 stop | ZEC | DOWN | 0.59 | 0.69 | 0.68 |
| 12-26 20:23 | +20 | ZEC | DOWN | 0.60 | 0.90 | 2.80 |
| 12-26 20:23 | +15 | ZEC | DOWN | 0.60 | 0.76 | 1.30 |
| 12-26 20:23 | +10 | ZEC | DOWN | 0.60 | 0.73 | 1.00 |
| 12-26 20:23 | +5 | ZEC | DOWN | 0.60 | 0.68 | 0.48 |
| 12-26 20:22 | +10 | BNB | DOWN | 0.67 | yes | -6.86 |
| 12-26 20:22 | +5 | BNB | DOWN | 0.67 | yes | -6.86 |
| 12-26 20:22 | +10 stop | NEAR | UP | 0.52 | 0.70 | 1.47 |
| 12-26 20:22 | +10 stop | HYPE | DOWN | 0.68 | 0.46 | -2.54 |
| 12-26 20:22 | +10 stop | SOL | DOWN | 0.56 | 0.32 | -2.74 |
| 12-26 20:22 | +10 stop | BNB | DOWN | 0.68 | 0.43 | -2.84 |
| 12-26 20:22 | +10 stop | DOGE | DOWN | 0.71 | 0.56 | -1.83 |
| 12-26 20:22 | +10 stop | ETH | UP | 0.66 | 0.78 | 0.91 |
| 12-26 20:22 | +15 | ETH | UP | 0.66 | 0.82 | 1.33 |
| 12-26 20:22 | +10 | ETH | UP | 0.66 | 0.78 | 0.91 |
| 12-26 20:22 | +5 | ETH | UP | 0.66 | 0.73 | 0.40 |
| 12-26 20:21 | +10 stop | HYPE | DOWN | 0.67 | 0.52 | -1.84 |
| 12-26 20:21 | +15 | HYPE | DOWN | 0.67 | 0.99 | 2.99 |
| 12-26 20:21 | +10 | HYPE | DOWN | 0.67 | 0.99 | 2.99 |
| 12-26 20:21 | +5 | HYPE | DOWN | 0.67 | 0.74 | 0.40 |
| 12-26 20:21 | +5 | BNB | DOWN | 0.62 | 0.67 | 0.17 |
| 12-26 20:21 | +10 stop | ZEC | DOWN | 0.65 | 0.80 | 1.22 |
| 12-26 20:21 | +5 | ZEC | DOWN | 0.65 | 0.73 | 0.50 |

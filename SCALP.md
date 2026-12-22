# Range-Scalp Bot

*Updated Tue Dec 22 08:29 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 95724 | 83501 | 12223 (251) | 1 | $-25699.75 | -4.3% |
| **+10¢** | 70893 | 56592 | 14301 (307) | 0 | $-24333.43 | -5.5% |
| **+15¢** | 59339 | 43956 | 15383 (391) | 0 | $-21800.11 | -5.9% |
| **+20¢** | 52765 | 36588 | 16177 (481) | 1 | $-19635.03 | -5.9% |
| **+10¢ (15¢ stop)** | 115565 | 115228 | 337 (202) | 0 | $-41738.21 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-22 08:21 | +5 | ZEC | DOWN | 0.52 | open |  |
| 12-22 08:21 | +10 stop | HYPE | UP | 0.63 | 0.73 | 0.70 |
| 12-22 08:21 | +5 | ZEC | DOWN | 0.49 | 0.54 | 0.14 |
| 12-22 08:20 | +10 stop | XRP | UP | 0.67 | 0.81 | 1.13 |
| 12-22 08:20 | +20 | XRP | UP | 0.67 | 0.91 | 2.14 |
| 12-22 08:20 | +15 | XRP | UP | 0.67 | 0.91 | 2.14 |
| 12-22 08:20 | +10 | XRP | UP | 0.67 | 0.81 | 1.13 |
| 12-22 08:20 | +5 | XRP | UP | 0.67 | 0.73 | 0.30 |
| 12-22 08:20 | +10 stop | ZEC | DOWN | 0.56 | 0.39 | -2.05 |
| 12-22 08:20 | +20 | ZEC | DOWN | 0.56 | open |  |
| 12-22 08:20 | +5 | ZEC | DOWN | 0.56 | 0.65 | 0.56 |
| 12-22 08:18 | +10 stop | HYPE | UP | 0.71 | 0.49 | -2.53 |
| 12-22 08:18 | +20 | HYPE | UP | 0.71 | 0.91 | 1.83 |
| 12-22 08:18 | +15 | HYPE | UP | 0.71 | 0.89 | 1.58 |
| 12-22 08:18 | +10 | HYPE | UP | 0.71 | 0.84 | 1.05 |
| 12-22 08:18 | +5 | HYPE | UP | 0.71 | 0.84 | 1.05 |
| 12-22 08:17 | +10 stop | ZEC | UP | 0.67 | 0.51 | -1.99 |
| 12-22 08:17 | +15 | ZEC | UP | 0.67 | 0.86 | 1.60 |
| 12-22 08:17 | +10 | ZEC | UP | 0.67 | 0.80 | 0.97 |
| 12-22 08:17 | +5 | ZEC | UP | 0.65 | 0.71 | 0.29 |
| 12-22 08:16 | +10 stop | ZEC | UP | 0.50 | 0.67 | 1.36 |
| 12-22 08:16 | +20 | ZEC | UP | 0.50 | 0.71 | 1.77 |
| 12-22 08:16 | +15 | ZEC | UP | 0.50 | 0.67 | 1.36 |
| 12-22 08:16 | +10 | ZEC | UP | 0.50 | 0.67 | 1.36 |
| 12-22 08:16 | +5 | ZEC | UP | 0.50 | 0.59 | 0.55 |
| 12-22 08:12 | +10 stop | ZEC | UP | 0.66 | 0.79 | 1.02 |
| 12-22 08:12 | +10 stop | XRP | DOWN | 0.45 | 0.60 | 1.15 |
| 12-22 08:09 | +10 stop | ZEC | DOWN | 0.53 | 0.37 | -1.95 |
| 12-22 08:09 | +5 | ZEC | DOWN | 0.52 | yes | -5.38 |
| 12-22 08:08 | +10 stop | ZEC | DOWN | 0.54 | 0.65 | 0.76 |
| 12-22 08:08 | +5 | ZEC | DOWN | 0.54 | 0.61 | 0.35 |
| 12-22 08:06 | +10 stop | DOGE | DOWN | 0.70 | 0.82 | 0.94 |
| 12-22 08:06 | +15 | DOGE | DOWN | 0.70 | 0.87 | 1.47 |
| 12-22 08:06 | +10 | DOGE | DOWN | 0.70 | 0.82 | 0.94 |
| 12-22 08:06 | +5 | DOGE | DOWN | 0.70 | 0.75 | 0.21 |
| 12-22 08:06 | +10 stop | XRP | DOWN | 0.68 | 0.86 | 1.55 |
| 12-22 08:05 | +5 | ZEC | DOWN | 0.53 | 0.61 | 0.45 |
| 12-22 08:04 | +10 stop | BNB | DOWN | 0.70 | 0.80 | 0.75 |
| 12-22 08:04 | +10 | BNB | DOWN | 0.69 | 0.80 | 0.83 |
| 12-22 08:04 | +5 | BNB | DOWN | 0.69 | 0.77 | 0.52 |

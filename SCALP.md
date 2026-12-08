# Range-Scalp Bot

*Updated Tue Dec 08 07:44 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 82293 | 71764 | 10529 (195) | 2 | $-22394.94 | -4.3% |
| **+10¢** | 61162 | 48842 | 12320 (243) | 2 | $-21171.54 | -5.5% |
| **+15¢** | 51219 | 37963 | 13256 (307) | 1 | $-19070.67 | -5.9% |
| **+20¢** | 45588 | 31640 | 13948 (382) | 1 | $-17274.35 | -6.0% |
| **+10¢ (15¢ stop)** | 99964 | 99702 | 262 (156) | 0 | $-36915.35 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-08 07:41 | +10 stop | ZEC | DOWN | 0.70 | 0.44 | -2.93 |
| 12-08 07:41 | +10 | ZEC | DOWN | 0.70 | open |  |
| 12-08 07:41 | +5 | ZEC | DOWN | 0.70 | open |  |
| 12-08 07:40 | +10 stop | NEAR | UP | 0.71 | 0.93 | 1.95 |
| 12-08 07:40 | +20 | NEAR | UP | 0.68 | 0.93 | 2.24 |
| 12-08 07:40 | +15 | NEAR | UP | 0.68 | 0.93 | 2.24 |
| 12-08 07:40 | +10 | NEAR | UP | 0.68 | 0.93 | 2.24 |
| 12-08 07:40 | +5 | NEAR | UP | 0.68 | 0.74 | 0.30 |
| 12-08 07:39 | +10 stop | DOGE | UP | 0.68 | 0.86 | 1.55 |
| 12-08 07:39 | +20 | DOGE | UP | 0.68 | 0.89 | 1.87 |
| 12-08 07:39 | +15 | DOGE | UP | 0.67 | 0.86 | 1.65 |
| 12-08 07:39 | +10 | DOGE | UP | 0.67 | 0.86 | 1.65 |
| 12-08 07:39 | +5 | DOGE | UP | 0.67 | 0.74 | 0.40 |
| 12-08 07:38 | +10 stop | HYPE | DOWN | 0.66 | 0.89 | 2.07 |
| 12-08 07:37 | +10 stop | NEAR | UP | 0.64 | 0.78 | 1.11 |
| 12-08 07:37 | +10 | NEAR | UP | 0.61 | 0.72 | 0.78 |
| 12-08 07:37 | +5 | NEAR | UP | 0.62 | 0.72 | 0.68 |
| 12-08 07:36 | +10 stop | ZEC | DOWN | 0.55 | 0.30 | -2.83 |
| 12-08 07:36 | +10 stop | XRP | UP | 0.64 | 0.77 | 1.01 |
| 12-08 07:36 | +10 stop | BNB | UP | 0.60 | 0.72 | 0.88 |
| 12-08 07:36 | +5 | SOL | UP | 0.65 | 0.74 | 0.60 |
| 12-08 07:36 | +10 stop | BTC | UP | 0.58 | 0.69 | 0.77 |
| 12-08 07:35 | +10 stop | XRP | DOWN | 0.52 | 0.64 | 0.85 |
| 12-08 07:35 | +5 | SOL | UP | 0.56 | 0.64 | 0.46 |
| 12-08 07:34 | +10 | DOGE | UP | 0.60 | 0.74 | 1.09 |
| 12-08 07:34 | +5 | DOGE | UP | 0.59 | 0.68 | 0.57 |
| 12-08 07:34 | +10 stop | BNB | UP | 0.68 | 0.52 | -1.94 |
| 12-08 07:33 | +10 stop | ETH | DOWN | 0.53 | 0.31 | -2.53 |
| 12-08 07:32 | +10 stop | XRP | DOWN | 0.69 | 0.49 | -2.33 |
| 12-08 07:32 | +10 stop | HYPE | DOWN | 0.58 | 0.70 | 0.87 |
| 12-08 07:32 | +10 stop | SOL | UP | 0.56 | 0.67 | 0.76 |
| 12-08 07:32 | +20 | SOL | UP | 0.56 | 0.77 | 1.84 |
| 12-08 07:32 | +15 | SOL | UP | 0.55 | 0.74 | 1.58 |
| 12-08 07:32 | +10 | SOL | UP | 0.55 | 0.67 | 0.86 |
| 12-08 07:32 | +5 | SOL | UP | 0.55 | 0.63 | 0.45 |
| 12-08 07:32 | +10 stop | BTC | UP | 0.65 | 0.49 | -1.94 |
| 12-08 07:32 | +20 | BTC | UP | 0.65 | 0.86 | 1.85 |
| 12-08 07:32 | +15 | BTC | UP | 0.66 | 0.86 | 1.75 |
| 12-08 07:32 | +10 | BTC | UP | 0.66 | 0.80 | 1.12 |
| 12-08 07:32 | +5 | BTC | UP | 0.66 | 0.73 | 0.40 |

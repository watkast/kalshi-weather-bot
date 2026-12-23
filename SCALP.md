# Range-Scalp Bot

*Updated Wed Dec 23 03:39 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 96857 | 84493 | 12364 (251) | 1 | $-26048.54 | -4.3% |
| **+10¢** | 71705 | 57241 | 14464 (307) | 2 | $-24643.95 | -5.5% |
| **+15¢** | 60024 | 44461 | 15563 (391) | 3 | $-22112.86 | -5.9% |
| **+20¢** | 53370 | 37000 | 16370 (481) | 4 | $-19968.50 | -6.0% |
| **+10¢ (15¢ stop)** | 116872 | 116530 | 342 (203) | 2 | $-42126.75 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-23 03:38 | +10 stop | BTC | UP | 0.62 | open |  |
| 12-23 03:38 | +10 | BTC | UP | 0.62 | open |  |
| 12-23 03:38 | +5 | BTC | UP | 0.62 | 0.69 | 0.38 |
| 12-23 03:37 | +10 stop | ZEC | DOWN | 0.64 | open |  |
| 12-23 03:37 | +5 | NEAR | UP | 0.60 | 0.70 | 0.68 |
| 12-23 03:36 | +10 stop | ZEC | DOWN | 0.53 | 0.65 | 0.86 |
| 12-23 03:35 | +10 stop | NEAR | UP | 0.65 | 0.75 | 0.70 |
| 12-23 03:35 | +10 | NEAR | UP | 0.65 | 0.75 | 0.70 |
| 12-23 03:35 | +5 | NEAR | UP | 0.65 | 0.70 | 0.19 |
| 12-23 03:33 | +10 stop | ZEC | UP | 0.63 | 0.40 | -2.64 |
| 12-23 03:32 | +5 | ETH | UP | 0.70 | 0.75 | 0.21 |
| 12-23 03:31 | +10 stop | BTC | UP | 0.71 | 0.82 | 0.84 |
| 12-23 03:31 | +20 | BTC | UP | 0.71 | open |  |
| 12-23 03:31 | +15 | BTC | UP | 0.71 | open |  |
| 12-23 03:31 | +10 | BTC | UP | 0.71 | 0.82 | 0.84 |
| 12-23 03:31 | +5 | BTC | UP | 0.70 | 0.75 | 0.21 |
| 12-23 03:30 | +10 stop | SOL | UP | 0.67 | 0.79 | 0.92 |
| 12-23 03:30 | +20 | SOL | UP | 0.68 | open |  |
| 12-23 03:30 | +15 | SOL | UP | 0.68 | 0.83 | 1.24 |
| 12-23 03:30 | +10 | SOL | UP | 0.68 | 0.79 | 0.82 |
| 12-23 03:30 | +5 | SOL | UP | 0.69 | 0.79 | 0.74 |
| 12-23 03:30 | +10 stop | ZEC | UP | 0.67 | 0.48 | -2.24 |
| 12-23 03:30 | +20 | ZEC | UP | 0.67 | open |  |
| 12-23 03:30 | +15 | ZEC | UP | 0.67 | open |  |
| 12-23 03:30 | +10 | ZEC | UP | 0.67 | open |  |
| 12-23 03:30 | +5 | ZEC | UP | 0.67 | open |  |
| 12-23 03:30 | +10 stop | BNB | UP | 0.65 | 0.83 | 1.54 |
| 12-23 03:30 | +20 | BNB | UP | 0.65 | 0.86 | 1.85 |
| 12-23 03:30 | +15 | BNB | UP | 0.65 | 0.83 | 1.54 |
| 12-23 03:30 | +10 | BNB | UP | 0.65 | 0.83 | 1.54 |
| 12-23 03:30 | +5 | BNB | UP | 0.65 | 0.70 | 0.19 |
| 12-23 03:30 | +10 stop | NEAR | UP | 0.69 | 0.79 | 0.73 |
| 12-23 03:30 | +20 | NEAR | UP | 0.69 | open |  |
| 12-23 03:30 | +15 | NEAR | UP | 0.69 | open |  |
| 12-23 03:30 | +10 | NEAR | UP | 0.69 | 0.79 | 0.73 |
| 12-23 03:30 | +5 | NEAR | UP | 0.69 | 0.78 | 0.62 |
| 12-23 03:30 | +10 stop | DOGE | UP | 0.66 | 0.77 | 0.81 |
| 12-23 03:30 | +20 | DOGE | UP | 0.66 | 0.88 | 1.96 |
| 12-23 03:30 | +15 | DOGE | UP | 0.66 | 0.84 | 1.54 |
| 12-23 03:30 | +10 | DOGE | UP | 0.66 | 0.77 | 0.81 |

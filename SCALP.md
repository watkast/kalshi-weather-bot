# Range-Scalp Bot

*Updated Sun Nov 29 00:26 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 75149 | 65576 | 9573 (172) | 3 | $-20108.71 | -4.3% |
| **+10¢** | 55979 | 44804 | 11175 (218) | 3 | $-18677.18 | -5.3% |
| **+15¢** | 46870 | 34834 | 12036 (276) | 3 | $-16729.40 | -5.7% |
| **+20¢** | 41699 | 29032 | 12667 (344) | 3 | $-15074.08 | -5.8% |
| **+10¢ (15¢ stop)** | 91455 | 91235 | 220 (136) | 0 | $-33763.77 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 11-29 00:25 | +10 stop | HYPE | UP | 0.54 | 0.28 | -2.93 |
| 11-29 00:24 | +10 stop | ZEC | UP | 0.59 | 0.75 | 1.32 |
| 11-29 00:24 | +15 | ZEC | UP | 0.59 | 0.75 | 1.32 |
| 11-29 00:24 | +10 | ZEC | UP | 0.58 | 0.68 | 0.66 |
| 11-29 00:24 | +5 | ZEC | UP | 0.58 | 0.68 | 0.66 |
| 11-29 00:23 | +10 stop | HYPE | DOWN | 0.67 | 0.49 | -2.18 |
| 11-29 00:20 | +10 stop | HYPE | UP | 0.63 | 0.45 | -2.15 |
| 11-29 00:19 | +10 stop | NEAR | DOWN | 0.62 | 0.84 | 1.93 |
| 11-29 00:19 | +5 | ZEC | UP | 0.65 | 0.78 | 1.01 |
| 11-29 00:19 | +5 | SOL | DOWN | 0.71 | 0.77 | 0.32 |
| 11-29 00:18 | +10 stop | HYPE | UP | 0.60 | 0.43 | -2.05 |
| 11-29 00:18 | +10 stop | NEAR | DOWN | 0.49 | 0.62 | 0.95 |
| 11-29 00:18 | +10 stop | SOL | DOWN | 0.58 | 0.72 | 1.07 |
| 11-29 00:18 | +20 | SOL | DOWN | 0.58 | 0.78 | 1.69 |
| 11-29 00:18 | +15 | SOL | DOWN | 0.58 | 0.73 | 1.18 |
| 11-29 00:18 | +10 | SOL | DOWN | 0.58 | 0.72 | 1.07 |
| 11-29 00:18 | +5 | SOL | DOWN | 0.58 | 0.64 | 0.25 |
| 11-29 00:17 | +10 stop | ETH | DOWN | 0.64 | 0.74 | 0.69 |
| 11-29 00:17 | +20 | ETH | DOWN | 0.64 | 0.85 | 1.84 |
| 11-29 00:17 | +15 | ETH | DOWN | 0.64 | 0.81 | 1.42 |
| 11-29 00:17 | +10 | ETH | DOWN | 0.64 | 0.74 | 0.69 |
| 11-29 00:17 | +5 | ETH | DOWN | 0.64 | 0.74 | 0.69 |
| 11-29 00:17 | +10 stop | BNB | DOWN | 0.67 | 0.79 | 0.92 |
| 11-29 00:17 | +10 | XRP | DOWN | 0.65 | 0.79 | 1.12 |
| 11-29 00:17 | +5 | XRP | DOWN | 0.65 | 0.74 | 0.60 |
| 11-29 00:17 | +10 stop | DOGE | DOWN | 0.67 | 0.77 | 0.71 |
| 11-29 00:17 | +20 | DOGE | DOWN | 0.67 | 0.89 | 1.97 |
| 11-29 00:17 | +15 | DOGE | DOWN | 0.67 | 0.82 | 1.23 |
| 11-29 00:17 | +10 | DOGE | DOWN | 0.67 | 0.77 | 0.71 |
| 11-29 00:17 | +5 | DOGE | DOWN | 0.67 | 0.73 | 0.30 |
| 11-29 00:17 | +5 | BTC | DOWN | 0.65 | 0.72 | 0.39 |
| 11-29 00:17 | +10 stop | XRP | DOWN | 0.66 | 0.79 | 1.02 |
| 11-29 00:17 | +20 | XRP | DOWN | 0.67 | 0.87 | 1.76 |
| 11-29 00:17 | +15 | XRP | DOWN | 0.58 | 0.74 | 1.28 |
| 11-29 00:17 | +10 | XRP | DOWN | 0.58 | 0.68 | 0.66 |
| 11-29 00:17 | +5 | XRP | DOWN | 0.58 | 0.68 | 0.66 |
| 11-29 00:16 | +10 stop | NEAR | UP | 0.55 | 0.39 | -1.95 |
| 11-29 00:16 | +20 | NEAR | UP | 0.55 | open |  |
| 11-29 00:16 | +15 | NEAR | UP | 0.55 | open |  |
| 11-29 00:16 | +10 | NEAR | UP | 0.55 | open |  |

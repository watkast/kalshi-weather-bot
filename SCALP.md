# Range-Scalp Bot

*Updated Wed Dec 23 02:38 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 96796 | 84443 | 12353 (251) | 3 | $-26002.38 | -4.3% |
| **+10¢** | 71662 | 57208 | 14454 (307) | 2 | $-24615.89 | -5.5% |
| **+15¢** | 59992 | 44440 | 15552 (391) | 3 | $-22077.91 | -5.9% |
| **+20¢** | 53339 | 36981 | 16358 (481) | 4 | $-19934.06 | -6.0% |
| **+10¢ (15¢ stop)** | 116804 | 116462 | 342 (203) | 2 | $-42107.55 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-23 02:38 | +10 stop | HYPE | UP | 0.68 | open |  |
| 12-23 02:37 | +10 | BNB | UP | 0.56 | 0.68 | 0.86 |
| 12-23 02:37 | +10 stop | DOGE | UP | 0.59 | 0.78 | 1.60 |
| 12-23 02:37 | +15 | DOGE | UP | 0.59 | 0.78 | 1.60 |
| 12-23 02:37 | +10 | DOGE | UP | 0.59 | 0.78 | 1.60 |
| 12-23 02:37 | +5 | DOGE | UP | 0.59 | 0.67 | 0.47 |
| 12-23 02:36 | +10 stop | BNB | UP | 0.69 | 0.85 | 1.36 |
| 12-23 02:36 | +10 stop | NEAR | UP | 0.66 | open |  |
| 12-23 02:36 | +10 stop | ZEC | DOWN | 0.63 | 0.46 | -2.04 |
| 12-23 02:36 | +10 stop | BNB | DOWN | 0.46 | 0.56 | 0.64 |
| 12-23 02:36 | +10 stop | ETH | DOWN | 0.37 | 0.56 | 1.55 |
| 12-23 02:36 | +10 stop | SOL | DOWN | 0.57 | 0.67 | 0.66 |
| 12-23 02:35 | +10 stop | NEAR | DOWN | 0.52 | 0.65 | 0.96 |
| 12-23 02:35 | +10 stop | BTC | DOWN | 0.52 | 0.66 | 1.06 |
| 12-23 02:35 | +5 | BTC | DOWN | 0.52 | 0.66 | 1.06 |
| 12-23 02:35 | +10 stop | XRP | DOWN | 0.70 | 0.47 | -2.63 |
| 12-23 02:35 | +5 | BNB | DOWN | 0.71 | open |  |
| 12-23 02:35 | +5 | XRP | DOWN | 0.70 | open |  |
| 12-23 02:35 | +5 | BNB | UP | 0.45 | 0.54 | 0.54 |
| 12-23 02:35 | +10 stop | SOL | UP | 0.55 | 0.37 | -2.15 |
| 12-23 02:35 | +15 | SOL | UP | 0.54 | 0.72 | 1.47 |
| 12-23 02:35 | +10 | SOL | UP | 0.54 | 0.72 | 1.47 |
| 12-23 02:35 | +5 | SOL | UP | 0.54 | 0.61 | 0.35 |
| 12-23 02:34 | +5 | NEAR | UP | 0.57 | 0.63 | 0.26 |
| 12-23 02:34 | +5 | XRP | UP | 0.51 | 0.56 | 0.14 |
| 12-23 02:34 | +5 | BNB | UP | 0.55 | 0.61 | 0.25 |
| 12-23 02:34 | +5 | ETH | UP | 0.63 | 0.74 | 0.79 |
| 12-23 02:34 | +10 stop | BTC | UP | 0.61 | 0.46 | -1.85 |
| 12-23 02:34 | +20 | BTC | UP | 0.61 | 0.84 | 2.03 |
| 12-23 02:34 | +15 | BTC | UP | 0.61 | 0.77 | 1.30 |
| 12-23 02:34 | +10 | BTC | UP | 0.61 | 0.77 | 1.30 |
| 12-23 02:34 | +5 | BTC | UP | 0.61 | 0.67 | 0.27 |
| 12-23 02:33 | +10 stop | XRP | UP | 0.59 | 0.40 | -2.24 |
| 12-23 02:33 | +20 | XRP | UP | 0.59 | 0.82 | 2.02 |
| 12-23 02:33 | +15 | XRP | UP | 0.59 | 0.74 | 1.19 |
| 12-23 02:33 | +10 | XRP | UP | 0.59 | 0.70 | 0.78 |
| 12-23 02:33 | +5 | XRP | UP | 0.59 | 0.66 | 0.37 |
| 12-23 02:32 | +10 stop | DOGE | DOWN | 0.60 | 0.43 | -2.05 |
| 12-23 02:32 | +20 | DOGE | DOWN | 0.58 | open |  |
| 12-23 02:32 | +15 | DOGE | DOWN | 0.58 | 0.76 | 1.49 |

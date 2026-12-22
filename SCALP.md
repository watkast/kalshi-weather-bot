# Range-Scalp Bot

*Updated Tue Dec 22 19:40 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 96318 | 84016 | 12302 (251) | 5 | $-25914.40 | -4.3% |
| **+10¢** | 71310 | 56919 | 14391 (307) | 5 | $-24543.15 | -5.5% |
| **+15¢** | 59691 | 44208 | 15483 (391) | 5 | $-22034.27 | -5.9% |
| **+20¢** | 53067 | 36781 | 16286 (481) | 5 | $-19919.09 | -6.0% |
| **+10¢ (15¢ stop)** | 116267 | 115925 | 342 (203) | 0 | $-41997.61 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-22 19:38 | +10 stop | BTC | UP | 0.68 | 0.95 | 2.47 |
| 12-22 19:38 | +15 | BTC | UP | 0.68 | 0.95 | 2.47 |
| 12-22 19:38 | +10 | BTC | UP | 0.67 | 0.95 | 2.57 |
| 12-22 19:38 | +5 | BTC | UP | 0.67 | 0.72 | 0.19 |
| 12-22 19:38 | +10 stop | HYPE | DOWN | 0.71 | 0.49 | -2.53 |
| 12-22 19:37 | +10 stop | XRP | DOWN | 0.59 | 0.20 | -4.19 |
| 12-22 19:37 | +10 stop | SOL | DOWN | 0.56 | 0.26 | -3.31 |
| 12-22 19:37 | +5 | SOL | DOWN | 0.55 | 0.63 | 0.45 |
| 12-22 19:36 | +10 | SOL | UP | 0.51 | 0.73 | 1.89 |
| 12-22 19:36 | +5 | SOL | UP | 0.50 | 0.60 | 0.65 |
| 12-22 19:36 | +10 stop | NEAR | UP | 0.65 | 0.80 | 1.22 |
| 12-22 19:36 | +10 stop | XRP | UP | 0.54 | 0.39 | -1.85 |
| 12-22 19:35 | +10 stop | SOL | UP | 0.57 | 0.39 | -2.13 |
| 12-22 19:35 | +10 stop | BNB | UP | 0.69 | 0.94 | 2.32 |
| 12-22 19:34 | +10 stop | HYPE | DOWN | 0.70 | 0.52 | -2.13 |
| 12-22 19:34 | +15 | HYPE | DOWN | 0.70 | open |  |
| 12-22 19:34 | +10 | HYPE | DOWN | 0.70 | open |  |
| 12-22 19:34 | +5 | HYPE | DOWN | 0.70 | open |  |
| 12-22 19:34 | +10 stop | ETH | UP | 0.66 | 0.79 | 1.02 |
| 12-22 19:34 | +10 stop | SOL | DOWN | 0.68 | 0.44 | -2.74 |
| 12-22 19:34 | +5 | BNB | DOWN | 0.66 | open |  |
| 12-22 19:33 | +10 stop | ETH | UP | 0.53 | 0.63 | 0.65 |
| 12-22 19:33 | +5 | NEAR | DOWN | 0.65 | open |  |
| 12-22 19:33 | +5 | HYPE | DOWN | 0.62 | 0.68 | 0.30 |
| 12-22 19:33 | +10 stop | BTC | UP | 0.59 | 0.72 | 0.98 |
| 12-22 19:33 | +20 | BTC | UP | 0.59 | 0.95 | 3.36 |
| 12-22 19:33 | +15 | BTC | UP | 0.59 | 0.78 | 1.60 |
| 12-22 19:33 | +10 | BTC | UP | 0.59 | 0.72 | 0.98 |
| 12-22 19:33 | +5 | BTC | UP | 0.59 | 0.72 | 0.98 |
| 12-22 19:33 | +5 | NEAR | DOWN | 0.63 | 0.69 | 0.28 |
| 12-22 19:32 | +10 stop | SOL | UP | 0.54 | 0.36 | -2.15 |
| 12-22 19:32 | +20 | SOL | UP | 0.54 | 0.80 | 2.30 |
| 12-22 19:32 | +15 | SOL | UP | 0.54 | 0.73 | 1.58 |
| 12-22 19:32 | +10 | SOL | UP | 0.54 | 0.65 | 0.76 |
| 12-22 19:32 | +5 | SOL | UP | 0.54 | 0.65 | 0.76 |
| 12-22 19:32 | +5 | HYPE | DOWN | 0.51 | 0.58 | 0.34 |
| 12-22 19:32 | +5 | ZEC | DOWN | 0.68 | 0.76 | 0.51 |
| 12-22 19:32 | +5 | XRP | DOWN | 0.63 | open |  |
| 12-22 19:32 | +5 | BNB | DOWN | 0.62 | 0.67 | 0.17 |
| 12-22 19:32 | +10 stop | HYPE | DOWN | 0.57 | 0.68 | 0.76 |

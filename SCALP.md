# Range-Scalp Bot

*Updated Wed Dec 30 15:29 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 107011 | 93371 | 13640 (282) | 3 | $-28647.32 | -4.3% |
| **+10¢** | 79107 | 63113 | 15994 (351) | 5 | $-27319.66 | -5.5% |
| **+15¢** | 66151 | 48958 | 17193 (441) | 6 | $-24501.94 | -5.9% |
| **+20¢** | 58869 | 40787 | 18082 (543) | 4 | $-22026.07 | -6.0% |
| **+10¢ (15¢ stop)** | 128691 | 128304 | 387 (232) | 0 | $-45482.74 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-30 15:28 | +5 | ETH | UP | 0.61 | 0.70 | 0.58 |
| 12-30 15:28 | +10 stop | ETH | UP | 0.71 | 0.29 | -4.50 |
| 12-30 15:28 | +5 | BTC | UP | 0.50 | 0.55 | 0.14 |
| 12-30 15:27 | +10 stop | BTC | UP | 0.56 | 0.21 | -3.80 |
| 12-30 15:27 | +15 | BTC | UP | 0.56 | open |  |
| 12-30 15:27 | +10 | BTC | UP | 0.56 | open |  |
| 12-30 15:27 | +5 | BTC | UP | 0.56 | 0.61 | 0.15 |
| 12-30 15:27 | +10 stop | SOL | UP | 0.62 | 0.43 | -2.25 |
| 12-30 15:27 | +20 | SOL | UP | 0.64 | open |  |
| 12-30 15:27 | +15 | SOL | UP | 0.61 | open |  |
| 12-30 15:27 | +10 | SOL | UP | 0.59 | open |  |
| 12-30 15:27 | +5 | SOL | UP | 0.66 | open |  |
| 12-30 15:26 | +15 | ETH | UP | 0.71 | open |  |
| 12-30 15:26 | +10 | ETH | UP | 0.71 | open |  |
| 12-30 15:26 | +5 | ETH | UP | 0.71 | 0.79 | 0.53 |
| 12-30 15:26 | +5 | HYPE | DOWN | 0.30 | 0.36 | 0.28 |
| 12-30 15:25 | +10 stop | HYPE | DOWN | 0.69 | 0.30 | -4.20 |
| 12-30 15:25 | +10 stop | XRP | UP | 0.71 | 0.91 | 1.81 |
| 12-30 15:25 | +10 stop | DOGE | UP | 0.55 | 0.88 | 3.04 |
| 12-30 15:25 | +10 stop | HYPE | UP | 0.65 | 0.44 | -2.44 |
| 12-30 15:24 | +10 | HYPE | UP | 0.62 | 0.79 | 1.41 |
| 12-30 15:24 | +10 stop | BTC | UP | 0.47 | 0.30 | -2.03 |
| 12-30 15:24 | +10 stop | ETH | UP | 0.53 | 0.36 | -2.05 |
| 12-30 15:24 | +10 stop | ZEC | DOWN | 0.60 | 0.71 | 0.79 |
| 12-30 15:24 | +15 | ZEC | DOWN | 0.59 | 0.81 | 1.92 |
| 12-30 15:24 | +10 | ZEC | DOWN | 0.60 | 0.71 | 0.79 |
| 12-30 15:24 | +5 | ZEC | DOWN | 0.60 | 0.71 | 0.79 |
| 12-30 15:23 | +10 stop | SOL | DOWN | 0.61 | 0.78 | 1.40 |
| 12-30 15:23 | +10 | SOL | DOWN | 0.61 | 0.78 | 1.40 |
| 12-30 15:23 | +5 | SOL | DOWN | 0.61 | 0.67 | 0.27 |
| 12-30 15:23 | +10 | HYPE | DOWN | 0.54 | 0.67 | 0.96 |
| 12-30 15:23 | +10 | ETH | DOWN | 0.55 | 0.74 | 1.58 |
| 12-30 15:23 | +5 | ETH | DOWN | 0.56 | 0.63 | 0.35 |
| 12-30 15:23 | +5 | HYPE | DOWN | 0.63 | 0.68 | 0.17 |
| 12-30 15:23 | +10 stop | BTC | DOWN | 0.56 | 0.40 | -1.95 |
| 12-30 15:23 | +10 stop | ETH | DOWN | 0.63 | 0.43 | -2.35 |
| 12-30 15:23 | +10 stop | HYPE | DOWN | 0.65 | 0.33 | -3.52 |
| 12-30 15:23 | +10 stop | XRP | UP | 0.69 | 0.83 | 1.15 |
| 12-30 15:22 | +10 stop | SOL | UP | 0.44 | 0.57 | 0.94 |
| 12-30 15:22 | +10 stop | ZEC | UP | 0.52 | 0.27 | -2.82 |

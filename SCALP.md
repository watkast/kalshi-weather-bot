# Range-Scalp Bot

*Updated Tue Dec 08 20:42 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 82644 | 72061 | 10583 (197) | 4 | $-22552.71 | -4.3% |
| **+10¢** | 61407 | 49015 | 12392 (245) | 4 | $-21413.18 | -5.5% |
| **+15¢** | 51426 | 38092 | 13334 (310) | 4 | $-19325.45 | -6.0% |
| **+20¢** | 45779 | 31752 | 14027 (385) | 4 | $-17504.09 | -6.1% |
| **+10¢ (15¢ stop)** | 100370 | 100107 | 263 (157) | 2 | $-37123.91 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-08 20:42 | +5 | SOL | UP | 0.69 | open |  |
| 12-08 20:41 | +10 stop | HYPE | UP | 0.68 | open |  |
| 12-08 20:41 | +5 | HYPE | UP | 0.68 | 0.77 | 0.61 |
| 12-08 20:41 | +10 stop | ZEC | UP | 0.55 | 0.69 | 1.07 |
| 12-08 20:41 | +20 | ZEC | UP | 0.55 | 0.76 | 1.79 |
| 12-08 20:41 | +15 | ZEC | UP | 0.55 | 0.76 | 1.79 |
| 12-08 20:41 | +10 | ZEC | UP | 0.55 | 0.69 | 1.07 |
| 12-08 20:41 | +5 | ZEC | UP | 0.55 | 0.69 | 1.07 |
| 12-08 20:41 | +10 stop | SOL | UP | 0.70 | open |  |
| 12-08 20:40 | +10 stop | ETH | UP | 0.62 | 0.74 | 0.89 |
| 12-08 20:40 | +10 | ETH | UP | 0.62 | 0.74 | 0.89 |
| 12-08 20:40 | +10 stop | XRP | UP | 0.58 | 0.41 | -2.05 |
| 12-08 20:39 | +10 | BTC | UP | 0.67 | 0.79 | 0.92 |
| 12-08 20:39 | +10 stop | BTC | UP | 0.63 | 0.79 | 1.31 |
| 12-08 20:38 | +5 | BTC | UP | 0.69 | 0.79 | 0.73 |
| 12-08 20:38 | +10 stop | SOL | UP | 0.70 | 0.50 | -2.33 |
| 12-08 20:38 | +15 | SOL | UP | 0.70 | open |  |
| 12-08 20:38 | +10 | SOL | UP | 0.70 | open |  |
| 12-08 20:38 | +5 | SOL | UP | 0.70 | 0.76 | 0.32 |
| 12-08 20:37 | +10 stop | BTC | UP | 0.52 | 0.64 | 0.85 |
| 12-08 20:37 | +10 stop | HYPE | DOWN | 0.68 | 0.40 | -3.13 |
| 12-08 20:36 | +5 | ETH | DOWN | 0.58 | open |  |
| 12-08 20:36 | +10 stop | ETH | DOWN | 0.58 | 0.34 | -2.74 |
| 12-08 20:36 | +5 | ETH | DOWN | 0.54 | 0.60 | 0.25 |
| 12-08 20:35 | +10 stop | SOL | UP | 0.57 | 0.74 | 1.38 |
| 12-08 20:35 | +20 | SOL | UP | 0.57 | open |  |
| 12-08 20:35 | +15 | SOL | UP | 0.57 | 0.74 | 1.38 |
| 12-08 20:35 | +10 | SOL | UP | 0.57 | 0.74 | 1.38 |
| 12-08 20:35 | +5 | SOL | UP | 0.57 | 0.64 | 0.35 |
| 12-08 20:35 | +10 stop | XRP | UP | 0.71 | 0.50 | -2.42 |
| 12-08 20:35 | +20 | XRP | UP | 0.71 | open |  |
| 12-08 20:35 | +15 | XRP | UP | 0.71 | open |  |
| 12-08 20:35 | +10 stop | HYPE | DOWN | 0.63 | 0.48 | -1.85 |
| 12-08 20:35 | +15 | HYPE | DOWN | 0.63 | open |  |
| 12-08 20:35 | +10 | HYPE | DOWN | 0.65 | open |  |
| 12-08 20:35 | +5 | HYPE | DOWN | 0.65 | 0.71 | 0.31 |
| 12-08 20:35 | +10 stop | ZEC | DOWN | 0.69 | 0.80 | 0.83 |
| 12-08 20:35 | +15 | ZEC | DOWN | 0.69 | 0.84 | 1.25 |
| 12-08 20:35 | +10 | ZEC | DOWN | 0.69 | 0.80 | 0.83 |
| 12-08 20:35 | +5 | ZEC | DOWN | 0.69 | 0.77 | 0.52 |

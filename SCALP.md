# Range-Scalp Bot

*Updated Tue Dec 08 21:54 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 82729 | 72137 | 10592 (197) | 0 | $-22560.11 | -4.3% |
| **+10¢** | 61470 | 49066 | 12404 (245) | 0 | $-21426.36 | -5.5% |
| **+15¢** | 51481 | 38134 | 13347 (310) | 0 | $-19340.55 | -6.0% |
| **+20¢** | 45828 | 31787 | 14041 (385) | 3 | $-17521.56 | -6.1% |
| **+10¢ (15¢ stop)** | 100484 | 100221 | 263 (157) | 0 | $-37176.34 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-08 21:50 | +10 stop | ZEC | DOWN | 0.60 | 0.70 | 0.68 |
| 12-08 21:49 | +10 stop | HYPE | DOWN | 0.71 | 0.84 | 1.05 |
| 12-08 21:49 | +15 | HYPE | DOWN | 0.71 | 0.87 | 1.37 |
| 12-08 21:49 | +10 | HYPE | DOWN | 0.71 | 0.84 | 1.05 |
| 12-08 21:49 | +5 | HYPE | DOWN | 0.71 | 0.80 | 0.63 |
| 12-08 21:49 | +10 stop | NEAR | DOWN | 0.64 | 0.80 | 1.27 |
| 12-08 21:49 | +20 | NEAR | DOWN | 0.64 | 0.85 | 1.80 |
| 12-08 21:49 | +15 | NEAR | DOWN | 0.64 | 0.80 | 1.27 |
| 12-08 21:49 | +10 | NEAR | DOWN | 0.64 | 0.80 | 1.27 |
| 12-08 21:49 | +5 | NEAR | DOWN | 0.64 | 0.73 | 0.55 |
| 12-08 21:48 | +10 stop | ETH | DOWN | 0.65 | 0.76 | 0.81 |
| 12-08 21:48 | +15 | ETH | DOWN | 0.65 | 0.80 | 1.22 |
| 12-08 21:48 | +10 | ETH | DOWN | 0.65 | 0.76 | 0.81 |
| 12-08 21:48 | +5 | ETH | DOWN | 0.65 | 0.76 | 0.81 |
| 12-08 21:48 | +10 stop | BTC | DOWN | 0.67 | 0.77 | 0.71 |
| 12-08 21:48 | +10 | BTC | DOWN | 0.67 | 0.77 | 0.71 |
| 12-08 21:48 | +10 stop | ZEC | DOWN | 0.69 | 0.52 | -2.03 |
| 12-08 21:48 | +20 | ZEC | DOWN | 0.68 | open |  |
| 12-08 21:48 | +15 | ZEC | DOWN | 0.68 | 0.83 | 1.24 |
| 12-08 21:48 | +10 | ZEC | DOWN | 0.66 | 0.77 | 0.81 |
| 12-08 21:48 | +5 | ZEC | DOWN | 0.66 | 0.71 | 0.19 |
| 12-08 21:47 | +10 stop | SOL | DOWN | 0.70 | 0.80 | 0.73 |
| 12-08 21:47 | +20 | SOL | DOWN | 0.70 | open |  |
| 12-08 21:47 | +15 | SOL | DOWN | 0.70 | 0.86 | 1.36 |
| 12-08 21:47 | +10 | SOL | DOWN | 0.70 | 0.80 | 0.73 |
| 12-08 21:47 | +5 | SOL | DOWN | 0.70 | 0.75 | 0.21 |
| 12-08 21:46 | +5 | BTC | DOWN | 0.70 | 0.77 | 0.42 |
| 12-08 21:46 | +10 stop | XRP | DOWN | 0.71 | 0.83 | 0.95 |
| 12-08 21:46 | +20 | XRP | DOWN | 0.71 | open |  |
| 12-08 21:46 | +15 | XRP | DOWN | 0.71 | 0.86 | 1.26 |
| 12-08 21:46 | +10 | XRP | DOWN | 0.71 | 0.83 | 0.95 |
| 12-08 21:46 | +5 | XRP | DOWN | 0.71 | 0.77 | 0.32 |
| 12-08 21:46 | +10 stop | HYPE | DOWN | 0.61 | 0.72 | 0.81 |
| 12-08 21:46 | +20 | HYPE | DOWN | 0.61 | 0.84 | 2.06 |
| 12-08 21:46 | +15 | HYPE | DOWN | 0.61 | 0.78 | 1.43 |
| 12-08 21:46 | +10 | HYPE | DOWN | 0.61 | 0.72 | 0.81 |
| 12-08 21:46 | +5 | HYPE | DOWN | 0.61 | 0.67 | 0.30 |
| 12-08 21:46 | +10 stop | BTC | DOWN | 0.61 | 0.71 | 0.68 |
| 12-08 21:46 | +20 | BTC | DOWN | 0.61 | 0.81 | 1.72 |
| 12-08 21:46 | +15 | BTC | DOWN | 0.61 | 0.77 | 1.30 |

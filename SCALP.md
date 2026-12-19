# Range-Scalp Bot

*Updated Sat Dec 19 21:48 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 92181 | 80405 | 11776 (237) | 3 | $-24807.02 | -4.3% |
| **+10¢** | 68347 | 54569 | 13778 (294) | 4 | $-23413.79 | -5.5% |
| **+15¢** | 57212 | 42383 | 14829 (375) | 7 | $-21048.97 | -5.9% |
| **+20¢** | 50904 | 35311 | 15593 (459) | 8 | $-18957.98 | -5.9% |
| **+10¢ (15¢ stop)** | 111452 | 111133 | 319 (192) | 4 | $-40389.52 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-19 21:48 | +5 | HYPE | UP | 0.59 | 0.67 | 0.47 |
| 12-19 21:48 | +5 | BTC | UP | 0.70 | open |  |
| 12-19 21:48 | +10 stop | SOL | UP | 0.68 | open |  |
| 12-19 21:48 | +10 | SOL | UP | 0.68 | open |  |
| 12-19 21:48 | +5 | SOL | UP | 0.68 | open |  |
| 12-19 21:48 | +10 stop | ZEC | DOWN | 0.62 | 0.75 | 0.99 |
| 12-19 21:48 | +20 | ZEC | DOWN | 0.62 | open |  |
| 12-19 21:48 | +15 | ZEC | DOWN | 0.62 | open |  |
| 12-19 21:48 | +10 | ZEC | DOWN | 0.62 | 0.75 | 0.99 |
| 12-19 21:48 | +5 | ZEC | DOWN | 0.60 | 0.75 | 1.19 |
| 12-19 21:48 | +10 stop | NEAR | UP | 0.45 | 0.55 | 0.64 |
| 12-19 21:48 | +10 | NEAR | UP | 0.45 | 0.55 | 0.64 |
| 12-19 21:48 | +10 stop | XRP | UP | 0.65 | open |  |
| 12-19 21:48 | +15 | XRP | UP | 0.63 | open |  |
| 12-19 21:48 | +10 | XRP | UP | 0.63 | open |  |
| 12-19 21:47 | +5 | NEAR | UP | 0.58 | 0.68 | 0.66 |
| 12-19 21:46 | +5 | XRP | UP | 0.71 | open |  |
| 12-19 21:46 | +10 stop | HYPE | UP | 0.67 | open |  |
| 12-19 21:46 | +20 | HYPE | UP | 0.67 | open |  |
| 12-19 21:46 | +15 | HYPE | UP | 0.67 | open |  |
| 12-19 21:46 | +10 | HYPE | UP | 0.67 | open |  |
| 12-19 21:46 | +5 | HYPE | UP | 0.67 | 0.74 | 0.40 |
| 12-19 21:46 | +5 | NEAR | UP | 0.60 | 0.65 | 0.20 |
| 12-19 21:45 | +10 stop | NEAR | UP | 0.57 | 0.68 | 0.76 |
| 12-19 21:45 | +20 | NEAR | UP | 0.57 | open |  |
| 12-19 21:45 | +15 | NEAR | UP | 0.57 | open |  |
| 12-19 21:45 | +10 | NEAR | UP | 0.57 | 0.68 | 0.76 |
| 12-19 21:45 | +5 | NEAR | UP | 0.57 | 0.62 | 0.15 |
| 12-19 21:45 | +10 stop | SOL | UP | 0.66 | 0.76 | 0.71 |
| 12-19 21:45 | +20 | SOL | UP | 0.66 | open |  |
| 12-19 21:45 | +15 | SOL | UP | 0.66 | open |  |
| 12-19 21:45 | +10 | SOL | UP | 0.66 | 0.76 | 0.71 |
| 12-19 21:45 | +5 | SOL | UP | 0.66 | 0.71 | 0.19 |
| 12-19 21:45 | +10 stop | ETH | UP | 0.62 | 0.74 | 0.89 |
| 12-19 21:45 | +20 | ETH | UP | 0.62 | open |  |
| 12-19 21:45 | +15 | ETH | UP | 0.62 | open |  |
| 12-19 21:45 | +10 | ETH | UP | 0.62 | 0.74 | 0.89 |
| 12-19 21:45 | +5 | ETH | UP | 0.61 | 0.74 | 0.99 |
| 12-19 21:45 | +10 stop | XRP | UP | 0.58 | 0.71 | 0.97 |
| 12-19 21:45 | +20 | XRP | UP | 0.58 | open |  |

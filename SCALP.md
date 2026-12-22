# Range-Scalp Bot

*Updated Tue Dec 22 10:53 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 95913 | 83669 | 12244 (251) | 6 | $-25742.76 | -4.3% |
| **+10¢** | 71014 | 56689 | 14325 (307) | 7 | $-24382.32 | -5.5% |
| **+15¢** | 59441 | 44033 | 15408 (391) | 9 | $-21832.31 | -5.9% |
| **+20¢** | 52853 | 36649 | 16204 (481) | 9 | $-19673.14 | -5.9% |
| **+10¢ (15¢ stop)** | 115779 | 115442 | 337 (202) | 6 | $-41816.42 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-22 10:53 | +10 stop | DOGE | UP | 0.52 | open |  |
| 12-22 10:52 | +10 stop | ETH | UP | 0.64 | open |  |
| 12-22 10:52 | +10 stop | BNB | DOWN | 0.63 | open |  |
| 12-22 10:51 | +10 stop | HYPE | DOWN | 0.71 | open |  |
| 12-22 10:51 | +10 | HYPE | DOWN | 0.71 | open |  |
| 12-22 10:51 | +5 | HYPE | DOWN | 0.71 | 0.80 | 0.63 |
| 12-22 10:51 | +10 stop | ZEC | UP | 0.69 | 0.54 | -1.83 |
| 12-22 10:51 | +10 | SOL | DOWN | 0.60 | open |  |
| 12-22 10:50 | +10 stop | ZEC | DOWN | 0.41 | 0.57 | 1.25 |
| 12-22 10:50 | +10 stop | BNB | DOWN | 0.62 | 0.44 | -2.15 |
| 12-22 10:49 | +10 stop | DOGE | DOWN | 0.59 | 0.44 | -1.85 |
| 12-22 10:49 | +10 stop | ETH | UP | 0.59 | 0.70 | 0.78 |
| 12-22 10:49 | +5 | SOL | DOWN | 0.68 | open |  |
| 12-22 10:49 | +10 stop | ZEC | DOWN | 0.62 | 0.46 | -1.95 |
| 12-22 10:49 | +10 | ZEC | DOWN | 0.63 | open |  |
| 12-22 10:49 | +5 | ZEC | DOWN | 0.63 | open |  |
| 12-22 10:48 | +5 | SOL | DOWN | 0.63 | 0.68 | 0.17 |
| 12-22 10:48 | +10 stop | SOL | DOWN | 0.63 | open |  |
| 12-22 10:47 | +10 stop | ZEC | DOWN | 0.65 | 0.75 | 0.70 |
| 12-22 10:47 | +10 | ZEC | DOWN | 0.65 | 0.75 | 0.70 |
| 12-22 10:47 | +5 | ZEC | DOWN | 0.65 | 0.75 | 0.70 |
| 12-22 10:47 | +10 stop | XRP | DOWN | 0.62 | 0.73 | 0.79 |
| 12-22 10:47 | +10 stop | BNB | UP | 0.60 | 0.45 | -1.85 |
| 12-22 10:47 | +10 stop | BTC | UP | 0.63 | open |  |
| 12-22 10:47 | +10 stop | DOGE | UP | 0.65 | 0.45 | -2.34 |
| 12-22 10:47 | +20 | DOGE | UP | 0.65 | open |  |
| 12-22 10:47 | +15 | DOGE | UP | 0.64 | open |  |
| 12-22 10:47 | +10 | DOGE | UP | 0.64 | open |  |
| 12-22 10:47 | +5 | DOGE | UP | 0.65 | open |  |
| 12-22 10:46 | +5 | SOL | DOWN | 0.58 | 0.64 | 0.25 |
| 12-22 10:46 | +10 stop | XRP | DOWN | 0.69 | 0.51 | -2.12 |
| 12-22 10:46 | +20 | XRP | DOWN | 0.68 | open |  |
| 12-22 10:46 | +15 | XRP | DOWN | 0.69 | open |  |
| 12-22 10:46 | +10 | XRP | DOWN | 0.68 | 0.82 | 1.13 |
| 12-22 10:46 | +5 | XRP | DOWN | 0.68 | 0.73 | 0.20 |
| 12-22 10:46 | +10 stop | SOL | DOWN | 0.62 | 0.47 | -1.85 |
| 12-22 10:46 | +20 | SOL | DOWN | 0.62 | open |  |
| 12-22 10:46 | +15 | SOL | DOWN | 0.62 | open |  |
| 12-22 10:46 | +10 | SOL | DOWN | 0.62 | 0.72 | 0.68 |
| 12-22 10:46 | +5 | SOL | DOWN | 0.62 | 0.69 | 0.38 |

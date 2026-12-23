# Range-Scalp Bot

*Updated Wed Dec 23 19:54 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 97692 | 85228 | 12464 (251) | 3 | $-26258.75 | -4.3% |
| **+10¢** | 72310 | 57722 | 14588 (307) | 4 | $-24899.89 | -5.5% |
| **+15¢** | 60535 | 44850 | 15685 (391) | 4 | $-22249.03 | -5.9% |
| **+20¢** | 53828 | 37331 | 16497 (483) | 5 | $-20028.84 | -5.9% |
| **+10¢ (15¢ stop)** | 117831 | 117489 | 342 (203) | 2 | $-42383.86 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-23 19:54 | +10 stop | ETH | DOWN | 0.69 | 0.51 | -2.13 |
| 12-23 19:54 | +10 | ETH | DOWN | 0.69 | open |  |
| 12-23 19:54 | +5 | ETH | DOWN | 0.69 | open |  |
| 12-23 19:54 | +10 stop | XRP | DOWN | 0.66 | open |  |
| 12-23 19:54 | +10 | XRP | DOWN | 0.66 | open |  |
| 12-23 19:54 | +5 | XRP | DOWN | 0.66 | open |  |
| 12-23 19:54 | +10 stop | BTC | UP | 0.66 | 0.78 | 0.91 |
| 12-23 19:54 | +20 | BTC | UP | 0.66 | open |  |
| 12-23 19:54 | +15 | BTC | UP | 0.65 | open |  |
| 12-23 19:54 | +10 | BTC | UP | 0.65 | 0.78 | 1.01 |
| 12-23 19:54 | +5 | BTC | UP | 0.66 | 0.78 | 0.91 |
| 12-23 19:54 | +5 | ZEC | UP | 0.53 | 0.61 | 0.45 |
| 12-23 19:53 | +10 stop | ETH | UP | 0.44 | 0.65 | 1.76 |
| 12-23 19:53 | +10 stop | XRP | DOWN | 0.43 | 0.61 | 1.45 |
| 12-23 19:53 | +20 | XRP | DOWN | 0.45 | open |  |
| 12-23 19:53 | +15 | XRP | DOWN | 0.47 | 0.63 | 1.25 |
| 12-23 19:53 | +10 | XRP | DOWN | 0.47 | 0.61 | 1.05 |
| 12-23 19:53 | +5 | XRP | DOWN | 0.47 | 0.61 | 1.05 |
| 12-23 19:52 | +5 | ZEC | UP | 0.65 | 0.70 | 0.19 |
| 12-23 19:51 | +5 | BTC | UP | 0.59 | 0.67 | 0.47 |
| 12-23 19:51 | +10 stop | ZEC | UP | 0.68 | open |  |
| 12-23 19:51 | +20 | ZEC | UP | 0.68 | open |  |
| 12-23 19:51 | +15 | ZEC | UP | 0.68 | open |  |
| 12-23 19:51 | +10 | ZEC | UP | 0.68 | open |  |
| 12-23 19:51 | +5 | ZEC | UP | 0.68 | 0.77 | 0.61 |
| 12-23 19:50 | +10 stop | HYPE | DOWN | 0.66 | 0.78 | 0.91 |
| 12-23 19:50 | +10 stop | DOGE | UP | 0.70 | 0.80 | 0.74 |
| 12-23 19:49 | +10 stop | ETH | DOWN | 0.69 | 0.52 | -2.03 |
| 12-23 19:49 | +5 | BNB | UP | 0.66 | 0.76 | 0.71 |
| 12-23 19:49 | +10 stop | ZEC | UP | 0.67 | 0.78 | 0.81 |
| 12-23 19:49 | +10 | ZEC | UP | 0.67 | 0.78 | 0.81 |
| 12-23 19:49 | +5 | ZEC | UP | 0.67 | 0.78 | 0.81 |
| 12-23 19:49 | +5 | BNB | UP | 0.57 | 0.62 | 0.15 |
| 12-23 19:48 | +5 | SOL | UP | 0.59 | 0.67 | 0.47 |
| 12-23 19:48 | +10 stop | HYPE | DOWN | 0.69 | 0.46 | -2.63 |
| 12-23 19:48 | +10 | HYPE | DOWN | 0.69 | 0.91 | 1.98 |
| 12-23 19:48 | +5 | HYPE | DOWN | 0.69 | 0.78 | 0.62 |
| 12-23 19:48 | +5 | ZEC | UP | 0.57 | 0.63 | 0.25 |
| 12-23 19:48 | +10 stop | NEAR | UP | 0.60 | 0.75 | 1.19 |
| 12-23 19:48 | +10 | NEAR | UP | 0.60 | 0.75 | 1.19 |

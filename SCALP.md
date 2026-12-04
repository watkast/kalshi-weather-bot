# Range-Scalp Bot

*Updated Fri Dec 04 23:39 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 79048 | 68960 | 10088 (177) | 2 | $-21385.21 | -4.3% |
| **+10¢** | 58790 | 46984 | 11806 (223) | 2 | $-20190.87 | -5.5% |
| **+15¢** | 49243 | 36533 | 12710 (284) | 2 | $-18143.88 | -5.9% |
| **+20¢** | 43822 | 30444 | 13378 (357) | 3 | $-16445.34 | -6.0% |
| **+10¢ (15¢ stop)** | 96139 | 95903 | 236 (139) | 1 | $-35651.95 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-04 23:39 | +10 stop | SOL | UP | 0.61 | open |  |
| 12-04 23:38 | +5 | BTC | UP | 0.71 | 0.76 | 0.22 |
| 12-04 23:38 | +5 | ETH | UP | 0.61 | 0.67 | 0.27 |
| 12-04 23:38 | +10 stop | BNB | UP | 0.54 | 0.84 | 2.72 |
| 12-04 23:38 | +5 | BNB | UP | 0.54 | 0.62 | 0.45 |
| 12-04 23:37 | +10 stop | SOL | DOWN | 0.66 | 0.83 | 1.44 |
| 12-04 23:36 | +10 stop | BTC | UP | 0.70 | 0.94 | 2.15 |
| 12-04 23:35 | +5 | HYPE | DOWN | 0.64 | 0.73 | 0.59 |
| 12-04 23:35 | +10 stop | NEAR | DOWN | 0.64 | 0.75 | 0.79 |
| 12-04 23:35 | +5 | ETH | UP | 0.67 | 0.72 | 0.19 |
| 12-04 23:35 | +5 | DOGE | UP | 0.69 | 0.81 | 0.90 |
| 12-04 23:35 | +10 stop | SOL | DOWN | 0.60 | 0.70 | 0.68 |
| 12-04 23:35 | +10 stop | DOGE | UP | 0.69 | 0.81 | 0.94 |
| 12-04 23:35 | +10 | DOGE | UP | 0.70 | 0.81 | 0.84 |
| 12-04 23:35 | +5 | ETH | UP | 0.55 | 0.64 | 0.55 |
| 12-04 23:35 | +5 | HYPE | DOWN | 0.56 | 0.66 | 0.62 |
| 12-04 23:34 | +5 | HYPE | DOWN | 0.60 | 0.65 | 0.17 |
| 12-04 23:33 | +10 stop | ZEC | DOWN | 0.69 | 0.81 | 0.94 |
| 12-04 23:33 | +20 | ZEC | DOWN | 0.69 | 0.91 | 1.98 |
| 12-04 23:33 | +15 | ZEC | DOWN | 0.69 | 0.84 | 1.25 |
| 12-04 23:33 | +10 | ZEC | DOWN | 0.69 | 0.81 | 0.94 |
| 12-04 23:33 | +5 | ZEC | DOWN | 0.69 | 0.75 | 0.31 |
| 12-04 23:33 | +10 stop | BNB | UP | 0.55 | 0.70 | 1.17 |
| 12-04 23:33 | +10 stop | NEAR | UP | 0.64 | 0.49 | -1.85 |
| 12-04 23:32 | +10 stop | HYPE | DOWN | 0.67 | 0.77 | 0.71 |
| 12-04 23:32 | +5 | HYPE | DOWN | 0.67 | 0.73 | 0.30 |
| 12-04 23:32 | +5 | SOL | UP | 0.65 | open |  |
| 12-04 23:31 | +10 stop | NEAR | UP | 0.63 | 0.48 | -1.85 |
| 12-04 23:31 | +20 | NEAR | UP | 0.63 | open |  |
| 12-04 23:31 | +15 | NEAR | UP | 0.63 | open |  |
| 12-04 23:31 | +10 | NEAR | UP | 0.63 | open |  |
| 12-04 23:31 | +5 | NEAR | UP | 0.63 | open |  |
| 12-04 23:31 | +10 stop | HYPE | UP | 0.49 | 0.60 | 0.75 |
| 12-04 23:31 | +20 | HYPE | UP | 0.49 | open |  |
| 12-04 23:31 | +15 | HYPE | UP | 0.51 | 0.66 | 1.16 |
| 12-04 23:31 | +10 | HYPE | UP | 0.51 | 0.66 | 1.16 |
| 12-04 23:31 | +5 | HYPE | UP | 0.51 | 0.60 | 0.55 |
| 12-04 23:31 | +10 stop | BTC | UP | 0.71 | 0.53 | -2.13 |
| 12-04 23:31 | +20 | BTC | UP | 0.71 | 0.94 | 2.05 |
| 12-04 23:31 | +15 | BTC | UP | 0.71 | 0.94 | 2.05 |

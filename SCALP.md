# Range-Scalp Bot

*Updated Mon Dec 28 22:58 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 105054 | 91666 | 13388 (273) | 5 | $-28136.15 | -4.3% |
| **+10¢** | 77653 | 61964 | 15689 (334) | 5 | $-26862.28 | -5.5% |
| **+15¢** | 64942 | 48082 | 16860 (418) | 6 | $-24045.67 | -5.9% |
| **+20¢** | 57804 | 40066 | 17738 (519) | 6 | $-21620.09 | -6.0% |
| **+10¢ (15¢ stop)** | 126400 | 126031 | 369 (221) | 0 | $-44692.47 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-28 22:57 | +10 stop | NEAR | UP | 0.65 | 0.39 | -2.93 |
| 12-28 22:57 | +10 | NEAR | UP | 0.65 | 0.94 | 2.68 |
| 12-28 22:57 | +5 | NEAR | UP | 0.65 | 0.94 | 2.68 |
| 12-28 22:55 | +10 stop | NEAR | DOWN | 0.59 | 0.75 | 1.29 |
| 12-28 22:55 | +10 | NEAR | DOWN | 0.59 | 0.75 | 1.29 |
| 12-28 22:55 | +5 | NEAR | DOWN | 0.59 | 0.75 | 1.29 |
| 12-28 22:55 | +10 stop | BTC | DOWN | 0.57 | 0.74 | 1.38 |
| 12-28 22:55 | +10 stop | SOL | UP | 0.70 | 0.84 | 1.15 |
| 12-28 22:54 | +10 stop | HYPE | UP | 0.66 | 0.76 | 0.71 |
| 12-28 22:53 | +10 stop | HYPE | UP | 0.49 | 0.59 | 0.65 |
| 12-28 22:53 | +10 stop | NEAR | DOWN | 0.64 | 0.77 | 1.00 |
| 12-28 22:53 | +5 | NEAR | DOWN | 0.64 | 0.77 | 1.05 |
| 12-28 22:52 | +5 | ZEC | UP | 0.54 | 0.61 | 0.35 |
| 12-28 22:50 | +10 stop | ZEC | UP | 0.69 | 0.51 | -2.13 |
| 12-28 22:50 | +10 stop | HYPE | UP | 0.71 | 0.85 | 1.16 |
| 12-28 22:50 | +10 stop | SOL | UP | 0.66 | 0.80 | 1.12 |
| 12-28 22:50 | +5 | ZEC | UP | 0.69 | 0.76 | 0.42 |
| 12-28 22:50 | +5 | NEAR | DOWN | 0.55 | 0.60 | 0.15 |
| 12-28 22:50 | +5 | ZEC | DOWN | 0.39 | 0.67 | 2.47 |
| 12-28 22:50 | +5 | NEAR | DOWN | 0.60 | 0.65 | 0.17 |
| 12-28 22:49 | +5 | SOL | DOWN | 0.68 | open |  |
| 12-28 22:49 | +10 stop | ZEC | DOWN | 0.71 | 0.39 | -3.52 |
| 12-28 22:48 | +10 stop | HYPE | UP | 0.51 | 0.64 | 0.95 |
| 12-28 22:48 | +10 stop | XRP | DOWN | 0.67 | 0.46 | -2.44 |
| 12-28 22:48 | +10 | XRP | DOWN | 0.66 | open |  |
| 12-28 22:48 | +5 | SOL | DOWN | 0.58 | 0.67 | 0.56 |
| 12-28 22:48 | +10 stop | ETH | DOWN | 0.52 | 0.36 | -1.96 |
| 12-28 22:47 | +10 stop | NEAR | DOWN | 0.64 | 0.36 | -3.14 |
| 12-28 22:47 | +20 | NEAR | DOWN | 0.64 | open |  |
| 12-28 22:47 | +15 | NEAR | DOWN | 0.65 | open |  |
| 12-28 22:47 | +10 | NEAR | DOWN | 0.65 | 0.77 | 0.91 |
| 12-28 22:47 | +5 | NEAR | DOWN | 0.65 | 0.72 | 0.39 |
| 12-28 22:46 | +5 | HYPE | DOWN | 0.59 | open |  |
| 12-28 22:46 | +10 stop | SOL | DOWN | 0.62 | 0.44 | -2.15 |
| 12-28 22:46 | +20 | SOL | DOWN | 0.62 | open |  |
| 12-28 22:46 | +15 | SOL | DOWN | 0.62 | open |  |
| 12-28 22:46 | +10 | SOL | DOWN | 0.62 | open |  |
| 12-28 22:46 | +5 | SOL | DOWN | 0.62 | 0.67 | 0.17 |
| 12-28 22:46 | +10 stop | ETH | DOWN | 0.53 | 0.63 | 0.65 |
| 12-28 22:46 | +10 | ETH | DOWN | 0.54 | open |  |

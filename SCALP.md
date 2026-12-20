# Range-Scalp Bot

*Updated Sun Dec 20 02:43 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 92531 | 80715 | 11816 (241) | 2 | $-24847.79 | -4.3% |
| **+10¢** | 68600 | 54778 | 13822 (298) | 2 | $-23430.65 | -5.4% |
| **+15¢** | 57423 | 42551 | 14872 (381) | 4 | $-20987.26 | -5.8% |
| **+20¢** | 51079 | 35443 | 15636 (465) | 4 | $-18883.35 | -5.9% |
| **+10¢ (15¢ stop)** | 111874 | 111551 | 323 (194) | 1 | $-40550.20 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-20 02:43 | +10 stop | ZEC | UP | 0.60 | open |  |
| 12-20 02:43 | +10 | ZEC | UP | 0.60 | open |  |
| 12-20 02:43 | +5 | ZEC | UP | 0.59 | open |  |
| 12-20 02:42 | +10 stop | ZEC | DOWN | 0.44 | 0.69 | 2.17 |
| 12-20 02:41 | +10 stop | XRP | UP | 0.38 | 0.54 | 1.25 |
| 12-20 02:41 | +5 | XRP | UP | 0.38 | 0.54 | 1.27 |
| 12-20 02:41 | +10 stop | NEAR | UP | 0.50 | 0.24 | -2.91 |
| 12-20 02:41 | +15 | NEAR | UP | 0.50 | open |  |
| 12-20 02:41 | +5 | NEAR | UP | 0.50 | 0.59 | 0.55 |
| 12-20 02:41 | +10 stop | DOGE | UP | 0.46 | 0.67 | 1.76 |
| 12-20 02:41 | +10 | DOGE | UP | 0.46 | 0.67 | 1.76 |
| 12-20 02:41 | +5 | DOGE | UP | 0.46 | 0.67 | 1.76 |
| 12-20 02:39 | +10 stop | NEAR | UP | 0.57 | 0.68 | 0.76 |
| 12-20 02:39 | +15 | NEAR | UP | 0.57 | 0.75 | 1.48 |
| 12-20 02:39 | +5 | NEAR | UP | 0.57 | 0.66 | 0.56 |
| 12-20 02:39 | +10 stop | ZEC | UP | 0.65 | 0.77 | 0.93 |
| 12-20 02:39 | +10 stop | DOGE | DOWN | 0.57 | 0.67 | 0.66 |
| 12-20 02:39 | +15 | DOGE | DOWN | 0.57 | 0.87 | 2.74 |
| 12-20 02:39 | +10 | DOGE | DOWN | 0.57 | 0.67 | 0.66 |
| 12-20 02:39 | +5 | DOGE | DOWN | 0.57 | 0.67 | 0.66 |
| 12-20 02:38 | +10 stop | BTC | UP | 0.66 | 0.76 | 0.71 |
| 12-20 02:38 | +20 | BTC | UP | 0.66 | open |  |
| 12-20 02:38 | +15 | BTC | UP | 0.66 | 0.85 | 1.65 |
| 12-20 02:38 | +10 | BTC | UP | 0.66 | 0.76 | 0.71 |
| 12-20 02:38 | +5 | BTC | UP | 0.66 | 0.74 | 0.50 |
| 12-20 02:38 | +10 stop | ETH | UP | 0.71 | 0.25 | -4.89 |
| 12-20 02:38 | +10 stop | HYPE | UP | 0.65 | 0.81 | 1.33 |
| 12-20 02:38 | +10 stop | XRP | UP | 0.62 | 0.75 | 0.99 |
| 12-20 02:37 | +10 stop | SOL | DOWN | 0.55 | 0.38 | -2.05 |
| 12-20 02:37 | +10 stop | ZEC | UP | 0.48 | 0.58 | 0.64 |
| 12-20 02:37 | +5 | DOGE | DOWN | 0.66 | 0.71 | 0.19 |
| 12-20 02:36 | +5 | XRP | UP | 0.57 | 0.69 | 0.87 |
| 12-20 02:36 | +10 stop | HYPE | UP | 0.55 | 0.68 | 0.96 |
| 12-20 02:36 | +10 stop | SOL | UP | 0.53 | 0.31 | -2.53 |
| 12-20 02:36 | +5 | DOGE | DOWN | 0.54 | 0.61 | 0.35 |
| 12-20 02:35 | +10 stop | HYPE | DOWN | 0.63 | 0.47 | -1.93 |
| 12-20 02:35 | +5 | HYPE | DOWN | 0.63 | open |  |
| 12-20 02:35 | +10 stop | ETH | UP | 0.60 | 0.75 | 1.19 |
| 12-20 02:35 | +5 | BNB | DOWN | 0.63 | 0.68 | 0.17 |
| 12-20 02:35 | +10 stop | XRP | UP | 0.59 | 0.34 | -2.83 |

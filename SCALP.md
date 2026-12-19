# Range-Scalp Bot

*Updated Sat Dec 19 09:00 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 91361 | 79708 | 11653 (235) | 3 | $-24465.11 | -4.3% |
| **+10¢** | 67739 | 54108 | 13631 (292) | 4 | $-22999.43 | -5.4% |
| **+15¢** | 56707 | 42032 | 14675 (373) | 3 | $-20665.12 | -5.8% |
| **+20¢** | 50450 | 35026 | 15424 (457) | 4 | $-18510.93 | -5.9% |
| **+10¢ (15¢ stop)** | 110464 | 110154 | 310 (188) | 0 | $-40058.61 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-19 08:57 | +5 | DOGE | UP | 0.65 | 0.71 | 0.29 |
| 12-19 08:57 | +10 stop | DOGE | UP | 0.65 | 0.12 | -5.54 |
| 12-19 08:55 | +10 stop | ZEC | DOWN | 0.52 | 0.21 | -3.40 |
| 12-19 08:53 | +10 stop | DOGE | DOWN | 0.66 | 0.95 | 2.75 |
| 12-19 08:51 | +10 stop | ZEC | UP | 0.66 | 0.43 | -2.64 |
| 12-19 08:51 | +15 | ZEC | UP | 0.66 | 0.87 | 1.86 |
| 12-19 08:51 | +10 | ZEC | UP | 0.66 | 0.78 | 0.91 |
| 12-19 08:51 | +5 | ZEC | UP | 0.66 | 0.78 | 0.91 |
| 12-19 08:51 | +10 stop | NEAR | DOWN | 0.63 | 0.76 | 1.00 |
| 12-19 08:51 | +10 stop | DOGE | DOWN | 0.56 | 0.40 | -1.95 |
| 12-19 08:51 | +10 | XRP | UP | 0.70 | open |  |
| 12-19 08:51 | +5 | XRP | UP | 0.70 | open |  |
| 12-19 08:51 | +10 stop | XRP | UP | 0.71 | 0.52 | -2.23 |
| 12-19 08:50 | +10 stop | BTC | DOWN | 0.71 | 0.87 | 1.37 |
| 12-19 08:50 | +10 stop | BNB | UP | 0.48 | 0.30 | -2.13 |
| 12-19 08:49 | +10 stop | NEAR | UP | 0.63 | 0.46 | -2.05 |
| 12-19 08:49 | +5 | NEAR | UP | 0.61 | open |  |
| 12-19 08:48 | +5 | NEAR | DOWN | 0.46 | 0.62 | 1.26 |
| 12-19 08:48 | +5 | DOGE | UP | 0.63 | 0.69 | 0.28 |
| 12-19 08:48 | +10 stop | SOL | UP | 0.67 | 0.42 | -2.84 |
| 12-19 08:48 | +10 | SOL | UP | 0.67 | open |  |
| 12-19 08:48 | +5 | SOL | UP | 0.67 | 0.74 | 0.40 |
| 12-19 08:48 | +10 stop | ETH | DOWN | 0.61 | 0.71 | 0.68 |
| 12-19 08:48 | +10 | ETH | DOWN | 0.61 | 0.71 | 0.68 |
| 12-19 08:47 | +10 stop | BTC | UP | 0.66 | 0.41 | -2.83 |
| 12-19 08:47 | +20 | BTC | UP | 0.66 | open |  |
| 12-19 08:47 | +15 | BTC | UP | 0.68 | open |  |
| 12-19 08:47 | +10 | BTC | UP | 0.68 | open |  |
| 12-19 08:47 | +5 | BTC | UP | 0.68 | open |  |
| 12-19 08:47 | +10 stop | DOGE | UP | 0.62 | 0.45 | -2.04 |
| 12-19 08:47 | +20 | DOGE | UP | 0.62 | open |  |
| 12-19 08:47 | +15 | DOGE | UP | 0.62 | open |  |
| 12-19 08:47 | +10 | DOGE | UP | 0.62 | open |  |
| 12-19 08:47 | +5 | DOGE | UP | 0.62 | 0.69 | 0.39 |
| 12-19 08:47 | +5 | ZEC | UP | 0.64 | 0.72 | 0.53 |
| 12-19 08:47 | +5 | ETH | DOWN | 0.70 | 0.77 | 0.42 |
| 12-19 08:47 | +10 stop | HYPE | DOWN | 0.57 | 0.68 | 0.76 |
| 12-19 08:47 | +20 | HYPE | DOWN | 0.57 | 0.77 | 1.69 |
| 12-19 08:47 | +15 | HYPE | DOWN | 0.57 | 0.77 | 1.69 |
| 12-19 08:47 | +10 | HYPE | DOWN | 0.57 | 0.68 | 0.76 |

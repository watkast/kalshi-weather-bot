# Range-Scalp Bot

*Updated Wed Dec 30 17:01 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 107134 | 93478 | 13656 (282) | 2 | $-28694.65 | -4.3% |
| **+10¢** | 79198 | 63186 | 16012 (351) | 3 | $-27347.03 | -5.5% |
| **+15¢** | 66234 | 49022 | 17212 (441) | 3 | $-24515.10 | -5.9% |
| **+20¢** | 58942 | 40843 | 18099 (543) | 3 | $-22003.45 | -6.0% |
| **+10¢ (15¢ stop)** | 128836 | 128449 | 387 (232) | 3 | $-45572.94 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-30 17:01 | +5 | BTC | DOWN | 0.69 | open |  |
| 12-30 17:00 | +10 stop | BNB | DOWN | 0.64 | open |  |
| 12-30 17:00 | +20 | BNB | DOWN | 0.64 | open |  |
| 12-30 17:00 | +15 | BNB | DOWN | 0.64 | open |  |
| 12-30 17:00 | +10 | BNB | DOWN | 0.64 | open |  |
| 12-30 17:00 | +5 | BNB | DOWN | 0.64 | 0.69 | 0.18 |
| 12-30 17:00 | +10 stop | BTC | DOWN | 0.61 | open |  |
| 12-30 17:00 | +20 | BTC | DOWN | 0.61 | open |  |
| 12-30 17:00 | +15 | BTC | DOWN | 0.61 | open |  |
| 12-30 17:00 | +10 | BTC | DOWN | 0.60 | open |  |
| 12-30 17:00 | +5 | BTC | DOWN | 0.60 | 0.68 | 0.47 |
| 12-30 17:00 | +10 stop | DOGE | DOWN | 0.59 | open |  |
| 12-30 17:00 | +20 | DOGE | DOWN | 0.59 | open |  |
| 12-30 17:00 | +15 | DOGE | DOWN | 0.59 | open |  |
| 12-30 17:00 | +10 | DOGE | DOWN | 0.60 | open |  |
| 12-30 17:00 | +5 | DOGE | DOWN | 0.60 | open |  |
| 12-30 16:59 | +10 stop | ZEC | UP | 0.12 | 0.63 | 4.85 |
| 12-30 16:59 | +20 | ZEC | UP | 0.12 | 0.63 | 4.85 |
| 12-30 16:59 | +15 | ZEC | UP | 0.13 | 0.63 | 4.75 |
| 12-30 16:59 | +10 | ZEC | UP | 0.13 | 0.63 | 4.75 |
| 12-30 16:56 | +10 stop | XRP | DOWN | 0.57 | 0.78 | 1.79 |
| 12-30 16:56 | +10 stop | HYPE | UP | 0.60 | 0.84 | 2.14 |
| 12-30 16:55 | +10 | HYPE | DOWN | 0.63 | yes | -6.47 |
| 12-30 16:55 | +10 stop | XRP | DOWN | 0.69 | 0.36 | -3.62 |
| 12-30 16:55 | +15 | ZEC | DOWN | 0.70 | 0.89 | 1.68 |
| 12-30 16:54 | +10 | ZEC | DOWN | 0.62 | 0.72 | 0.68 |
| 12-30 16:54 | +10 stop | ZEC | DOWN | 0.71 | 0.83 | 0.95 |
| 12-30 16:54 | +10 stop | HYPE | DOWN | 0.67 | 0.41 | -2.93 |
| 12-30 16:54 | +10 stop | BTC | DOWN | 0.70 | 0.80 | 0.73 |
| 12-30 16:54 | +20 | BTC | DOWN | 0.70 | 0.91 | 1.83 |
| 12-30 16:54 | +15 | BTC | DOWN | 0.70 | 0.86 | 1.36 |
| 12-30 16:54 | +10 | BTC | DOWN | 0.70 | 0.80 | 0.73 |
| 12-30 16:54 | +5 | BTC | DOWN | 0.70 | 0.80 | 0.73 |
| 12-30 16:54 | +10 stop | XRP | UP | 0.51 | 0.33 | -2.14 |
| 12-30 16:53 | +10 stop | ETH | UP | 0.45 | 0.55 | 0.64 |
| 12-30 16:53 | +10 | ETH | UP | 0.45 | 0.55 | 0.64 |
| 12-30 16:53 | +5 | ETH | UP | 0.45 | 0.55 | 0.64 |
| 12-30 16:53 | +5 | DOGE | DOWN | 0.51 | 0.57 | 0.24 |
| 12-30 16:53 | +5 | SOL | DOWN | 0.55 | 0.65 | 0.66 |
| 12-30 16:53 | +10 stop | ZEC | UP | 0.66 | 0.46 | -2.34 |

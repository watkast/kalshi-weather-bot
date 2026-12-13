# Range-Scalp Bot

*Updated Sun Dec 13 08:55 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 85580 | 74643 | 10937 (214) | 5 | $-23123.79 | -4.3% |
| **+10¢** | 63541 | 50742 | 12799 (267) | 7 | $-21834.86 | -5.5% |
| **+15¢** | 53175 | 39394 | 13781 (336) | 7 | $-19755.84 | -5.9% |
| **+20¢** | 47310 | 32814 | 14496 (411) | 8 | $-17892.44 | -6.0% |
| **+10¢ (15¢ stop)** | 103780 | 103494 | 286 (174) | 2 | $-38117.88 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-13 08:54 | +5 | SOL | UP | 0.67 | open |  |
| 12-13 08:54 | +10 stop | ETH | DOWN | 0.60 | 0.70 | 0.68 |
| 12-13 08:53 | +10 stop | HYPE | UP | 0.62 | open |  |
| 12-13 08:53 | +5 | SOL | UP | 0.56 | 0.62 | 0.25 |
| 12-13 08:53 | +10 stop | BTC | DOWN | 0.62 | 0.76 | 1.10 |
| 12-13 08:53 | +5 | DOGE | DOWN | 0.70 | 0.75 | 0.21 |
| 12-13 08:53 | +10 stop | SOL | UP | 0.61 | open |  |
| 12-13 08:53 | +15 | SOL | UP | 0.61 | open |  |
| 12-13 08:53 | +10 | SOL | UP | 0.61 | open |  |
| 12-13 08:53 | +5 | SOL | UP | 0.61 | 0.67 | 0.27 |
| 12-13 08:52 | +5 | NEAR | UP | 0.66 | open |  |
| 12-13 08:52 | +10 stop | NEAR | UP | 0.69 | 0.54 | -1.83 |
| 12-13 08:52 | +10 stop | DOGE | DOWN | 0.55 | 0.68 | 0.96 |
| 12-13 08:52 | +10 | DOGE | DOWN | 0.55 | 0.68 | 0.96 |
| 12-13 08:52 | +5 | DOGE | DOWN | 0.55 | 0.61 | 0.25 |
| 12-13 08:52 | +10 stop | ETH | DOWN | 0.52 | 0.62 | 0.65 |
| 12-13 08:51 | +15 | XRP | UP | 0.71 | 0.86 | 1.26 |
| 12-13 08:51 | +10 stop | ZEC | DOWN | 0.52 | 0.34 | -2.14 |
| 12-13 08:51 | +10 | ZEC | DOWN | 0.52 | open |  |
| 12-13 08:51 | +5 | ZEC | DOWN | 0.52 | 0.57 | 0.14 |
| 12-13 08:50 | +10 stop | NEAR | DOWN | 0.68 | 0.50 | -2.14 |
| 12-13 08:50 | +5 | HYPE | DOWN | 0.67 | open |  |
| 12-13 08:50 | +5 | ETH | UP | 0.62 | open |  |
| 12-13 08:50 | +15 | XRP | UP | 0.54 | 0.69 | 1.22 |
| 12-13 08:50 | +10 stop | XRP | UP | 0.65 | 0.81 | 1.33 |
| 12-13 08:50 | +10 | XRP | UP | 0.66 | 0.81 | 1.23 |
| 12-13 08:50 | +5 | XRP | UP | 0.66 | 0.74 | 0.50 |
| 12-13 08:49 | +5 | ZEC | DOWN | 0.60 | 0.68 | 0.47 |
| 12-13 08:49 | +10 stop | ZEC | DOWN | 0.63 | 0.75 | 0.91 |
| 12-13 08:49 | +10 | ZEC | DOWN | 0.62 | 0.75 | 0.99 |
| 12-13 08:49 | +5 | ZEC | DOWN | 0.62 | 0.67 | 0.17 |
| 12-13 08:48 | +5 | SOL | UP | 0.55 | 0.67 | 0.86 |
| 12-13 08:48 | +5 | DOGE | DOWN | 0.67 | 0.73 | 0.30 |
| 12-13 08:48 | +10 stop | BNB | DOWN | 0.71 | 0.83 | 0.95 |
| 12-13 08:48 | +5 | BNB | DOWN | 0.71 | 0.80 | 0.63 |
| 12-13 08:47 | +10 stop | HYPE | DOWN | 0.57 | 0.23 | -3.71 |
| 12-13 08:47 | +20 | HYPE | DOWN | 0.57 | open |  |
| 12-13 08:47 | +15 | HYPE | DOWN | 0.57 | open |  |
| 12-13 08:47 | +10 | HYPE | DOWN | 0.57 | open |  |
| 12-13 08:47 | +5 | HYPE | DOWN | 0.57 | 0.64 | 0.35 |

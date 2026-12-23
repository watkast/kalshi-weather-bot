# Range-Scalp Bot

*Updated Wed Dec 23 02:58 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 96804 | 84449 | 12355 (251) | 1 | $-26011.58 | -4.3% |
| **+10¢** | 71668 | 57214 | 14454 (307) | 1 | $-24607.14 | -5.5% |
| **+15¢** | 59997 | 44444 | 15553 (391) | 1 | $-22077.46 | -5.9% |
| **+20¢** | 53344 | 36984 | 16360 (481) | 1 | $-19940.38 | -6.0% |
| **+10¢ (15¢ stop)** | 116813 | 116471 | 342 (203) | 0 | $-42099.55 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-23 02:51 | +5 | ZEC | UP | 0.71 | 0.77 | 0.32 |
| 12-23 02:50 | +10 stop | NEAR | UP | 0.64 | 0.75 | 0.79 |
| 12-23 02:48 | +5 | ZEC | UP | 0.57 | 0.64 | 0.35 |
| 12-23 02:47 | +10 stop | ZEC | UP | 0.57 | 0.67 | 0.66 |
| 12-23 02:47 | +20 | ZEC | UP | 0.57 | 0.77 | 1.69 |
| 12-23 02:47 | +15 | ZEC | UP | 0.57 | 0.74 | 1.38 |
| 12-23 02:47 | +10 | ZEC | UP | 0.57 | 0.67 | 0.66 |
| 12-23 02:47 | +5 | ZEC | UP | 0.57 | 0.65 | 0.46 |
| 12-23 02:46 | +10 stop | NEAR | UP | 0.65 | 0.77 | 0.91 |
| 12-23 02:45 | +10 stop | NEAR | DOWN | 0.61 | 0.43 | -2.15 |
| 12-23 02:45 | +20 | NEAR | DOWN | 0.61 | open |  |
| 12-23 02:45 | +15 | NEAR | DOWN | 0.61 | open |  |
| 12-23 02:45 | +10 | NEAR | DOWN | 0.61 | open |  |
| 12-23 02:45 | +5 | NEAR | DOWN | 0.61 | open |  |
| 12-23 02:41 | +10 stop | ZEC | UP | 0.19 | 0.57 | 3.51 |
| 12-23 02:41 | +10 | ZEC | UP | 0.20 | 0.57 | 3.40 |
| 12-23 02:41 | +5 | ZEC | UP | 0.20 | 0.57 | 3.40 |
| 12-23 02:40 | +10 stop | ZEC | UP | 0.63 | 0.76 | 1.00 |
| 12-23 02:40 | +15 | ZEC | UP | 0.63 | no | -6.47 |
| 12-23 02:40 | +10 | ZEC | UP | 0.63 | 0.76 | 1.00 |
| 12-23 02:40 | +5 | ZEC | UP | 0.63 | 0.68 | 0.17 |
| 12-23 02:39 | +10 | ZEC | UP | 0.64 | 0.74 | 0.69 |
| 12-23 02:38 | +10 stop | ZEC | UP | 0.67 | 0.79 | 0.92 |
| 12-23 02:38 | +10 stop | HYPE | UP | 0.68 | 0.84 | 1.34 |
| 12-23 02:37 | +10 | BNB | UP | 0.56 | 0.68 | 0.86 |
| 12-23 02:37 | +10 stop | DOGE | UP | 0.59 | 0.78 | 1.60 |
| 12-23 02:37 | +15 | DOGE | UP | 0.59 | 0.78 | 1.60 |
| 12-23 02:37 | +10 | DOGE | UP | 0.59 | 0.78 | 1.60 |
| 12-23 02:37 | +5 | DOGE | UP | 0.59 | 0.67 | 0.47 |
| 12-23 02:36 | +10 stop | BNB | UP | 0.69 | 0.85 | 1.36 |
| 12-23 02:36 | +10 stop | NEAR | UP | 0.66 | 0.79 | 1.02 |
| 12-23 02:36 | +10 stop | ZEC | DOWN | 0.63 | 0.46 | -2.04 |
| 12-23 02:36 | +10 stop | BNB | DOWN | 0.46 | 0.56 | 0.64 |
| 12-23 02:36 | +10 stop | ETH | DOWN | 0.37 | 0.56 | 1.55 |
| 12-23 02:36 | +10 stop | SOL | DOWN | 0.57 | 0.67 | 0.66 |
| 12-23 02:35 | +10 stop | NEAR | DOWN | 0.52 | 0.65 | 0.96 |
| 12-23 02:35 | +10 stop | BTC | DOWN | 0.52 | 0.66 | 1.06 |
| 12-23 02:35 | +5 | BTC | DOWN | 0.52 | 0.66 | 1.06 |
| 12-23 02:35 | +10 stop | XRP | DOWN | 0.70 | 0.47 | -2.63 |
| 12-23 02:35 | +5 | BNB | DOWN | 0.71 | yes | -7.25 |

# Range-Scalp Bot

*Updated Tue Dec 22 18:39 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 96251 | 83958 | 12293 (251) | 3 | $-25889.45 | -4.3% |
| **+10¢** | 71261 | 56881 | 14380 (307) | 4 | $-24517.58 | -5.5% |
| **+15¢** | 59647 | 44176 | 15471 (391) | 4 | $-22006.67 | -5.9% |
| **+20¢** | 53028 | 36754 | 16274 (481) | 4 | $-19899.68 | -6.0% |
| **+10¢ (15¢ stop)** | 116171 | 115829 | 342 (203) | 2 | $-41941.14 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-22 18:38 | +5 | NEAR | DOWN | 0.60 | 0.73 | 0.99 |
| 12-22 18:38 | +10 stop | HYPE | DOWN | 0.62 | open |  |
| 12-22 18:38 | +15 | HYPE | DOWN | 0.62 | open |  |
| 12-22 18:38 | +10 | HYPE | DOWN | 0.62 | open |  |
| 12-22 18:38 | +5 | HYPE | DOWN | 0.62 | open |  |
| 12-22 18:38 | +10 stop | SOL | UP | 0.60 | 0.78 | 1.50 |
| 12-22 18:37 | +10 stop | DOGE | DOWN | 0.60 | 0.28 | -3.52 |
| 12-22 18:36 | +10 stop | SOL | DOWN | 0.64 | 0.47 | -2.05 |
| 12-22 18:36 | +5 | SOL | DOWN | 0.64 | open |  |
| 12-22 18:36 | +10 stop | ZEC | DOWN | 0.65 | 0.21 | -4.66 |
| 12-22 18:36 | +5 | ETH | UP | 0.63 | 0.68 | 0.17 |
| 12-22 18:35 | +10 stop | HYPE | DOWN | 0.59 | 0.74 | 1.19 |
| 12-22 18:34 | +5 | SOL | DOWN | 0.47 | 0.55 | 0.44 |
| 12-22 18:33 | +10 stop | ZEC | DOWN | 0.70 | 0.53 | -2.03 |
| 12-22 18:33 | +15 | ZEC | DOWN | 0.70 | open |  |
| 12-22 18:33 | +10 | DOGE | UP | 0.67 | 0.84 | 1.44 |
| 12-22 18:33 | +10 stop | HYPE | UP | 0.61 | 0.42 | -2.25 |
| 12-22 18:32 | +5 | SOL | DOWN | 0.59 | 0.65 | 0.27 |
| 12-22 18:32 | +10 stop | ZEC | DOWN | 0.71 | 0.53 | -2.13 |
| 12-22 18:32 | +10 | ZEC | DOWN | 0.71 | open |  |
| 12-22 18:32 | +5 | ZEC | DOWN | 0.71 | open |  |
| 12-22 18:32 | +10 stop | BTC | UP | 0.70 | 0.82 | 0.94 |
| 12-22 18:32 | +15 | BTC | UP | 0.70 | 0.85 | 1.26 |
| 12-22 18:32 | +10 | BTC | UP | 0.70 | 0.82 | 0.94 |
| 12-22 18:32 | +5 | BTC | UP | 0.70 | 0.75 | 0.21 |
| 12-22 18:32 | +5 | ETH | UP | 0.65 | 0.71 | 0.29 |
| 12-22 18:32 | +10 stop | DOGE | UP | 0.62 | 0.46 | -1.95 |
| 12-22 18:32 | +5 | DOGE | UP | 0.62 | 0.71 | 0.58 |
| 12-22 18:31 | +10 stop | ZEC | DOWN | 0.55 | 0.67 | 0.86 |
| 12-22 18:31 | +20 | ZEC | DOWN | 0.55 | open |  |
| 12-22 18:31 | +15 | ZEC | DOWN | 0.55 | 0.70 | 1.17 |
| 12-22 18:31 | +10 | ZEC | DOWN | 0.55 | 0.67 | 0.86 |
| 12-22 18:31 | +5 | ZEC | DOWN | 0.55 | 0.67 | 0.86 |
| 12-22 18:31 | +5 | BNB | UP | 0.63 | 0.70 | 0.38 |
| 12-22 18:31 | +10 stop | NEAR | DOWN | 0.69 | open |  |
| 12-22 18:31 | +20 | NEAR | DOWN | 0.69 | open |  |
| 12-22 18:31 | +15 | NEAR | DOWN | 0.69 | open |  |
| 12-22 18:31 | +10 | NEAR | DOWN | 0.69 | open |  |
| 12-22 18:31 | +5 | NEAR | DOWN | 0.69 | 0.74 | 0.21 |
| 12-22 18:31 | +10 stop | ETH | UP | 0.65 | 0.77 | 0.91 |

# Range-Scalp Bot

*Updated Sat Dec 19 07:38 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 91266 | 79623 | 11643 (235) | 5 | $-24448.89 | -4.3% |
| **+10¢** | 67669 | 54049 | 13620 (292) | 5 | $-22991.05 | -5.4% |
| **+15¢** | 56648 | 41986 | 14662 (373) | 6 | $-20655.01 | -5.8% |
| **+20¢** | 50396 | 34986 | 15410 (457) | 6 | $-18503.53 | -5.9% |
| **+10¢ (15¢ stop)** | 110344 | 110034 | 310 (188) | 1 | $-40003.78 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-19 07:37 | +10 stop | SOL | DOWN | 0.66 | open |  |
| 12-19 07:36 | +10 stop | DOGE | UP | 0.68 | 0.79 | 0.82 |
| 12-19 07:36 | +20 | DOGE | UP | 0.68 | open |  |
| 12-19 07:36 | +15 | DOGE | UP | 0.68 | open |  |
| 12-19 07:36 | +10 | DOGE | UP | 0.68 | 0.79 | 0.83 |
| 12-19 07:36 | +5 | DOGE | UP | 0.68 | 0.79 | 0.83 |
| 12-19 07:36 | +10 stop | NEAR | UP | 0.70 | 0.55 | -1.83 |
| 12-19 07:36 | +5 | NEAR | UP | 0.70 | open |  |
| 12-19 07:35 | +10 stop | ZEC | DOWN | 0.58 | 0.72 | 1.07 |
| 12-19 07:33 | +10 stop | SOL | UP | 0.68 | 0.52 | -1.94 |
| 12-19 07:33 | +10 | SOL | UP | 0.68 | open |  |
| 12-19 07:33 | +5 | SOL | UP | 0.68 | open |  |
| 12-19 07:33 | +10 stop | BTC | UP | 0.70 | 0.81 | 0.84 |
| 12-19 07:33 | +10 stop | ZEC | UP | 0.59 | 0.39 | -2.34 |
| 12-19 07:32 | +10 stop | SOL | UP | 0.50 | 0.60 | 0.65 |
| 12-19 07:32 | +20 | SOL | UP | 0.50 | open |  |
| 12-19 07:32 | +15 | SOL | UP | 0.50 | open |  |
| 12-19 07:32 | +10 | SOL | UP | 0.50 | 0.60 | 0.65 |
| 12-19 07:32 | +5 | SOL | UP | 0.50 | 0.60 | 0.65 |
| 12-19 07:32 | +10 stop | NEAR | UP | 0.67 | 0.50 | -2.04 |
| 12-19 07:32 | +20 | NEAR | UP | 0.67 | open |  |
| 12-19 07:32 | +15 | NEAR | UP | 0.67 | open |  |
| 12-19 07:32 | +10 | NEAR | UP | 0.67 | open |  |
| 12-19 07:32 | +5 | NEAR | UP | 0.67 | 0.73 | 0.30 |
| 12-19 07:31 | +10 stop | ETH | UP | 0.67 | 0.82 | 1.23 |
| 12-19 07:31 | +20 | ETH | UP | 0.67 | 0.87 | 1.76 |
| 12-19 07:31 | +15 | ETH | UP | 0.67 | 0.82 | 1.23 |
| 12-19 07:31 | +10 | ETH | UP | 0.67 | 0.82 | 1.23 |
| 12-19 07:31 | +5 | ETH | UP | 0.67 | 0.74 | 0.40 |
| 12-19 07:31 | +10 stop | ZEC | UP | 0.63 | 0.45 | -2.15 |
| 12-19 07:31 | +20 | ZEC | UP | 0.63 | open |  |
| 12-19 07:31 | +15 | ZEC | UP | 0.63 | open |  |
| 12-19 07:31 | +10 | ZEC | UP | 0.63 | open |  |
| 12-19 07:31 | +5 | ZEC | UP | 0.63 | open |  |
| 12-19 07:31 | +10 stop | XRP | UP | 0.65 | 0.78 | 1.01 |
| 12-19 07:31 | +20 | XRP | UP | 0.65 | 0.91 | 2.32 |
| 12-19 07:31 | +15 | XRP | UP | 0.65 | 0.81 | 1.33 |
| 12-19 07:31 | +10 | XRP | UP | 0.64 | 0.74 | 0.69 |
| 12-19 07:31 | +5 | XRP | UP | 0.64 | 0.69 | 0.18 |
| 12-19 07:31 | +10 stop | BNB | DOWN | 0.61 | 0.46 | -1.85 |

# Range-Scalp Bot

*Updated Sat Dec 05 01:42 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 79208 | 69097 | 10111 (177) | 3 | $-21457.22 | -4.3% |
| **+10¢** | 58906 | 47073 | 11833 (223) | 4 | $-20268.13 | -5.5% |
| **+15¢** | 49336 | 36596 | 12740 (284) | 4 | $-18235.35 | -5.9% |
| **+20¢** | 43906 | 30497 | 13409 (357) | 5 | $-16536.19 | -6.0% |
| **+10¢ (15¢ stop)** | 96327 | 96091 | 236 (139) | 0 | $-35715.68 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-05 01:41 | +10 stop | SOL | DOWN | 0.70 | 0.88 | 1.57 |
| 12-05 01:41 | +20 | SOL | DOWN | 0.69 | 0.90 | 1.95 |
| 12-05 01:41 | +15 | SOL | DOWN | 0.68 | 0.88 | 1.76 |
| 12-05 01:41 | +10 | SOL | DOWN | 0.69 | 0.88 | 1.67 |
| 12-05 01:41 | +5 | SOL | DOWN | 0.69 | 0.88 | 1.67 |
| 12-05 01:39 | +10 stop | ETH | DOWN | 0.62 | 0.72 | 0.69 |
| 12-05 01:39 | +10 stop | BTC | DOWN | 0.71 | 0.83 | 0.95 |
| 12-05 01:39 | +10 stop | XRP | DOWN | 0.65 | 0.78 | 1.01 |
| 12-05 01:39 | +10 stop | DOGE | DOWN | 0.65 | 0.75 | 0.70 |
| 12-05 01:39 | +10 stop | BNB | DOWN | 0.71 | 0.82 | 0.84 |
| 12-05 01:39 | +10 stop | NEAR | UP | 0.61 | 0.42 | -2.25 |
| 12-05 01:39 | +20 | NEAR | UP | 0.61 | open |  |
| 12-05 01:39 | +15 | NEAR | UP | 0.61 | open |  |
| 12-05 01:39 | +10 | NEAR | UP | 0.61 | open |  |
| 12-05 01:39 | +5 | NEAR | UP | 0.61 | open |  |
| 12-05 01:38 | +10 stop | ZEC | DOWN | 0.60 | 0.74 | 1.09 |
| 12-05 01:38 | +15 | ZEC | DOWN | 0.60 | 0.86 | 2.34 |
| 12-05 01:38 | +10 | ZEC | DOWN | 0.60 | 0.74 | 1.09 |
| 12-05 01:38 | +5 | ZEC | DOWN | 0.60 | 0.66 | 0.27 |
| 12-05 01:38 | +10 stop | XRP | UP | 0.62 | 0.42 | -2.35 |
| 12-05 01:38 | +20 | XRP | UP | 0.62 | open |  |
| 12-05 01:38 | +15 | XRP | UP | 0.62 | open |  |
| 12-05 01:38 | +10 | XRP | UP | 0.62 | open |  |
| 12-05 01:38 | +5 | XRP | UP | 0.62 | open |  |
| 12-05 01:38 | +10 stop | DOGE | UP | 0.65 | 0.42 | -2.64 |
| 12-05 01:38 | +20 | DOGE | UP | 0.65 | open |  |
| 12-05 01:38 | +15 | DOGE | UP | 0.65 | open |  |
| 12-05 01:38 | +10 | DOGE | UP | 0.65 | open |  |
| 12-05 01:38 | +5 | DOGE | UP | 0.66 | open |  |
| 12-05 01:38 | +10 stop | ZEC | UP | 0.43 | 0.59 | 1.25 |
| 12-05 01:38 | +20 | ZEC | UP | 0.43 | open |  |
| 12-05 01:38 | +15 | ZEC | UP | 0.42 | 0.59 | 1.35 |
| 12-05 01:38 | +10 | ZEC | UP | 0.41 | 0.59 | 1.46 |
| 12-05 01:38 | +5 | ZEC | UP | 0.40 | 0.59 | 1.56 |
| 12-05 01:37 | +10 stop | BTC | UP | 0.71 | 0.49 | -2.53 |
| 12-05 01:36 | +10 stop | BNB | UP | 0.70 | 0.50 | -2.33 |
| 12-05 01:36 | +10 stop | ETH | UP | 0.67 | 0.43 | -2.74 |
| 12-05 01:36 | +10 stop | ETH | UP | 0.54 | 0.66 | 0.86 |
| 12-05 01:36 | +10 stop | BTC | UP | 0.54 | 0.65 | 0.76 |
| 12-05 01:35 | +5 | XRP | UP | 0.66 | 0.72 | 0.29 |

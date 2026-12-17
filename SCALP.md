# Range-Scalp Bot

*Updated Thu Dec 17 15:14 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 88436 | 77122 | 11314 (229) | 6 | $-23888.88 | -4.3% |
| **+10¢** | 65630 | 52410 | 13220 (284) | 6 | $-22408.80 | -5.4% |
| **+15¢** | 54935 | 40704 | 14231 (361) | 6 | $-20170.31 | -5.9% |
| **+20¢** | 48894 | 33924 | 14970 (442) | 2 | $-18190.12 | -5.9% |
| **+10¢ (15¢ stop)** | 107075 | 106771 | 304 (185) | 0 | $-38951.85 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-17 15:12 | +10 stop | XRP | UP | 0.56 | 0.68 | 0.86 |
| 12-17 15:10 | +10 stop | DOGE | UP | 0.62 | 0.80 | 1.51 |
| 12-17 15:10 | +10 stop | XRP | UP | 0.54 | 0.69 | 1.17 |
| 12-17 15:07 | +10 stop | DOGE | UP | 0.59 | 0.71 | 0.88 |
| 12-17 15:06 | +10 stop | ETH | DOWN | 0.61 | 0.77 | 1.30 |
| 12-17 15:05 | +10 stop | XRP | DOWN | 0.64 | 0.35 | -3.23 |
| 12-17 15:05 | +20 | BTC | DOWN | 0.64 | 0.88 | 2.15 |
| 12-17 15:05 | +10 stop | BTC | DOWN | 0.63 | 0.73 | 0.69 |
| 12-17 15:05 | +10 stop | BNB | DOWN | 0.69 | 0.81 | 0.94 |
| 12-17 15:03 | +10 stop | SOL | DOWN | 0.60 | 0.73 | 0.99 |
| 12-17 15:03 | +5 | BTC | UP | 0.69 | open |  |
| 12-17 15:03 | +10 stop | ZEC | DOWN | 0.70 | 0.82 | 0.94 |
| 12-17 15:03 | +20 | ZEC | DOWN | 0.70 | 0.91 | 1.83 |
| 12-17 15:03 | +5 | HYPE | DOWN | 0.66 | 0.77 | 0.81 |
| 12-17 15:03 | +10 stop | XRP | UP | 0.70 | 0.48 | -2.53 |
| 12-17 15:03 | +20 | XRP | UP | 0.70 | 0.99 | 2.70 |
| 12-17 15:03 | +15 | XRP | UP | 0.70 | 0.85 | 1.26 |
| 12-17 15:03 | +10 | XRP | UP | 0.70 | 0.85 | 1.26 |
| 12-17 15:03 | +5 | XRP | UP | 0.70 | 0.85 | 1.26 |
| 12-17 15:03 | +5 | ETH | UP | 0.70 | open |  |
| 12-17 15:03 | +10 stop | DOGE | UP | 0.68 | 0.53 | -1.84 |
| 12-17 15:03 | +20 | DOGE | UP | 0.68 | 0.97 | 2.75 |
| 12-17 15:03 | +15 | DOGE | UP | 0.68 | 0.87 | 1.66 |
| 12-17 15:03 | +10 | DOGE | UP | 0.69 | 0.80 | 0.83 |
| 12-17 15:03 | +5 | DOGE | UP | 0.69 | 0.80 | 0.83 |
| 12-17 15:02 | +10 stop | ZEC | UP | 0.55 | 0.35 | -2.34 |
| 12-17 15:02 | +15 | ZEC | UP | 0.55 | open |  |
| 12-17 15:02 | +10 | ZEC | UP | 0.55 | open |  |
| 12-17 15:02 | +5 | ZEC | UP | 0.55 | open |  |
| 12-17 15:02 | +10 stop | SOL | UP | 0.59 | 0.38 | -2.44 |
| 12-17 15:02 | +15 | SOL | UP | 0.59 | open |  |
| 12-17 15:02 | +10 | SOL | UP | 0.59 | open |  |
| 12-17 15:02 | +5 | SOL | UP | 0.59 | open |  |
| 12-17 15:02 | +10 stop | NEAR | UP | 0.62 | 0.43 | -2.29 |
| 12-17 15:02 | +15 | NEAR | UP | 0.62 | open |  |
| 12-17 15:02 | +10 | NEAR | UP | 0.62 | open |  |
| 12-17 15:02 | +5 | NEAR | UP | 0.62 | open |  |
| 12-17 15:02 | +10 stop | HYPE | DOWN | 0.60 | 0.77 | 1.40 |
| 12-17 15:02 | +20 | HYPE | DOWN | 0.60 | 0.84 | 2.13 |
| 12-17 15:02 | +15 | HYPE | DOWN | 0.61 | 0.77 | 1.34 |

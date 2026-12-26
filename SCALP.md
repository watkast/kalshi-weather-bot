# Range-Scalp Bot

*Updated Sat Dec 26 11:25 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 101543 | 88616 | 12927 (268) | 2 | $-27017.18 | -4.2% |
| **+10¢** | 75080 | 59929 | 15151 (327) | 2 | $-25770.13 | -5.5% |
| **+15¢** | 62803 | 46520 | 16283 (410) | 2 | $-23048.91 | -5.9% |
| **+20¢** | 55870 | 38727 | 17143 (509) | 2 | $-20798.56 | -5.9% |
| **+10¢ (15¢ stop)** | 122227 | 121861 | 366 (219) | 0 | $-43556.98 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-26 11:17 | +10 stop | ETH | DOWN | 0.70 | 0.81 | 0.84 |
| 12-26 11:17 | +20 | ETH | DOWN | 0.70 | 0.94 | 2.26 |
| 12-26 11:17 | +15 | ETH | DOWN | 0.70 | 0.86 | 1.36 |
| 12-26 11:17 | +10 | ETH | DOWN | 0.70 | 0.81 | 0.84 |
| 12-26 11:17 | +5 | ETH | DOWN | 0.70 | 0.76 | 0.32 |
| 12-26 11:17 | +5 | NEAR | DOWN | 0.69 | 0.76 | 0.42 |
| 12-26 11:16 | +5 | BNB | DOWN | 0.67 | 0.75 | 0.50 |
| 12-26 11:16 | +5 | XRP | DOWN | 0.66 | 0.73 | 0.40 |
| 12-26 11:16 | +10 stop | ZEC | DOWN | 0.55 | 0.67 | 0.90 |
| 12-26 11:16 | +10 stop | SOL | DOWN | 0.61 | 0.71 | 0.68 |
| 12-26 11:16 | +20 | SOL | DOWN | 0.61 | 0.83 | 1.93 |
| 12-26 11:16 | +15 | SOL | DOWN | 0.61 | 0.83 | 1.93 |
| 12-26 11:16 | +10 | SOL | DOWN | 0.61 | 0.71 | 0.68 |
| 12-26 11:16 | +5 | SOL | DOWN | 0.61 | 0.66 | 0.17 |
| 12-26 11:16 | +10 stop | BTC | DOWN | 0.59 | 0.75 | 1.29 |
| 12-26 11:16 | +20 | BTC | DOWN | 0.59 | 0.79 | 1.71 |
| 12-26 11:16 | +15 | BTC | DOWN | 0.60 | 0.75 | 1.19 |
| 12-26 11:16 | +10 | BTC | DOWN | 0.60 | 0.75 | 1.19 |
| 12-26 11:16 | +5 | BTC | DOWN | 0.60 | 0.65 | 0.17 |
| 12-26 11:16 | +10 stop | DOGE | DOWN | 0.58 | 0.75 | 1.38 |
| 12-26 11:16 | +20 | DOGE | DOWN | 0.58 | 0.82 | 2.11 |
| 12-26 11:16 | +15 | DOGE | DOWN | 0.58 | 0.75 | 1.38 |
| 12-26 11:16 | +10 | DOGE | DOWN | 0.58 | 0.75 | 1.38 |
| 12-26 11:16 | +5 | DOGE | DOWN | 0.58 | 0.65 | 0.36 |
| 12-26 11:16 | +10 stop | BNB | DOWN | 0.58 | 0.69 | 0.77 |
| 12-26 11:16 | +20 | BNB | DOWN | 0.58 | 0.82 | 2.11 |
| 12-26 11:16 | +15 | BNB | DOWN | 0.58 | 0.75 | 1.38 |
| 12-26 11:16 | +10 | BNB | DOWN | 0.57 | 0.69 | 0.87 |
| 12-26 11:16 | +5 | BNB | DOWN | 0.57 | 0.65 | 0.46 |
| 12-26 11:16 | +10 stop | XRP | DOWN | 0.59 | 0.70 | 0.78 |
| 12-26 11:16 | +20 | XRP | DOWN | 0.59 | 0.80 | 1.81 |
| 12-26 11:16 | +15 | XRP | DOWN | 0.59 | 0.80 | 1.81 |
| 12-26 11:16 | +10 | XRP | DOWN | 0.59 | 0.70 | 0.78 |
| 12-26 11:16 | +5 | XRP | DOWN | 0.59 | 0.67 | 0.47 |
| 12-26 11:15 | +10 stop | HYPE | UP | 0.53 | 0.32 | -2.44 |
| 12-26 11:15 | +20 | HYPE | UP | 0.53 | open |  |
| 12-26 11:15 | +15 | HYPE | UP | 0.54 | open |  |
| 12-26 11:15 | +10 | HYPE | UP | 0.54 | open |  |
| 12-26 11:15 | +5 | HYPE | UP | 0.54 | open |  |
| 12-26 11:15 | +10 stop | NEAR | DOWN | 0.55 | 0.66 | 0.76 |

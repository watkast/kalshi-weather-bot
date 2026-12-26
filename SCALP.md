# Range-Scalp Bot

*Updated Sat Dec 26 21:51 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 102097 | 89096 | 13001 (268) | 6 | $-27218.30 | -4.2% |
| **+10¢** | 75496 | 60263 | 15233 (327) | 7 | $-25924.23 | -5.5% |
| **+15¢** | 63150 | 46786 | 16364 (410) | 7 | $-23135.78 | -5.8% |
| **+20¢** | 56182 | 38957 | 17225 (509) | 7 | $-20828.93 | -5.9% |
| **+10¢ (15¢ stop)** | 122901 | 122535 | 366 (219) | 2 | $-43756.68 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-26 21:51 | +15 | ZEC | UP | 0.70 | open |  |
| 12-26 21:51 | +10 stop | SOL | UP | 0.67 | open |  |
| 12-26 21:50 | +10 stop | HYPE | UP | 0.65 | 0.76 | 0.79 |
| 12-26 21:49 | +5 | XRP | UP | 0.69 | 0.74 | 0.21 |
| 12-26 21:49 | +10 stop | BTC | UP | 0.68 | 0.81 | 1.03 |
| 12-26 21:49 | +10 stop | ETH | UP | 0.71 | 0.82 | 0.84 |
| 12-26 21:49 | +10 stop | ZEC | UP | 0.63 | open |  |
| 12-26 21:49 | +10 | ZEC | UP | 0.63 | open |  |
| 12-26 21:49 | +10 stop | XRP | UP | 0.63 | 0.74 | 0.79 |
| 12-26 21:49 | +20 | XRP | UP | 0.63 | 0.86 | 2.04 |
| 12-26 21:49 | +15 | XRP | UP | 0.63 | 0.86 | 2.04 |
| 12-26 21:49 | +10 | XRP | UP | 0.63 | 0.74 | 0.79 |
| 12-26 21:49 | +5 | XRP | UP | 0.63 | 0.68 | 0.17 |
| 12-26 21:48 | +5 | ZEC | UP | 0.68 | open |  |
| 12-26 21:48 | +10 stop | DOGE | UP | 0.60 | 0.72 | 0.88 |
| 12-26 21:48 | +20 | DOGE | UP | 0.60 | 0.81 | 1.82 |
| 12-26 21:48 | +15 | DOGE | UP | 0.60 | 0.81 | 1.82 |
| 12-26 21:48 | +10 | DOGE | UP | 0.60 | 0.72 | 0.88 |
| 12-26 21:48 | +5 | DOGE | UP | 0.60 | 0.72 | 0.88 |
| 12-26 21:48 | +5 | NEAR | UP | 0.65 | 0.70 | 0.19 |
| 12-26 21:48 | +10 stop | BNB | UP | 0.61 | 0.71 | 0.68 |
| 12-26 21:47 | +10 stop | BNB | DOWN | 0.57 | 0.42 | -1.86 |
| 12-26 21:47 | +20 | BNB | DOWN | 0.57 | open |  |
| 12-26 21:47 | +15 | BNB | DOWN | 0.57 | open |  |
| 12-26 21:47 | +10 | BNB | DOWN | 0.57 | open |  |
| 12-26 21:47 | +5 | BNB | DOWN | 0.57 | open |  |
| 12-26 21:47 | +10 stop | BTC | DOWN | 0.56 | 0.33 | -2.64 |
| 12-26 21:47 | +20 | BTC | DOWN | 0.56 | open |  |
| 12-26 21:47 | +15 | BTC | DOWN | 0.55 | open |  |
| 12-26 21:47 | +10 | BTC | DOWN | 0.55 | open |  |
| 12-26 21:47 | +5 | BTC | DOWN | 0.55 | open |  |
| 12-26 21:47 | +10 stop | ETH | DOWN | 0.49 | 0.34 | -1.84 |
| 12-26 21:47 | +20 | ETH | DOWN | 0.49 | open |  |
| 12-26 21:47 | +15 | ETH | DOWN | 0.49 | open |  |
| 12-26 21:47 | +10 | ETH | DOWN | 0.49 | open |  |
| 12-26 21:47 | +5 | ETH | DOWN | 0.49 | open |  |
| 12-26 21:47 | +10 stop | NEAR | DOWN | 0.51 | 0.33 | -2.14 |
| 12-26 21:47 | +20 | NEAR | DOWN | 0.51 | open |  |
| 12-26 21:47 | +15 | NEAR | DOWN | 0.51 | open |  |
| 12-26 21:47 | +10 | NEAR | DOWN | 0.52 | open |  |

# Range-Scalp Bot

*Updated Tue Dec 22 23:24 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 96555 | 84229 | 12326 (251) | 5 | $-25944.59 | -4.3% |
| **+10¢** | 71489 | 57062 | 14427 (307) | 5 | $-24604.23 | -5.5% |
| **+15¢** | 59839 | 44316 | 15523 (391) | 7 | $-22102.33 | -5.9% |
| **+20¢** | 53199 | 36869 | 16330 (481) | 7 | $-19999.04 | -6.0% |
| **+10¢ (15¢ stop)** | 116539 | 116197 | 342 (203) | 4 | $-42086.47 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-22 23:23 | +10 stop | SOL | DOWN | 0.69 | open |  |
| 12-22 23:23 | +10 stop | ETH | DOWN | 0.71 | open |  |
| 12-22 23:23 | +10 stop | XRP | DOWN | 0.62 | open |  |
| 12-22 23:22 | +10 stop | BNB | DOWN | 0.71 | 0.86 | 1.26 |
| 12-22 23:22 | +15 | BNB | DOWN | 0.71 | 0.86 | 1.26 |
| 12-22 23:22 | +10 | BNB | DOWN | 0.71 | 0.86 | 1.26 |
| 12-22 23:22 | +5 | BNB | DOWN | 0.71 | 0.77 | 0.32 |
| 12-22 23:22 | +10 stop | BTC | DOWN | 0.66 | 0.78 | 0.91 |
| 12-22 23:22 | +10 stop | SOL | UP | 0.56 | 0.36 | -2.35 |
| 12-22 23:22 | +10 | SOL | UP | 0.56 | open |  |
| 12-22 23:22 | +5 | SOL | UP | 0.56 | open |  |
| 12-22 23:21 | +10 stop | NEAR | UP | 0.62 | open |  |
| 12-22 23:21 | +10 stop | DOGE | UP | 0.52 | 0.36 | -1.95 |
| 12-22 23:21 | +10 stop | XRP | UP | 0.65 | 0.47 | -2.10 |
| 12-22 23:21 | +10 stop | ZEC | UP | 0.66 | 0.39 | -3.03 |
| 12-22 23:21 | +10 stop | ETH | UP | 0.71 | 0.55 | -1.93 |
| 12-22 23:20 | +10 stop | BTC | UP | 0.60 | 0.44 | -1.95 |
| 12-22 23:20 | +5 | ZEC | UP | 0.64 | open |  |
| 12-22 23:20 | +10 stop | BNB | DOWN | 0.51 | 0.67 | 1.26 |
| 12-22 23:20 | +20 | BNB | DOWN | 0.51 | 0.72 | 1.77 |
| 12-22 23:20 | +15 | BNB | DOWN | 0.52 | 0.67 | 1.16 |
| 12-22 23:20 | +10 | BNB | DOWN | 0.51 | 0.67 | 1.26 |
| 12-22 23:20 | +5 | BNB | DOWN | 0.51 | 0.60 | 0.55 |
| 12-22 23:20 | +10 stop | ZEC | DOWN | 0.50 | 0.34 | -1.94 |
| 12-22 23:20 | +10 | ZEC | DOWN | 0.49 | 0.60 | 0.75 |
| 12-22 23:19 | +5 | ZEC | DOWN | 0.58 | 0.63 | 0.15 |
| 12-22 23:19 | +10 stop | BTC | DOWN | 0.68 | 0.41 | -3.03 |
| 12-22 23:19 | +10 | BTC | DOWN | 0.67 | 0.78 | 0.81 |
| 12-22 23:19 | +5 | BTC | DOWN | 0.67 | 0.72 | 0.19 |
| 12-22 23:19 | +10 stop | XRP | DOWN | 0.58 | 0.37 | -2.45 |
| 12-22 23:18 | +10 stop | ETH | DOWN | 0.62 | 0.46 | -1.95 |
| 12-22 23:18 | +20 | ETH | DOWN | 0.62 | open |  |
| 12-22 23:18 | +15 | ETH | DOWN | 0.63 | open |  |
| 12-22 23:18 | +10 | ETH | DOWN | 0.63 | open |  |
| 12-22 23:18 | +5 | ETH | DOWN | 0.63 | 0.68 | 0.17 |
| 12-22 23:18 | +10 stop | DOGE | DOWN | 0.68 | 0.52 | -1.94 |
| 12-22 23:18 | +20 | DOGE | DOWN | 0.68 | open |  |
| 12-22 23:18 | +15 | DOGE | DOWN | 0.68 | open |  |
| 12-22 23:18 | +10 | DOGE | DOWN | 0.68 | 0.80 | 0.92 |
| 12-22 23:18 | +5 | DOGE | DOWN | 0.68 | 0.73 | 0.20 |

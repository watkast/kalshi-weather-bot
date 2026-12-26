# Range-Scalp Bot

*Updated Sat Dec 26 13:27 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 101699 | 88762 | 12937 (268) | 5 | $-26991.50 | -4.2% |
| **+10¢** | 75192 | 60027 | 15165 (327) | 6 | $-25747.51 | -5.5% |
| **+15¢** | 62890 | 46593 | 16297 (410) | 5 | $-23017.75 | -5.8% |
| **+20¢** | 55945 | 38788 | 17157 (509) | 5 | $-20751.91 | -5.9% |
| **+10¢ (15¢ stop)** | 122413 | 122047 | 366 (219) | 0 | $-43590.57 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-26 13:26 | +10 | SOL | DOWN | 0.68 | 0.78 | 0.71 |
| 12-26 13:26 | +10 stop | HYPE | DOWN | 0.64 | 0.84 | 1.73 |
| 12-26 13:26 | +10 stop | SOL | DOWN | 0.68 | 0.78 | 0.71 |
| 12-26 13:25 | +10 stop | BTC | DOWN | 0.65 | 0.80 | 1.22 |
| 12-26 13:24 | +10 stop | XRP | UP | 0.54 | 0.31 | -2.63 |
| 12-26 13:24 | +20 | XRP | UP | 0.54 | open |  |
| 12-26 13:24 | +15 | XRP | UP | 0.54 | open |  |
| 12-26 13:24 | +10 | XRP | UP | 0.54 | open |  |
| 12-26 13:24 | +5 | XRP | UP | 0.54 | open |  |
| 12-26 13:24 | +5 | BNB | DOWN | 0.67 | 0.72 | 0.19 |
| 12-26 13:23 | +10 stop | HYPE | UP | 0.58 | 0.41 | -2.05 |
| 12-26 13:23 | +10 stop | ZEC | DOWN | 0.69 | 0.81 | 0.95 |
| 12-26 13:23 | +10 stop | SOL | UP | 0.69 | 0.51 | -2.13 |
| 12-26 13:23 | +5 | SOL | UP | 0.69 | open |  |
| 12-26 13:23 | +10 stop | ETH | DOWN | 0.58 | 0.81 | 2.01 |
| 12-26 13:23 | +10 stop | HYPE | DOWN | 0.63 | 0.41 | -2.54 |
| 12-26 13:22 | +10 stop | BNB | UP | 0.55 | 0.39 | -1.95 |
| 12-26 13:22 | +15 | BNB | UP | 0.55 | open |  |
| 12-26 13:22 | +10 | BNB | UP | 0.55 | open |  |
| 12-26 13:22 | +5 | BNB | UP | 0.55 | 0.62 | 0.35 |
| 12-26 13:21 | +10 stop | BNB | UP | 0.63 | 0.76 | 1.00 |
| 12-26 13:21 | +10 stop | HYPE | DOWN | 0.54 | 0.65 | 0.76 |
| 12-26 13:21 | +10 stop | BTC | UP | 0.63 | 0.45 | -2.15 |
| 12-26 13:21 | +10 | BTC | UP | 0.63 | open |  |
| 12-26 13:21 | +5 | BTC | UP | 0.63 | open |  |
| 12-26 13:20 | +10 stop | ETH | UP | 0.58 | 0.72 | 1.07 |
| 12-26 13:20 | +5 | DOGE | DOWN | 0.61 | 0.67 | 0.27 |
| 12-26 13:20 | +10 stop | SOL | UP | 0.69 | 0.83 | 1.15 |
| 12-26 13:20 | +5 | BTC | UP | 0.60 | 0.69 | 0.58 |
| 12-26 13:20 | +20 | DOGE | DOWN | 0.59 | 0.80 | 1.81 |
| 12-26 13:20 | +5 | DOGE | DOWN | 0.59 | 0.69 | 0.68 |
| 12-26 13:20 | +15 | NEAR | DOWN | 0.69 | 0.88 | 1.67 |
| 12-26 13:20 | +5 | NEAR | DOWN | 0.69 | 0.79 | 0.73 |
| 12-26 13:19 | +15 | ETH | DOWN | 0.67 | 0.87 | 1.76 |
| 12-26 13:19 | +5 | ETH | DOWN | 0.67 | 0.81 | 1.13 |
| 12-26 13:18 | +10 | NEAR | DOWN | 0.62 | 0.72 | 0.68 |
| 12-26 13:18 | +10 stop | BNB | DOWN | 0.53 | 0.37 | -1.95 |
| 12-26 13:18 | +10 stop | DOGE | DOWN | 0.65 | 0.49 | -1.94 |
| 12-26 13:18 | +15 | DOGE | DOWN | 0.65 | 0.80 | 1.22 |
| 12-26 13:18 | +10 stop | NEAR | DOWN | 0.63 | 0.73 | 0.70 |

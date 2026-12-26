# Range-Scalp Bot

*Updated Sat Dec 26 12:16 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 101610 | 88677 | 12933 (268) | 2 | $-27017.07 | -4.2% |
| **+10¢** | 75133 | 59974 | 15159 (327) | 2 | $-25772.31 | -5.5% |
| **+15¢** | 62839 | 46549 | 16290 (410) | 2 | $-23041.13 | -5.8% |
| **+20¢** | 55903 | 38753 | 17150 (509) | 2 | $-20782.05 | -5.9% |
| **+10¢ (15¢ stop)** | 122305 | 121939 | 366 (219) | 2 | $-43560.64 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-26 12:15 | +10 stop | BTC | DOWN | 0.62 | open |  |
| 12-26 12:15 | +20 | BTC | DOWN | 0.61 | open |  |
| 12-26 12:15 | +15 | BTC | DOWN | 0.61 | open |  |
| 12-26 12:15 | +10 | BTC | DOWN | 0.61 | open |  |
| 12-26 12:15 | +5 | BTC | DOWN | 0.61 | open |  |
| 12-26 12:15 | +10 stop | ETH | DOWN | 0.64 | open |  |
| 12-26 12:15 | +20 | ETH | DOWN | 0.64 | open |  |
| 12-26 12:15 | +15 | ETH | DOWN | 0.64 | open |  |
| 12-26 12:15 | +10 | ETH | DOWN | 0.64 | open |  |
| 12-26 12:15 | +5 | ETH | DOWN | 0.64 | open |  |
| 12-26 12:12 | +10 stop | ZEC | UP | 0.62 | 0.29 | -3.62 |
| 12-26 12:12 | +10 | ZEC | UP | 0.65 | no | -6.66 |
| 12-26 12:12 | +5 | ZEC | UP | 0.66 | no | -6.76 |
| 12-26 12:11 | +10 stop | BTC | UP | 0.58 | 0.33 | -2.84 |
| 12-26 12:11 | +10 stop | SOL | DOWN | 0.69 | 0.90 | 1.90 |
| 12-26 12:11 | +5 | SOL | DOWN | 0.68 | 0.73 | 0.20 |
| 12-26 12:10 | +10 stop | DOGE | UP | 0.60 | 0.37 | -2.69 |
| 12-26 12:10 | +10 stop | SOL | UP | 0.39 | 0.59 | 1.66 |
| 12-26 12:10 | +5 | SOL | UP | 0.39 | 0.59 | 1.66 |
| 12-26 12:10 | +10 stop | SOL | UP | 0.55 | 0.68 | 0.96 |
| 12-26 12:10 | +20 | SOL | UP | 0.60 | no | -6.17 |
| 12-26 12:10 | +15 | SOL | UP | 0.60 | no | -6.17 |
| 12-26 12:10 | +10 | SOL | UP | 0.60 | no | -6.17 |
| 12-26 12:10 | +5 | SOL | UP | 0.60 | 0.68 | 0.47 |
| 12-26 12:10 | +10 stop | NEAR | DOWN | 0.60 | 0.71 | 0.78 |
| 12-26 12:08 | +10 stop | BTC | UP | 0.71 | 0.55 | -1.93 |
| 12-26 12:07 | +10 stop | NEAR | UP | 0.69 | 0.53 | -1.92 |
| 12-26 12:05 | +10 stop | DOGE | UP | 0.70 | 0.82 | 0.94 |
| 12-26 12:04 | +10 stop | BTC | UP | 0.58 | 0.69 | 0.77 |
| 12-26 12:03 | +10 stop | DOGE | UP | 0.50 | 0.61 | 0.75 |
| 12-26 12:03 | +10 stop | ETH | UP | 0.55 | 0.69 | 1.07 |
| 12-26 12:03 | +5 | BNB | UP | 0.50 | 0.59 | 0.55 |
| 12-26 12:03 | +10 stop | ZEC | UP | 0.49 | 0.71 | 1.87 |
| 12-26 12:03 | +10 | ZEC | UP | 0.49 | 0.71 | 1.87 |
| 12-26 12:03 | +5 | ZEC | UP | 0.49 | 0.58 | 0.54 |
| 12-26 12:03 | +10 stop | XRP | UP | 0.65 | 0.80 | 1.22 |
| 12-26 12:03 | +10 stop | SOL | UP | 0.64 | 0.77 | 1.00 |
| 12-26 12:03 | +20 | SOL | UP | 0.64 | 0.89 | 2.26 |
| 12-26 12:03 | +15 | SOL | UP | 0.64 | 0.79 | 1.21 |
| 12-26 12:03 | +10 | SOL | UP | 0.63 | 0.77 | 1.10 |

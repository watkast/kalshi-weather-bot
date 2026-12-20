# Range-Scalp Bot

*Updated Sun Dec 20 18:14 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 93566 | 81610 | 11956 (246) | 1 | $-25152.59 | -4.3% |
| **+10¢** | 69361 | 55367 | 13994 (303) | 2 | $-23812.17 | -5.5% |
| **+15¢** | 58053 | 42998 | 15055 (385) | 2 | $-21361.41 | -5.9% |
| **+20¢** | 51636 | 35815 | 15821 (470) | 2 | $-19196.84 | -5.9% |
| **+10¢ (15¢ stop)** | 113094 | 112767 | 327 (197) | 0 | $-40890.06 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-20 18:12 | +5 | BNB | UP | 0.65 | 0.77 | 0.91 |
| 12-20 18:11 | +10 stop | XRP | DOWN | 0.69 | 0.29 | -4.30 |
| 12-20 18:11 | +10 stop | BNB | UP | 0.54 | 0.67 | 0.96 |
| 12-20 18:11 | +5 | BNB | UP | 0.52 | 0.59 | 0.35 |
| 12-20 18:10 | +5 | BNB | DOWN | 0.46 | 0.53 | 0.34 |
| 12-20 18:09 | +5 | BNB | DOWN | 0.58 | 0.67 | 0.56 |
| 12-20 18:07 | +10 stop | HYPE | DOWN | 0.62 | 0.76 | 1.10 |
| 12-20 18:07 | +10 | HYPE | DOWN | 0.62 | 0.76 | 1.10 |
| 12-20 18:07 | +5 | HYPE | DOWN | 0.62 | 0.68 | 0.27 |
| 12-20 18:07 | +10 stop | BNB | DOWN | 0.58 | 0.36 | -2.55 |
| 12-20 18:07 | +10 | BNB | DOWN | 0.58 | open |  |
| 12-20 18:07 | +5 | BNB | DOWN | 0.58 | 0.66 | 0.46 |
| 12-20 18:07 | +10 stop | BTC | UP | 0.66 | 0.81 | 1.23 |
| 12-20 18:07 | +10 stop | XRP | DOWN | 0.57 | 0.73 | 1.28 |
| 12-20 18:05 | +20 | BNB | DOWN | 0.66 | open |  |
| 12-20 18:05 | +15 | BNB | DOWN | 0.66 | open |  |
| 12-20 18:05 | +5 | BNB | DOWN | 0.66 | 0.71 | 0.19 |
| 12-20 18:05 | +10 stop | XRP | DOWN | 0.62 | 0.73 | 0.79 |
| 12-20 18:04 | +10 stop | BNB | UP | 0.41 | 0.24 | -2.00 |
| 12-20 18:03 | +10 | ZEC | DOWN | 0.70 | 0.81 | 0.84 |
| 12-20 18:03 | +10 stop | XRP | UP | 0.58 | 0.36 | -2.55 |
| 12-20 18:03 | +20 | XRP | UP | 0.58 | 0.79 | 1.80 |
| 12-20 18:03 | +15 | XRP | UP | 0.57 | 0.79 | 1.90 |
| 12-20 18:03 | +10 | XRP | UP | 0.57 | 0.70 | 0.97 |
| 12-20 18:03 | +5 | XRP | UP | 0.57 | 0.70 | 0.97 |
| 12-20 18:02 | +10 stop | BNB | DOWN | 0.61 | 0.45 | -1.95 |
| 12-20 18:02 | +10 | BNB | DOWN | 0.61 | 0.71 | 0.68 |
| 12-20 18:02 | +5 | BNB | DOWN | 0.61 | 0.70 | 0.58 |
| 12-20 18:02 | +10 stop | BTC | DOWN | 0.61 | 0.45 | -1.95 |
| 12-20 18:02 | +20 | BTC | DOWN | 0.61 | open |  |
| 12-20 18:02 | +15 | BTC | DOWN | 0.61 | open |  |
| 12-20 18:02 | +10 | BTC | DOWN | 0.61 | open |  |
| 12-20 18:02 | +5 | BTC | DOWN | 0.61 | open |  |
| 12-20 18:02 | +5 | ETH | DOWN | 0.59 | 0.74 | 1.18 |
| 12-20 18:02 | +10 stop | HYPE | DOWN | 0.67 | 0.78 | 0.81 |
| 12-20 18:02 | +20 | HYPE | DOWN | 0.67 | 0.94 | 2.47 |
| 12-20 18:02 | +15 | HYPE | DOWN | 0.67 | 0.82 | 1.23 |
| 12-20 18:02 | +10 | HYPE | DOWN | 0.68 | 0.78 | 0.71 |
| 12-20 18:02 | +5 | HYPE | DOWN | 0.68 | 0.78 | 0.71 |
| 12-20 18:02 | +5 | SOL | DOWN | 0.69 | 0.74 | 0.21 |

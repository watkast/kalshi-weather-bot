# Range-Scalp Bot

*Updated Sat Dec 26 13:38 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 101710 | 88769 | 12941 (268) | 5 | $-27014.43 | -4.2% |
| **+10¢** | 75202 | 60032 | 15170 (327) | 6 | $-25770.41 | -5.5% |
| **+15¢** | 62895 | 46594 | 16301 (410) | 9 | $-23038.19 | -5.8% |
| **+20¢** | 55950 | 38789 | 17161 (509) | 9 | $-20772.84 | -5.9% |
| **+10¢ (15¢ stop)** | 122426 | 122060 | 366 (219) | 3 | $-43611.14 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-26 13:37 | +10 stop | BNB | DOWN | 0.70 | open |  |
| 12-26 13:36 | +10 | XRP | DOWN | 0.59 | 0.70 | 0.78 |
| 12-26 13:36 | +10 stop | XRP | DOWN | 0.66 | open |  |
| 12-26 13:35 | +10 stop | BNB | UP | 0.54 | 0.23 | -3.41 |
| 12-26 13:35 | +10 stop | ETH | UP | 0.60 | open |  |
| 12-26 13:34 | +10 stop | SOL | UP | 0.66 | 0.77 | 0.81 |
| 12-26 13:34 | +20 | SOL | UP | 0.66 | open |  |
| 12-26 13:34 | +15 | SOL | UP | 0.66 | open |  |
| 12-26 13:34 | +10 | SOL | UP | 0.66 | 0.77 | 0.81 |
| 12-26 13:34 | +5 | SOL | UP | 0.66 | 0.72 | 0.29 |
| 12-26 13:32 | +10 stop | ETH | UP | 0.67 | 0.51 | -1.94 |
| 12-26 13:32 | +10 stop | XRP | UP | 0.69 | 0.48 | -2.43 |
| 12-26 13:32 | +5 | XRP | UP | 0.69 | open |  |
| 12-26 13:31 | +10 stop | BNB | UP | 0.71 | 0.54 | -2.03 |
| 12-26 13:31 | +20 | BNB | UP | 0.71 | open |  |
| 12-26 13:31 | +15 | BNB | UP | 0.71 | open |  |
| 12-26 13:31 | +10 | BNB | UP | 0.71 | open |  |
| 12-26 13:31 | +5 | BNB | UP | 0.71 | open |  |
| 12-26 13:31 | +10 stop | ZEC | UP | 0.70 | 0.80 | 0.73 |
| 12-26 13:31 | +10 stop | DOGE | UP | 0.71 | 0.55 | -1.93 |
| 12-26 13:31 | +20 | DOGE | UP | 0.71 | open |  |
| 12-26 13:31 | +15 | DOGE | UP | 0.71 | open |  |
| 12-26 13:31 | +10 | DOGE | UP | 0.71 | open |  |
| 12-26 13:31 | +5 | DOGE | UP | 0.71 | 0.77 | 0.32 |
| 12-26 13:31 | +5 | HYPE | UP | 0.69 | 0.75 | 0.31 |
| 12-26 13:31 | +10 stop | NEAR | UP | 0.70 | 0.83 | 1.05 |
| 12-26 13:31 | +20 | NEAR | UP | 0.70 | open |  |
| 12-26 13:31 | +15 | NEAR | UP | 0.70 | open |  |
| 12-26 13:31 | +10 | NEAR | UP | 0.70 | 0.83 | 1.05 |
| 12-26 13:31 | +5 | NEAR | UP | 0.70 | 0.77 | 0.42 |
| 12-26 13:31 | +10 stop | XRP | DOWN | 0.57 | 0.38 | -2.25 |
| 12-26 13:31 | +20 | XRP | DOWN | 0.57 | open |  |
| 12-26 13:31 | +15 | XRP | DOWN | 0.57 | open |  |
| 12-26 13:31 | +10 | XRP | DOWN | 0.57 | 0.69 | 0.87 |
| 12-26 13:31 | +5 | XRP | DOWN | 0.57 | 0.63 | 0.25 |
| 12-26 13:30 | +10 stop | BTC | DOWN | 0.60 | 0.45 | -1.85 |
| 12-26 13:30 | +20 | BTC | DOWN | 0.60 | open |  |
| 12-26 13:30 | +15 | BTC | DOWN | 0.60 | open |  |
| 12-26 13:30 | +10 | BTC | DOWN | 0.60 | open |  |
| 12-26 13:30 | +5 | BTC | DOWN | 0.60 | open |  |

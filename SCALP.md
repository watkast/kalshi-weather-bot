# Range-Scalp Bot

*Updated Wed Dec 23 15:52 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 97519 | 85073 | 12446 (251) | 4 | $-26233.07 | -4.3% |
| **+10¢** | 72185 | 57616 | 14569 (307) | 5 | $-24903.04 | -5.5% |
| **+15¢** | 60436 | 44768 | 15668 (391) | 5 | $-22277.39 | -5.9% |
| **+20¢** | 53737 | 37258 | 16479 (483) | 6 | $-20074.25 | -6.0% |
| **+10¢ (15¢ stop)** | 117650 | 117308 | 342 (203) | 0 | $-42371.41 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-23 15:50 | +10 stop | NEAR | UP | 0.57 | 0.82 | 2.21 |
| 12-23 15:50 | +10 stop | ZEC | UP | 0.71 | 0.53 | -2.10 |
| 12-23 15:48 | +10 stop | BTC | UP | 0.71 | 0.81 | 0.74 |
| 12-23 15:48 | +20 | BTC | UP | 0.71 | 0.93 | 2.00 |
| 12-23 15:48 | +15 | BTC | UP | 0.71 | 0.86 | 1.26 |
| 12-23 15:48 | +10 | BTC | UP | 0.71 | 0.81 | 0.74 |
| 12-23 15:48 | +5 | NEAR | DOWN | 0.54 | open |  |
| 12-23 15:48 | +10 stop | DOGE | UP | 0.65 | 0.80 | 1.22 |
| 12-23 15:48 | +20 | DOGE | UP | 0.65 | 0.85 | 1.75 |
| 12-23 15:48 | +15 | DOGE | UP | 0.65 | 0.80 | 1.22 |
| 12-23 15:48 | +10 | DOGE | UP | 0.65 | 0.80 | 1.22 |
| 12-23 15:48 | +5 | DOGE | UP | 0.65 | 0.70 | 0.19 |
| 12-23 15:47 | +10 stop | BNB | UP | 0.66 | 0.76 | 0.71 |
| 12-23 15:47 | +10 stop | HYPE | UP | 0.62 | 0.73 | 0.80 |
| 12-23 15:47 | +10 stop | XRP | UP | 0.71 | 0.82 | 0.84 |
| 12-23 15:47 | +5 | BNB | UP | 0.62 | 0.70 | 0.48 |
| 12-23 15:47 | +10 stop | SOL | UP | 0.67 | 0.82 | 1.23 |
| 12-23 15:47 | +20 | SOL | UP | 0.67 | open |  |
| 12-23 15:47 | +15 | SOL | UP | 0.67 | 0.82 | 1.23 |
| 12-23 15:47 | +10 | SOL | UP | 0.67 | 0.82 | 1.23 |
| 12-23 15:47 | +5 | SOL | UP | 0.67 | 0.74 | 0.40 |
| 12-23 15:46 | +10 stop | NEAR | DOWN | 0.61 | 0.46 | -1.85 |
| 12-23 15:46 | +20 | NEAR | DOWN | 0.60 | open |  |
| 12-23 15:46 | +15 | NEAR | DOWN | 0.59 | open |  |
| 12-23 15:46 | +10 | NEAR | DOWN | 0.59 | open |  |
| 12-23 15:46 | +5 | NEAR | DOWN | 0.59 | 0.65 | 0.27 |
| 12-23 15:46 | +10 stop | BNB | DOWN | 0.51 | 0.35 | -1.94 |
| 12-23 15:46 | +20 | BNB | DOWN | 0.51 | open |  |
| 12-23 15:46 | +15 | BNB | DOWN | 0.51 | open |  |
| 12-23 15:46 | +10 | BNB | DOWN | 0.51 | open |  |
| 12-23 15:46 | +5 | BNB | DOWN | 0.51 | 0.57 | 0.24 |
| 12-23 15:46 | +10 stop | XRP | DOWN | 0.58 | 0.41 | -2.05 |
| 12-23 15:46 | +20 | XRP | DOWN | 0.58 | open |  |
| 12-23 15:46 | +15 | XRP | DOWN | 0.57 | open |  |
| 12-23 15:46 | +10 | XRP | DOWN | 0.57 | open |  |
| 12-23 15:46 | +5 | XRP | DOWN | 0.57 | open |  |
| 12-23 15:46 | +10 stop | ZEC | DOWN | 0.70 | 0.50 | -2.33 |
| 12-23 15:46 | +20 | ZEC | DOWN | 0.70 | open |  |
| 12-23 15:46 | +15 | ZEC | DOWN | 0.70 | open |  |
| 12-23 15:46 | +10 | ZEC | DOWN | 0.70 | open |  |

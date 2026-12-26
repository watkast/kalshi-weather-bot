# Range-Scalp Bot

*Updated Sat Dec 26 12:06 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 101601 | 88669 | 12932 (268) | 5 | $-27020.35 | -4.2% |
| **+10¢** | 75125 | 59969 | 15156 (327) | 6 | $-25762.33 | -5.5% |
| **+15¢** | 62831 | 46543 | 16288 (410) | 7 | $-23041.55 | -5.8% |
| **+20¢** | 55893 | 38745 | 17148 (509) | 9 | $-20792.46 | -5.9% |
| **+10¢ (15¢ stop)** | 122294 | 121928 | 366 (219) | 2 | $-43550.85 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-26 12:05 | +10 stop | DOGE | UP | 0.70 | open |  |
| 12-26 12:04 | +10 stop | BTC | UP | 0.58 | 0.69 | 0.77 |
| 12-26 12:03 | +10 stop | DOGE | UP | 0.50 | 0.61 | 0.75 |
| 12-26 12:03 | +10 stop | ETH | UP | 0.55 | 0.69 | 1.07 |
| 12-26 12:03 | +5 | BNB | UP | 0.50 | 0.59 | 0.55 |
| 12-26 12:03 | +10 stop | ZEC | UP | 0.49 | 0.71 | 1.87 |
| 12-26 12:03 | +10 | ZEC | UP | 0.49 | 0.71 | 1.87 |
| 12-26 12:03 | +5 | ZEC | UP | 0.49 | 0.58 | 0.54 |
| 12-26 12:03 | +10 stop | XRP | UP | 0.65 | 0.80 | 1.22 |
| 12-26 12:03 | +10 stop | SOL | UP | 0.64 | 0.77 | 1.00 |
| 12-26 12:03 | +20 | SOL | UP | 0.64 | open |  |
| 12-26 12:03 | +15 | SOL | UP | 0.64 | 0.79 | 1.21 |
| 12-26 12:03 | +10 | SOL | UP | 0.63 | 0.77 | 1.10 |
| 12-26 12:03 | +5 | SOL | UP | 0.63 | 0.69 | 0.28 |
| 12-26 12:02 | +10 stop | NEAR | DOWN | 0.62 | open |  |
| 12-26 12:02 | +10 stop | HYPE | UP | 0.64 | 0.79 | 1.21 |
| 12-26 12:02 | +15 | HYPE | UP | 0.64 | 0.79 | 1.21 |
| 12-26 12:02 | +10 | HYPE | UP | 0.64 | 0.79 | 1.21 |
| 12-26 12:02 | +5 | HYPE | UP | 0.64 | 0.72 | 0.48 |
| 12-26 12:02 | +10 stop | HYPE | DOWN | 0.39 | 0.57 | 1.45 |
| 12-26 12:02 | +20 | HYPE | DOWN | 0.39 | open |  |
| 12-26 12:02 | +15 | HYPE | DOWN | 0.39 | 0.57 | 1.45 |
| 12-26 12:02 | +10 | HYPE | DOWN | 0.39 | 0.57 | 1.45 |
| 12-26 12:02 | +5 | HYPE | DOWN | 0.39 | 0.57 | 1.45 |
| 12-26 12:02 | +10 stop | ZEC | DOWN | 0.48 | 0.61 | 0.95 |
| 12-26 12:02 | +20 | ZEC | DOWN | 0.48 | open |  |
| 12-26 12:02 | +15 | ZEC | DOWN | 0.48 | open |  |
| 12-26 12:02 | +10 | ZEC | DOWN | 0.48 | 0.61 | 0.95 |
| 12-26 12:02 | +5 | ZEC | DOWN | 0.48 | 0.61 | 0.95 |
| 12-26 12:01 | +10 stop | NEAR | DOWN | 0.67 | 0.51 | -1.94 |
| 12-26 12:01 | +20 | NEAR | DOWN | 0.67 | open |  |
| 12-26 12:01 | +15 | NEAR | DOWN | 0.67 | open |  |
| 12-26 12:01 | +10 | NEAR | DOWN | 0.67 | open |  |
| 12-26 12:01 | +5 | NEAR | DOWN | 0.67 | open |  |
| 12-26 12:01 | +10 stop | XRP | DOWN | 0.66 | 0.45 | -2.44 |
| 12-26 12:01 | +20 | XRP | DOWN | 0.66 | open |  |
| 12-26 12:01 | +15 | XRP | DOWN | 0.66 | open |  |
| 12-26 12:01 | +10 | XRP | DOWN | 0.66 | open |  |
| 12-26 12:01 | +5 | XRP | DOWN | 0.66 | open |  |
| 12-26 12:01 | +10 stop | BNB | DOWN | 0.53 | 0.34 | -2.24 |

# Range-Scalp Bot

*Updated Wed Dec 23 23:50 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 97978 | 85473 | 12505 (251) | 3 | $-26377.24 | -4.3% |
| **+10¢** | 72520 | 57884 | 14636 (307) | 3 | $-25022.47 | -5.5% |
| **+15¢** | 60708 | 44967 | 15741 (391) | 4 | $-22406.10 | -5.9% |
| **+20¢** | 53984 | 37428 | 16556 (483) | 6 | $-20194.47 | -6.0% |
| **+10¢ (15¢ stop)** | 118176 | 117834 | 342 (203) | 2 | $-42513.09 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-23 23:50 | +10 stop | BTC | UP | 0.54 | open |  |
| 12-23 23:50 | +10 | BTC | UP | 0.55 | open |  |
| 12-23 23:50 | +5 | BTC | UP | 0.55 | open |  |
| 12-23 23:50 | +10 stop | XRP | UP | 0.66 | open |  |
| 12-23 23:50 | +10 | XRP | UP | 0.66 | open |  |
| 12-23 23:50 | +5 | XRP | UP | 0.65 | open |  |
| 12-23 23:49 | +5 | BTC | DOWN | 0.43 | 0.68 | 2.16 |
| 12-23 23:48 | +5 | DOGE | UP | 0.63 | 0.71 | 0.48 |
| 12-23 23:48 | +5 | SOL | UP | 0.63 | 0.72 | 0.58 |
| 12-23 23:48 | +10 stop | XRP | UP | 0.63 | 0.74 | 0.79 |
| 12-23 23:48 | +10 | XRP | UP | 0.63 | 0.74 | 0.79 |
| 12-23 23:48 | +5 | XRP | UP | 0.63 | 0.74 | 0.79 |
| 12-23 23:47 | +10 stop | BTC | DOWN | 0.54 | 0.68 | 1.06 |
| 12-23 23:47 | +20 | BTC | DOWN | 0.54 | open |  |
| 12-23 23:47 | +15 | BTC | DOWN | 0.54 | open |  |
| 12-23 23:47 | +10 | BTC | DOWN | 0.54 | 0.68 | 1.06 |
| 12-23 23:47 | +5 | BTC | DOWN | 0.54 | 0.62 | 0.45 |
| 12-23 23:47 | +5 | HYPE | UP | 0.69 | 0.76 | 0.43 |
| 12-23 23:47 | +10 stop | SOL | UP | 0.55 | 0.72 | 1.37 |
| 12-23 23:47 | +20 | SOL | UP | 0.55 | open |  |
| 12-23 23:47 | +15 | SOL | UP | 0.55 | 0.72 | 1.37 |
| 12-23 23:47 | +10 | SOL | UP | 0.55 | 0.72 | 1.37 |
| 12-23 23:47 | +5 | SOL | UP | 0.55 | 0.60 | 0.15 |
| 12-23 23:46 | +10 stop | ZEC | UP | 0.61 | 0.73 | 0.87 |
| 12-23 23:46 | +20 | ZEC | UP | 0.61 | 0.83 | 1.91 |
| 12-23 23:46 | +15 | ZEC | UP | 0.61 | 0.77 | 1.28 |
| 12-23 23:46 | +10 | ZEC | UP | 0.61 | 0.73 | 0.92 |
| 12-23 23:46 | +5 | ZEC | UP | 0.61 | 0.70 | 0.61 |
| 12-23 23:46 | +10 stop | BNB | UP | 0.70 | 0.81 | 0.84 |
| 12-23 23:46 | +20 | BNB | UP | 0.70 | open |  |
| 12-23 23:46 | +15 | BNB | UP | 0.70 | open |  |
| 12-23 23:46 | +10 | BNB | UP | 0.70 | 0.81 | 0.84 |
| 12-23 23:46 | +5 | BNB | UP | 0.70 | 0.81 | 0.84 |
| 12-23 23:46 | +10 stop | NEAR | UP | 0.65 | 0.77 | 0.91 |
| 12-23 23:46 | +20 | NEAR | UP | 0.65 | 0.88 | 2.06 |
| 12-23 23:46 | +15 | NEAR | UP | 0.65 | 0.81 | 1.33 |
| 12-23 23:46 | +10 | NEAR | UP | 0.65 | 0.77 | 0.91 |
| 12-23 23:46 | +5 | NEAR | UP | 0.65 | 0.74 | 0.60 |
| 12-23 23:46 | +10 stop | DOGE | UP | 0.64 | 0.78 | 1.10 |
| 12-23 23:46 | +20 | DOGE | UP | 0.64 | open |  |

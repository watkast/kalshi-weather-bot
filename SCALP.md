# Range-Scalp Bot

*Updated Fri Dec 11 11:22 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 84528 | 73729 | 10799 (208) | 1 | $-22857.13 | -4.3% |
| **+10¢** | 62769 | 50126 | 12643 (261) | 1 | $-21601.71 | -5.5% |
| **+15¢** | 52543 | 38925 | 13618 (327) | 2 | $-19589.14 | -5.9% |
| **+20¢** | 46763 | 32442 | 14321 (404) | 2 | $-17671.68 | -6.0% |
| **+10¢ (15¢ stop)** | 102550 | 102273 | 277 (168) | 0 | $-37747.34 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-11 11:21 | +5 | DOGE | UP | 0.59 | open |  |
| 12-11 11:21 | +10 stop | DOGE | UP | 0.56 | 0.37 | -2.25 |
| 12-11 11:21 | +15 | DOGE | UP | 0.56 | open |  |
| 12-11 11:21 | +10 | DOGE | UP | 0.56 | open |  |
| 12-11 11:21 | +5 | DOGE | UP | 0.56 | 0.64 | 0.45 |
| 12-11 11:17 | +10 stop | XRP | UP | 0.68 | 0.81 | 1.03 |
| 12-11 11:17 | +20 | XRP | UP | 0.68 | 0.91 | 2.07 |
| 12-11 11:17 | +15 | XRP | UP | 0.68 | 0.84 | 1.34 |
| 12-11 11:17 | +10 | XRP | UP | 0.68 | 0.81 | 1.03 |
| 12-11 11:17 | +5 | XRP | UP | 0.68 | 0.75 | 0.40 |
| 12-11 11:16 | +10 stop | SOL | UP | 0.67 | 0.83 | 1.34 |
| 12-11 11:16 | +20 | SOL | UP | 0.67 | 0.87 | 1.76 |
| 12-11 11:16 | +15 | SOL | UP | 0.67 | 0.83 | 1.34 |
| 12-11 11:16 | +10 | SOL | UP | 0.67 | 0.83 | 1.34 |
| 12-11 11:16 | +5 | SOL | UP | 0.67 | 0.75 | 0.50 |
| 12-11 11:16 | +10 stop | DOGE | UP | 0.67 | 0.80 | 1.02 |
| 12-11 11:16 | +20 | DOGE | UP | 0.67 | open |  |
| 12-11 11:16 | +15 | DOGE | UP | 0.67 | 0.86 | 1.65 |
| 12-11 11:16 | +10 | DOGE | UP | 0.67 | 0.80 | 1.02 |
| 12-11 11:16 | +5 | DOGE | UP | 0.67 | 0.80 | 1.02 |
| 12-11 11:16 | +10 stop | NEAR | DOWN | 0.47 | 0.58 | 0.74 |
| 12-11 11:16 | +20 | NEAR | DOWN | 0.47 | open |  |
| 12-11 11:16 | +15 | NEAR | DOWN | 0.47 | open |  |
| 12-11 11:16 | +10 | NEAR | DOWN | 0.47 | 0.58 | 0.74 |
| 12-11 11:16 | +5 | NEAR | DOWN | 0.47 | 0.58 | 0.74 |
| 12-11 11:13 | +10 stop | BTC | DOWN | 0.66 | 0.78 | 0.91 |
| 12-11 11:11 | +10 stop | SOL | DOWN | 0.65 | 0.84 | 1.64 |
| 12-11 11:11 | +20 | SOL | DOWN | 0.64 | 0.84 | 1.73 |
| 12-11 11:11 | +15 | SOL | DOWN | 0.64 | 0.84 | 1.73 |
| 12-11 11:11 | +10 | SOL | DOWN | 0.64 | 0.84 | 1.73 |
| 12-11 11:11 | +5 | SOL | DOWN | 0.65 | 0.84 | 1.64 |
| 12-11 11:09 | +10 | BTC | DOWN | 0.67 | 0.78 | 0.81 |
| 12-11 11:09 | +5 | BTC | DOWN | 0.67 | 0.78 | 0.81 |
| 12-11 11:06 | +10 stop | NEAR | UP | 0.65 | 0.48 | -2.04 |
| 12-11 11:06 | +10 stop | BTC | DOWN | 0.69 | 0.49 | -2.33 |
| 12-11 11:05 | +10 stop | ETH | UP | 0.58 | 0.41 | -2.05 |
| 12-11 11:05 | +10 stop | BNB | DOWN | 0.70 | 0.83 | 1.05 |
| 12-11 11:05 | +20 | BNB | DOWN | 0.70 | 0.91 | 1.86 |
| 12-11 11:05 | +15 | BNB | DOWN | 0.70 | 0.91 | 1.86 |
| 12-11 11:05 | +10 | BNB | DOWN | 0.70 | 0.83 | 1.05 |

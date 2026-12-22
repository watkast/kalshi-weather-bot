# Range-Scalp Bot

*Updated Tue Dec 22 22:02 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 96492 | 84169 | 12323 (251) | 1 | $-25958.20 | -4.3% |
| **+10¢** | 71438 | 57014 | 14424 (307) | 1 | $-24632.15 | -5.5% |
| **+15¢** | 59796 | 44276 | 15520 (391) | 1 | $-22146.81 | -5.9% |
| **+20¢** | 53155 | 36829 | 16326 (481) | 4 | $-20057.77 | -6.0% |
| **+10¢ (15¢ stop)** | 116465 | 116123 | 342 (203) | 1 | $-42076.70 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-22 22:02 | +5 | DOGE | UP | 0.70 | open |  |
| 12-22 22:02 | +10 stop | DOGE | UP | 0.70 | open |  |
| 12-22 22:02 | +20 | DOGE | UP | 0.70 | open |  |
| 12-22 22:02 | +15 | DOGE | UP | 0.71 | open |  |
| 12-22 22:02 | +10 | DOGE | UP | 0.71 | open |  |
| 12-22 22:02 | +10 stop | ETH | DOWN | 0.38 | 0.55 | 1.35 |
| 12-22 22:02 | +20 | ETH | DOWN | 0.39 | open |  |
| 12-22 22:02 | +15 | ETH | DOWN | 0.40 | 0.55 | 1.15 |
| 12-22 22:02 | +10 | ETH | DOWN | 0.40 | 0.55 | 1.15 |
| 12-22 22:02 | +5 | ETH | DOWN | 0.40 | 0.55 | 1.15 |
| 12-22 22:01 | +10 stop | BNB | UP | 0.62 | 0.82 | 1.72 |
| 12-22 22:01 | +20 | BNB | UP | 0.62 | 0.82 | 1.72 |
| 12-22 22:01 | +15 | BNB | UP | 0.62 | 0.82 | 1.72 |
| 12-22 22:01 | +10 | BNB | UP | 0.62 | 0.82 | 1.72 |
| 12-22 22:01 | +5 | BNB | UP | 0.62 | 0.82 | 1.72 |
| 12-22 22:01 | +10 stop | SOL | UP | 0.55 | 0.69 | 1.07 |
| 12-22 22:01 | +20 | SOL | UP | 0.55 | open |  |
| 12-22 22:01 | +15 | SOL | UP | 0.55 | 0.74 | 1.58 |
| 12-22 22:01 | +10 | SOL | UP | 0.55 | 0.69 | 1.07 |
| 12-22 22:01 | +5 | SOL | UP | 0.55 | 0.69 | 1.07 |
| 12-22 22:01 | +10 stop | NEAR | UP | 0.53 | 0.71 | 1.47 |
| 12-22 22:01 | +20 | NEAR | UP | 0.53 | open |  |
| 12-22 22:01 | +15 | NEAR | UP | 0.53 | 0.71 | 1.47 |
| 12-22 22:01 | +10 | NEAR | UP | 0.53 | 0.71 | 1.47 |
| 12-22 22:01 | +5 | NEAR | UP | 0.53 | 0.58 | 0.14 |
| 12-22 21:56 | +10 stop | NEAR | DOWN | 0.64 | 0.74 | 0.69 |
| 12-22 21:55 | +10 stop | NEAR | UP | 0.70 | 0.52 | -2.13 |
| 12-22 21:54 | +10 stop | NEAR | DOWN | 0.57 | 0.31 | -2.90 |
| 12-22 21:54 | +20 | NEAR | DOWN | 0.57 | 0.85 | 2.56 |
| 12-22 21:54 | +15 | NEAR | DOWN | 0.57 | 0.74 | 1.41 |
| 12-22 21:54 | +10 | NEAR | DOWN | 0.57 | 0.74 | 1.41 |
| 12-22 21:54 | +5 | NEAR | DOWN | 0.57 | 0.66 | 0.59 |
| 12-22 21:42 | +10 stop | SOL | DOWN | 0.53 | 0.14 | -4.17 |
| 12-22 21:41 | +10 stop | BTC | DOWN | 0.60 | 0.78 | 1.50 |
| 12-22 21:38 | +10 stop | BTC | DOWN | 0.64 | 0.82 | 1.52 |
| 12-22 21:37 | +10 stop | ETH | UP | 0.70 | 0.82 | 0.94 |
| 12-22 21:37 | +15 | ETH | UP | 0.70 | 0.91 | 1.88 |
| 12-22 21:37 | +10 | ETH | UP | 0.70 | 0.82 | 0.94 |
| 12-22 21:37 | +5 | ETH | UP | 0.68 | 0.74 | 0.30 |
| 12-22 21:36 | +10 stop | BNB | DOWN | 0.53 | 0.37 | -1.95 |

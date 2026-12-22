# Range-Scalp Bot

*Updated Tue Dec 22 21:45 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 96487 | 84164 | 12323 (251) | 0 | $-25962.87 | -4.3% |
| **+10¢** | 71433 | 57009 | 14424 (307) | 0 | $-24638.97 | -5.5% |
| **+15¢** | 59791 | 44271 | 15520 (391) | 0 | $-22154.14 | -5.9% |
| **+20¢** | 53153 | 36827 | 16326 (481) | 0 | $-20062.05 | -6.0% |
| **+10¢ (15¢ stop)** | 116458 | 116116 | 342 (203) | 0 | $-42077.97 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-22 21:42 | +10 stop | SOL | DOWN | 0.53 | 0.14 | -4.17 |
| 12-22 21:41 | +10 stop | BTC | DOWN | 0.60 | 0.78 | 1.50 |
| 12-22 21:38 | +10 stop | BTC | DOWN | 0.64 | 0.82 | 1.52 |
| 12-22 21:37 | +10 stop | ETH | UP | 0.70 | 0.82 | 0.94 |
| 12-22 21:37 | +15 | ETH | UP | 0.70 | 0.91 | 1.88 |
| 12-22 21:37 | +10 | ETH | UP | 0.70 | 0.82 | 0.94 |
| 12-22 21:37 | +5 | ETH | UP | 0.68 | 0.74 | 0.30 |
| 12-22 21:36 | +10 stop | BNB | DOWN | 0.53 | 0.37 | -1.95 |
| 12-22 21:36 | +10 stop | SOL | DOWN | 0.70 | 0.53 | -2.03 |
| 12-22 21:35 | +10 stop | XRP | DOWN | 0.55 | 0.71 | 1.27 |
| 12-22 21:35 | +5 | XRP | DOWN | 0.54 | 0.71 | 1.37 |
| 12-22 21:34 | +5 | BNB | UP | 0.58 | 0.76 | 1.49 |
| 12-22 21:34 | +10 stop | ZEC | UP | 0.67 | 0.77 | 0.71 |
| 12-22 21:34 | +10 stop | NEAR | UP | 0.60 | 0.72 | 0.88 |
| 12-22 21:34 | +10 stop | DOGE | DOWN | 0.63 | 0.73 | 0.69 |
| 12-22 21:34 | +5 | DOGE | DOWN | 0.65 | 0.72 | 0.39 |
| 12-22 21:34 | +10 stop | BNB | UP | 0.58 | 0.38 | -2.39 |
| 12-22 21:34 | +10 | BNB | UP | 0.58 | 0.76 | 1.45 |
| 12-22 21:34 | +5 | BNB | UP | 0.57 | 0.63 | 0.21 |
| 12-22 21:33 | +5 | NEAR | UP | 0.59 | 0.69 | 0.68 |
| 12-22 21:33 | +10 stop | BTC | UP | 0.57 | 0.36 | -2.45 |
| 12-22 21:33 | +10 | BTC | UP | 0.56 | no | -5.78 |
| 12-22 21:33 | +5 | BTC | UP | 0.56 | no | -5.78 |
| 12-22 21:33 | +5 | XRP | UP | 0.57 | 0.68 | 0.76 |
| 12-22 21:31 | +10 stop | BTC | UP | 0.64 | 0.75 | 0.79 |
| 12-22 21:31 | +20 | BTC | UP | 0.64 | no | -6.57 |
| 12-22 21:31 | +15 | BTC | UP | 0.64 | no | -6.57 |
| 12-22 21:31 | +10 | BTC | UP | 0.64 | 0.75 | 0.79 |
| 12-22 21:31 | +5 | BTC | UP | 0.64 | 0.70 | 0.28 |
| 12-22 21:31 | +10 stop | DOGE | UP | 0.61 | 0.38 | -2.64 |
| 12-22 21:31 | +20 | DOGE | UP | 0.61 | no | -6.27 |
| 12-22 21:31 | +15 | DOGE | UP | 0.61 | no | -6.27 |
| 12-22 21:31 | +10 | DOGE | UP | 0.61 | no | -6.27 |
| 12-22 21:31 | +5 | DOGE | UP | 0.61 | 0.66 | 0.17 |
| 12-22 21:31 | +10 stop | XRP | UP | 0.64 | 0.49 | -1.85 |
| 12-22 21:31 | +20 | XRP | UP | 0.64 | no | -6.57 |
| 12-22 21:31 | +15 | XRP | UP | 0.64 | no | -6.57 |
| 12-22 21:31 | +10 | XRP | UP | 0.64 | no | -6.57 |
| 12-22 21:31 | +5 | XRP | UP | 0.64 | 0.69 | 0.18 |
| 12-22 21:31 | +10 stop | SOL | UP | 0.62 | 0.42 | -2.35 |

# Range-Scalp Bot

*Updated Tue Dec 22 22:33 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 96511 | 84185 | 12326 (251) | 0 | $-25962.53 | -4.3% |
| **+10¢** | 71454 | 57027 | 14427 (307) | 0 | $-24634.74 | -5.5% |
| **+15¢** | 59812 | 44289 | 15523 (391) | 0 | $-22140.87 | -5.9% |
| **+20¢** | 53174 | 36844 | 16330 (481) | 0 | $-20048.78 | -6.0% |
| **+10¢ (15¢ stop)** | 116490 | 116148 | 342 (203) | 0 | $-42077.63 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-22 22:31 | +10 stop | BNB | DOWN | 0.69 | 0.80 | 0.83 |
| 12-22 22:31 | +20 | BNB | DOWN | 0.69 | 0.89 | 1.78 |
| 12-22 22:31 | +15 | BNB | DOWN | 0.69 | 0.84 | 1.25 |
| 12-22 22:31 | +10 | BNB | DOWN | 0.69 | 0.80 | 0.83 |
| 12-22 22:31 | +5 | BNB | DOWN | 0.70 | 0.78 | 0.52 |
| 12-22 22:31 | +10 stop | ZEC | DOWN | 0.60 | 0.70 | 0.68 |
| 12-22 22:31 | +20 | ZEC | DOWN | 0.60 | 0.82 | 1.92 |
| 12-22 22:31 | +15 | ZEC | DOWN | 0.60 | 0.75 | 1.19 |
| 12-22 22:31 | +10 | ZEC | DOWN | 0.60 | 0.70 | 0.68 |
| 12-22 22:31 | +5 | ZEC | DOWN | 0.60 | 0.65 | 0.17 |
| 12-22 22:22 | +10 stop | HYPE | DOWN | 0.61 | 0.22 | -4.20 |
| 12-22 22:20 | +10 stop | NEAR | UP | 0.61 | 0.80 | 1.61 |
| 12-22 22:20 | +10 stop | SOL | UP | 0.58 | 0.70 | 0.87 |
| 12-22 22:20 | +10 stop | DOGE | UP | 0.55 | 0.70 | 1.17 |
| 12-22 22:19 | +10 stop | HYPE | DOWN | 0.52 | 0.70 | 1.47 |
| 12-22 22:19 | +10 stop | SOL | DOWN | 0.59 | 0.39 | -2.34 |
| 12-22 22:19 | +10 stop | ETH | UP | 0.70 | 0.84 | 1.15 |
| 12-22 22:18 | +10 stop | HYPE | UP | 0.44 | 0.64 | 1.65 |
| 12-22 22:18 | +10 stop | XRP | UP | 0.61 | 0.73 | 0.89 |
| 12-22 22:18 | +20 | XRP | UP | 0.61 | 0.95 | 3.22 |
| 12-22 22:18 | +15 | XRP | UP | 0.61 | 0.95 | 3.17 |
| 12-22 22:18 | +10 | XRP | UP | 0.61 | 0.73 | 0.84 |
| 12-22 22:17 | +10 stop | BNB | UP | 0.64 | 0.78 | 1.10 |
| 12-22 22:17 | +10 stop | BTC | UP | 0.61 | 0.78 | 1.40 |
| 12-22 22:17 | +20 | BTC | UP | 0.63 | 0.83 | 1.73 |
| 12-22 22:17 | +15 | BTC | UP | 0.63 | 0.78 | 1.20 |
| 12-22 22:17 | +10 | BTC | UP | 0.63 | 0.78 | 1.20 |
| 12-22 22:17 | +5 | BTC | UP | 0.63 | 0.68 | 0.17 |
| 12-22 22:16 | +10 stop | SOL | DOWN | 0.63 | 0.47 | -1.96 |
| 12-22 22:16 | +20 | SOL | DOWN | 0.63 | 0.97 | 3.22 |
| 12-22 22:16 | +15 | SOL | DOWN | 0.63 | 0.97 | 3.22 |
| 12-22 22:16 | +10 | SOL | DOWN | 0.63 | 0.97 | 3.22 |
| 12-22 22:16 | +5 | SOL | DOWN | 0.63 | 0.97 | 3.22 |
| 12-22 22:16 | +5 | NEAR | DOWN | 0.69 | yes | -7.05 |
| 12-22 22:16 | +5 | DOGE | DOWN | 0.66 | 0.77 | 0.81 |
| 12-22 22:16 | +5 | XRP | DOWN | 0.58 | 0.98 | 3.77 |
| 12-22 22:16 | +10 stop | BNB | DOWN | 0.66 | 0.48 | -2.14 |
| 12-22 22:16 | +20 | BNB | DOWN | 0.66 | yes | -6.76 |
| 12-22 22:16 | +15 | BNB | DOWN | 0.66 | yes | -6.76 |
| 12-22 22:16 | +10 | BNB | DOWN | 0.66 | yes | -6.76 |

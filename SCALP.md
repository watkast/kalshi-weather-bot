# Range-Scalp Bot

*Updated Tue Dec 22 16:56 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 96131 | 83855 | 12276 (251) | 0 | $-25846.15 | -4.3% |
| **+10¢** | 71166 | 56805 | 14361 (307) | 1 | $-24483.15 | -5.5% |
| **+15¢** | 59564 | 44115 | 15449 (391) | 1 | $-21960.18 | -5.9% |
| **+20¢** | 52958 | 36709 | 16249 (481) | 3 | $-19830.83 | -6.0% |
| **+10¢ (15¢ stop)** | 116030 | 115688 | 342 (203) | 0 | $-41905.69 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-22 16:55 | +10 stop | HYPE | DOWN | 0.70 | 0.91 | 1.89 |
| 12-22 16:55 | +15 | HYPE | DOWN | 0.70 | 0.91 | 1.89 |
| 12-22 16:55 | +5 | HYPE | DOWN | 0.70 | 0.76 | 0.32 |
| 12-22 16:54 | +10 stop | ZEC | DOWN | 0.59 | 0.69 | 0.68 |
| 12-22 16:54 | +10 stop | BTC | DOWN | 0.70 | 0.83 | 1.05 |
| 12-22 16:54 | +15 | BTC | DOWN | 0.70 | 0.87 | 1.47 |
| 12-22 16:54 | +10 | BTC | DOWN | 0.70 | 0.83 | 1.05 |
| 12-22 16:54 | +5 | BTC | DOWN | 0.70 | 0.83 | 1.05 |
| 12-22 16:53 | +10 stop | XRP | DOWN | 0.68 | 0.78 | 0.71 |
| 12-22 16:53 | +10 | XRP | DOWN | 0.69 | 0.82 | 1.04 |
| 12-22 16:53 | +5 | XRP | DOWN | 0.69 | 0.78 | 0.62 |
| 12-22 16:53 | +10 stop | NEAR | DOWN | 0.60 | 0.80 | 1.71 |
| 12-22 16:53 | +10 | NEAR | DOWN | 0.60 | 0.80 | 1.71 |
| 12-22 16:53 | +5 | NEAR | DOWN | 0.60 | 0.80 | 1.71 |
| 12-22 16:52 | +15 | HYPE | UP | 0.47 | 0.66 | 1.56 |
| 12-22 16:52 | +5 | HYPE | UP | 0.47 | 0.66 | 1.56 |
| 12-22 16:52 | +10 stop | BTC | DOWN | 0.70 | 0.85 | 1.26 |
| 12-22 16:52 | +20 | BTC | DOWN | 0.70 | open |  |
| 12-22 16:52 | +15 | BTC | DOWN | 0.70 | 0.85 | 1.26 |
| 12-22 16:52 | +10 | BTC | DOWN | 0.70 | 0.85 | 1.26 |
| 12-22 16:52 | +5 | BTC | DOWN | 0.70 | 0.78 | 0.52 |
| 12-22 16:52 | +10 stop | BNB | DOWN | 0.65 | 0.79 | 1.12 |
| 12-22 16:52 | +15 | BNB | DOWN | 0.65 | 0.84 | 1.64 |
| 12-22 16:52 | +10 | BNB | DOWN | 0.65 | 0.79 | 1.12 |
| 12-22 16:52 | +5 | BNB | DOWN | 0.65 | 0.70 | 0.19 |
| 12-22 16:52 | +10 stop | NEAR | DOWN | 0.56 | 0.66 | 0.66 |
| 12-22 16:52 | +15 | NEAR | DOWN | 0.56 | 0.80 | 2.10 |
| 12-22 16:52 | +10 | NEAR | DOWN | 0.56 | 0.66 | 0.66 |
| 12-22 16:52 | +5 | NEAR | DOWN | 0.56 | 0.66 | 0.66 |
| 12-22 16:52 | +10 stop | XRP | DOWN | 0.57 | 0.68 | 0.76 |
| 12-22 16:52 | +10 | XRP | DOWN | 0.57 | 0.68 | 0.76 |
| 12-22 16:52 | +5 | XRP | DOWN | 0.57 | 0.68 | 0.76 |
| 12-22 16:51 | +10 stop | ZEC | DOWN | 0.56 | 0.41 | -1.85 |
| 12-22 16:51 | +10 | ZEC | DOWN | 0.56 | 0.69 | 0.97 |
| 12-22 16:51 | +5 | ZEC | DOWN | 0.56 | 0.65 | 0.56 |
| 12-22 16:50 | +10 stop | XRP | UP | 0.35 | 0.61 | 2.27 |
| 12-22 16:50 | +10 | XRP | UP | 0.35 | 0.61 | 2.27 |
| 12-22 16:50 | +10 stop | HYPE | UP | 0.63 | 0.47 | -1.95 |
| 12-22 16:50 | +10 | HYPE | UP | 0.63 | open |  |
| 12-22 16:50 | +5 | HYPE | UP | 0.63 | 0.70 | 0.38 |

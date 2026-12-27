# Range-Scalp Bot

*Updated Sun Dec 27 17:12 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 103507 | 90353 | 13154 (270) | 3 | $-27446.88 | -4.2% |
| **+10¢** | 76500 | 61076 | 15424 (329) | 3 | $-26199.18 | -5.5% |
| **+15¢** | 63983 | 47412 | 16571 (413) | 4 | $-23359.25 | -5.8% |
| **+20¢** | 56921 | 39479 | 17442 (513) | 4 | $-21037.40 | -5.9% |
| **+10¢ (15¢ stop)** | 124512 | 124146 | 366 (219) | 1 | $-44169.75 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-27 17:12 | +10 stop | ETH | UP | 0.52 | open |  |
| 12-27 17:11 | +10 stop | BTC | UP | 0.62 | 0.46 | -1.95 |
| 12-27 17:11 | +5 | BTC | UP | 0.62 | open |  |
| 12-27 17:11 | +10 stop | HYPE | DOWN | 0.68 | 0.80 | 0.92 |
| 12-27 17:10 | +10 stop | SOL | UP | 0.55 | 0.34 | -2.44 |
| 12-27 17:09 | +10 stop | BTC | UP | 0.60 | 0.73 | 0.99 |
| 12-27 17:09 | +5 | BTC | UP | 0.60 | 0.66 | 0.27 |
| 12-27 17:09 | +10 stop | DOGE | UP | 0.61 | 0.29 | -3.52 |
| 12-27 17:09 | +10 stop | SOL | UP | 0.56 | 0.68 | 0.86 |
| 12-27 17:09 | +10 stop | XRP | DOWN | 0.67 | 0.77 | 0.71 |
| 12-27 17:09 | +10 stop | HYPE | DOWN | 0.70 | 0.53 | -2.03 |
| 12-27 17:07 | +10 stop | ETH | UP | 0.56 | 0.69 | 0.97 |
| 12-27 17:07 | +10 stop | XRP | UP | 0.57 | 0.69 | 0.87 |
| 12-27 17:06 | +10 stop | SOL | UP | 0.63 | 0.75 | 0.91 |
| 12-27 17:05 | +5 | BNB | DOWN | 0.66 | 0.72 | 0.29 |
| 12-27 17:04 | +10 stop | BNB | DOWN | 0.59 | 0.72 | 0.98 |
| 12-27 17:04 | +20 | BNB | DOWN | 0.59 | 0.81 | 1.92 |
| 12-27 17:04 | +15 | BNB | DOWN | 0.59 | 0.78 | 1.60 |
| 12-27 17:04 | +10 | BNB | DOWN | 0.59 | 0.72 | 0.98 |
| 12-27 17:04 | +5 | BNB | DOWN | 0.59 | 0.67 | 0.47 |
| 12-27 17:04 | +10 stop | DOGE | UP | 0.70 | 0.81 | 0.84 |
| 12-27 17:04 | +5 | ETH | DOWN | 0.57 | open |  |
| 12-27 17:04 | +10 stop | HYPE | UP | 0.70 | 0.81 | 0.84 |
| 12-27 17:04 | +5 | XRP | DOWN | 0.55 | 0.66 | 0.76 |
| 12-27 17:04 | +10 stop | BTC | UP | 0.66 | 0.78 | 0.91 |
| 12-27 17:04 | +5 | BTC | UP | 0.65 | 0.73 | 0.50 |
| 12-27 17:04 | +5 | ETH | DOWN | 0.64 | 0.69 | 0.18 |
| 12-27 17:04 | +10 stop | SOL | DOWN | 0.55 | 0.40 | -1.85 |
| 12-27 17:04 | +10 | SOL | DOWN | 0.55 | 0.65 | 0.66 |
| 12-27 17:04 | +5 | ZEC | DOWN | 0.52 | 0.65 | 0.96 |
| 12-27 17:04 | +10 stop | HYPE | DOWN | 0.36 | 0.60 | 2.06 |
| 12-27 17:04 | +10 stop | NEAR | UP | 0.70 | 0.80 | 0.73 |
| 12-27 17:04 | +10 | NEAR | UP | 0.70 | 0.80 | 0.73 |
| 12-27 17:04 | +5 | NEAR | UP | 0.70 | 0.80 | 0.73 |
| 12-27 17:04 | +5 | SOL | DOWN | 0.51 | 0.65 | 1.06 |
| 12-27 17:04 | +10 stop | ZEC | DOWN | 0.47 | 0.65 | 1.46 |
| 12-27 17:03 | +10 stop | HYPE | UP | 0.48 | 0.60 | 0.85 |
| 12-27 17:03 | +10 stop | ZEC | UP | 0.37 | 0.54 | 1.35 |
| 12-27 17:02 | +10 stop | ETH | DOWN | 0.64 | 0.49 | -1.85 |
| 12-27 17:02 | +20 | ETH | DOWN | 0.64 | open |  |

# Range-Scalp Bot

*Updated Thu Dec 31 06:35 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 107933 | 94165 | 13768 (283) | 2 | $-28990.63 | -4.3% |
| **+10¢** | 79793 | 63652 | 16141 (352) | 2 | $-27650.29 | -5.5% |
| **+15¢** | 66726 | 49376 | 17350 (443) | 2 | $-24794.94 | -5.9% |
| **+20¢** | 59377 | 41129 | 18248 (545) | 2 | $-22304.63 | -6.0% |
| **+10¢ (15¢ stop)** | 129751 | 129363 | 388 (233) | 1 | $-45816.10 | -5.6% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-31 06:34 | +10 stop | BNB | UP | 0.61 | 0.73 | 0.89 |
| 12-31 06:34 | +10 stop | NEAR | UP | 0.69 | open |  |
| 12-31 06:34 | +15 | NEAR | UP | 0.69 | open |  |
| 12-31 06:34 | +10 | NEAR | UP | 0.68 | open |  |
| 12-31 06:34 | +5 | NEAR | UP | 0.67 | open |  |
| 12-31 06:33 | +10 stop | BTC | UP | 0.62 | 0.75 | 0.99 |
| 12-31 06:33 | +10 | BTC | UP | 0.61 | 0.71 | 0.68 |
| 12-31 06:33 | +5 | BTC | UP | 0.61 | 0.69 | 0.48 |
| 12-31 06:33 | +10 stop | ETH | UP | 0.58 | 0.70 | 0.87 |
| 12-31 06:33 | +10 | ETH | UP | 0.58 | 0.70 | 0.87 |
| 12-31 06:33 | +5 | ETH | UP | 0.61 | 0.70 | 0.58 |
| 12-31 06:33 | +15 | BNB | DOWN | 0.52 | open |  |
| 12-31 06:32 | +10 stop | BNB | DOWN | 0.59 | 0.41 | -2.14 |
| 12-31 06:32 | +10 | BNB | DOWN | 0.59 | open |  |
| 12-31 06:32 | +5 | BNB | DOWN | 0.64 | open |  |
| 12-31 06:32 | +10 stop | XRP | UP | 0.64 | 0.77 | 1.00 |
| 12-31 06:32 | +10 | XRP | UP | 0.65 | 0.77 | 0.91 |
| 12-31 06:32 | +5 | XRP | UP | 0.64 | 0.71 | 0.38 |
| 12-31 06:32 | +10 stop | BTC | UP | 0.50 | 0.63 | 0.95 |
| 12-31 06:32 | +10 | BTC | UP | 0.50 | 0.63 | 0.95 |
| 12-31 06:32 | +5 | BTC | UP | 0.50 | 0.63 | 0.95 |
| 12-31 06:32 | +5 | DOGE | UP | 0.61 | 0.76 | 1.20 |
| 12-31 06:32 | +10 stop | ETH | UP | 0.46 | 0.62 | 1.25 |
| 12-31 06:32 | +10 | ETH | UP | 0.46 | 0.62 | 1.25 |
| 12-31 06:32 | +10 stop | SOL | UP | 0.57 | 0.67 | 0.66 |
| 12-31 06:32 | +10 | SOL | UP | 0.57 | 0.67 | 0.66 |
| 12-31 06:32 | +5 | SOL | UP | 0.57 | 0.67 | 0.66 |
| 12-31 06:32 | +5 | ETH | UP | 0.44 | 0.54 | 0.64 |
| 12-31 06:32 | +10 stop | BNB | DOWN | 0.50 | 0.60 | 0.65 |
| 12-31 06:32 | +20 | BNB | DOWN | 0.50 | open |  |
| 12-31 06:32 | +15 | BNB | DOWN | 0.50 | 0.65 | 1.16 |
| 12-31 06:32 | +10 | BNB | DOWN | 0.50 | 0.60 | 0.65 |
| 12-31 06:32 | +5 | BNB | DOWN | 0.50 | 0.55 | 0.14 |
| 12-31 06:31 | +5 | BTC | UP | 0.59 | 0.66 | 0.37 |
| 12-31 06:31 | +5 | SOL | UP | 0.55 | 0.65 | 0.68 |
| 12-31 06:31 | +10 stop | ZEC | UP | 0.68 | 0.78 | 0.71 |
| 12-31 06:31 | +20 | ZEC | UP | 0.68 | 0.89 | 1.87 |
| 12-31 06:31 | +15 | ZEC | UP | 0.68 | 0.89 | 1.87 |
| 12-31 06:31 | +10 | ZEC | UP | 0.68 | 0.78 | 0.71 |
| 12-31 06:31 | +5 | ZEC | UP | 0.68 | 0.78 | 0.71 |

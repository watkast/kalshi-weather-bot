# Range-Scalp Bot

*Updated Tue Dec 01 05:07 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 76942 | 67093 | 9849 (172) | 3 | $-20995.98 | -4.3% |
| **+10¢** | 57284 | 45777 | 11507 (219) | 6 | $-19666.61 | -5.5% |
| **+15¢** | 47971 | 35583 | 12388 (279) | 6 | $-17683.01 | -5.9% |
| **+20¢** | 42688 | 29654 | 13034 (348) | 7 | $-16010.27 | -6.0% |
| **+10¢ (15¢ stop)** | 93734 | 93505 | 229 (138) | 6 | $-34853.09 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-01 05:07 | +10 stop | XRP | DOWN | 0.69 | open |  |
| 12-01 05:07 | +10 stop | BTC | DOWN | 0.64 | open |  |
| 12-01 05:07 | +5 | BTC | DOWN | 0.63 | 0.68 | 0.17 |
| 12-01 05:07 | +10 stop | SOL | DOWN | 0.68 | open |  |
| 12-01 05:06 | +5 | DOGE | DOWN | 0.71 | open |  |
| 12-01 05:06 | +5 | NEAR | UP | 0.61 | open |  |
| 12-01 05:05 | +10 stop | ZEC | DOWN | 0.66 | open |  |
| 12-01 05:05 | +10 stop | XRP | UP | 0.58 | 0.38 | -2.35 |
| 12-01 05:04 | +10 stop | BTC | DOWN | 0.52 | 0.62 | 0.65 |
| 12-01 05:04 | +10 stop | BTC | UP | 0.45 | 0.58 | 0.94 |
| 12-01 05:04 | +10 stop | ZEC | UP | 0.66 | 0.39 | -3.03 |
| 12-01 05:04 | +5 | BNB | DOWN | 0.65 | 0.70 | 0.19 |
| 12-01 05:03 | +10 stop | ETH | UP | 0.64 | 0.49 | -1.85 |
| 12-01 05:03 | +10 stop | BNB | DOWN | 0.63 | 0.76 | 1.00 |
| 12-01 05:03 | +20 | BNB | DOWN | 0.63 | 0.85 | 1.94 |
| 12-01 05:03 | +15 | BNB | DOWN | 0.63 | 0.78 | 1.20 |
| 12-01 05:03 | +10 | BNB | DOWN | 0.63 | 0.76 | 1.00 |
| 12-01 05:03 | +5 | BNB | DOWN | 0.63 | 0.68 | 0.17 |
| 12-01 05:02 | +5 | XRP | DOWN | 0.63 | 0.69 | 0.29 |
| 12-01 05:02 | +10 stop | ETH | DOWN | 0.60 | 0.36 | -2.74 |
| 12-01 05:02 | +20 | ETH | DOWN | 0.60 | open |  |
| 12-01 05:02 | +15 | ETH | DOWN | 0.60 | 0.75 | 1.19 |
| 12-01 05:02 | +10 | ETH | DOWN | 0.60 | 0.71 | 0.78 |
| 12-01 05:02 | +5 | ETH | DOWN | 0.60 | 0.71 | 0.78 |
| 12-01 05:02 | +10 stop | SOL | DOWN | 0.70 | 0.55 | -1.83 |
| 12-01 05:02 | +20 | SOL | DOWN | 0.69 | open |  |
| 12-01 05:02 | +15 | SOL | DOWN | 0.69 | open |  |
| 12-01 05:02 | +10 | SOL | DOWN | 0.68 | open |  |
| 12-01 05:02 | +5 | SOL | DOWN | 0.68 | open |  |
| 12-01 05:02 | +5 | BTC | DOWN | 0.54 | 0.62 | 0.45 |
| 12-01 05:02 | +10 stop | NEAR | UP | 0.53 | open |  |
| 12-01 05:02 | +20 | NEAR | UP | 0.53 | open |  |
| 12-01 05:02 | +15 | NEAR | UP | 0.53 | open |  |
| 12-01 05:02 | +10 | NEAR | UP | 0.52 | open |  |
| 12-01 05:02 | +5 | NEAR | UP | 0.54 | 0.61 | 0.35 |
| 12-01 05:02 | +10 stop | DOGE | DOWN | 0.67 | open |  |
| 12-01 05:02 | +20 | DOGE | DOWN | 0.67 | open |  |
| 12-01 05:02 | +15 | DOGE | DOWN | 0.67 | open |  |
| 12-01 05:02 | +10 | DOGE | DOWN | 0.66 | open |  |
| 12-01 05:02 | +5 | DOGE | DOWN | 0.66 | 0.71 | 0.19 |

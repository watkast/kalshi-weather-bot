# Range-Scalp Bot

*Updated Mon Dec 07 00:21 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 81085 | 70726 | 10359 (187) | 4 | $-21976.67 | -4.3% |
| **+10¢** | 60285 | 48156 | 12129 (233) | 5 | $-20833.39 | -5.5% |
| **+15¢** | 50510 | 37453 | 13057 (295) | 5 | $-18769.99 | -5.9% |
| **+20¢** | 44956 | 31220 | 13736 (369) | 7 | $-16968.39 | -6.0% |
| **+10¢ (15¢ stop)** | 98460 | 98211 | 249 (149) | 2 | $-36269.32 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-07 00:20 | +10 stop | NEAR | DOWN | 0.41 | 0.54 | 0.95 |
| 12-07 00:19 | +10 stop | BTC | DOWN | 0.62 | 0.45 | -2.05 |
| 12-07 00:19 | +10 stop | NEAR | DOWN | 0.50 | 0.62 | 0.85 |
| 12-07 00:19 | +10 stop | ETH | DOWN | 0.70 | open |  |
| 12-07 00:19 | +20 | ETH | DOWN | 0.70 | open |  |
| 12-07 00:19 | +15 | ETH | DOWN | 0.70 | open |  |
| 12-07 00:19 | +10 | ETH | DOWN | 0.70 | open |  |
| 12-07 00:19 | +5 | ETH | DOWN | 0.70 | open |  |
| 12-07 00:19 | +10 stop | SOL | DOWN | 0.66 | 0.49 | -2.04 |
| 12-07 00:18 | +10 stop | BNB | DOWN | 0.62 | open |  |
| 12-07 00:18 | +15 | BNB | DOWN | 0.63 | open |  |
| 12-07 00:18 | +10 | BNB | DOWN | 0.62 | open |  |
| 12-07 00:18 | +5 | BNB | DOWN | 0.62 | 0.71 | 0.58 |
| 12-07 00:18 | +10 stop | XRP | DOWN | 0.54 | 0.70 | 1.27 |
| 12-07 00:18 | +20 | XRP | DOWN | 0.54 | open |  |
| 12-07 00:18 | +15 | XRP | DOWN | 0.54 | 0.70 | 1.27 |
| 12-07 00:18 | +10 | XRP | DOWN | 0.54 | 0.70 | 1.27 |
| 12-07 00:18 | +5 | XRP | DOWN | 0.54 | 0.59 | 0.15 |
| 12-07 00:18 | +10 stop | BTC | DOWN | 0.65 | 0.50 | -1.84 |
| 12-07 00:18 | +10 | BTC | DOWN | 0.66 | open |  |
| 12-07 00:18 | +5 | BTC | DOWN | 0.66 | open |  |
| 12-07 00:18 | +5 | SOL | DOWN | 0.67 | open |  |
| 12-07 00:18 | +10 stop | SOL | DOWN | 0.71 | 0.54 | -2.03 |
| 12-07 00:18 | +10 | SOL | DOWN | 0.71 | open |  |
| 12-07 00:16 | +10 stop | NEAR | DOWN | 0.65 | 0.47 | -2.14 |
| 12-07 00:16 | +20 | ZEC | DOWN | 0.71 | 0.92 | 1.85 |
| 12-07 00:16 | +15 | ZEC | DOWN | 0.71 | 0.91 | 1.77 |
| 12-07 00:16 | +10 | ZEC | DOWN | 0.71 | 0.82 | 0.84 |
| 12-07 00:16 | +5 | ZEC | DOWN | 0.71 | 0.78 | 0.42 |
| 12-07 00:15 | +10 stop | BNB | DOWN | 0.68 | 0.83 | 1.24 |
| 12-07 00:15 | +20 | BNB | DOWN | 0.68 | open |  |
| 12-07 00:15 | +15 | BNB | DOWN | 0.68 | 0.83 | 1.24 |
| 12-07 00:15 | +10 | BNB | DOWN | 0.69 | 0.83 | 1.15 |
| 12-07 00:15 | +5 | BNB | DOWN | 0.69 | 0.77 | 0.52 |
| 12-07 00:15 | +10 stop | BTC | DOWN | 0.63 | 0.73 | 0.69 |
| 12-07 00:15 | +20 | BTC | DOWN | 0.62 | open |  |
| 12-07 00:15 | +15 | BTC | DOWN | 0.62 | open |  |
| 12-07 00:15 | +10 | BTC | DOWN | 0.62 | 0.73 | 0.79 |
| 12-07 00:15 | +5 | BTC | DOWN | 0.62 | 0.68 | 0.27 |
| 12-07 00:15 | +10 stop | SOL | DOWN | 0.61 | 0.75 | 1.09 |

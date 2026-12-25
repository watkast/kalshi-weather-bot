# Range-Scalp Bot

*Updated Fri Dec 25 02:34 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 99533 | 86820 | 12713 (258) | 2 | $-26824.75 | -4.3% |
| **+10¢** | 73658 | 58776 | 14882 (315) | 2 | $-25491.33 | -5.5% |
| **+15¢** | 61638 | 45647 | 15991 (399) | 4 | $-22760.09 | -5.9% |
| **+20¢** | 54815 | 37991 | 16824 (495) | 7 | $-20533.59 | -6.0% |
| **+10¢ (15¢ stop)** | 119951 | 119599 | 352 (209) | 1 | $-43041.77 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-25 02:34 | +5 | ETH | UP | 0.67 | open |  |
| 12-25 02:33 | +10 stop | ZEC | UP | 0.68 | 0.53 | -1.84 |
| 12-25 02:33 | +20 | ZEC | UP | 0.68 | open |  |
| 12-25 02:33 | +15 | ZEC | UP | 0.68 | open |  |
| 12-25 02:33 | +10 | ZEC | UP | 0.68 | open |  |
| 12-25 02:33 | +5 | ZEC | UP | 0.69 | open |  |
| 12-25 02:31 | +10 stop | ETH | UP | 0.67 | open |  |
| 12-25 02:31 | +20 | ETH | UP | 0.67 | open |  |
| 12-25 02:31 | +15 | ETH | UP | 0.67 | open |  |
| 12-25 02:31 | +10 | ETH | UP | 0.67 | open |  |
| 12-25 02:31 | +5 | ETH | UP | 0.67 | 0.73 | 0.30 |
| 12-25 02:31 | +10 stop | SOL | UP | 0.67 | 0.77 | 0.71 |
| 12-25 02:31 | +20 | SOL | UP | 0.67 | open |  |
| 12-25 02:31 | +15 | SOL | UP | 0.67 | 0.82 | 1.23 |
| 12-25 02:31 | +10 | SOL | UP | 0.67 | 0.77 | 0.71 |
| 12-25 02:31 | +5 | SOL | UP | 0.67 | 0.75 | 0.50 |
| 12-25 02:31 | +10 stop | XRP | UP | 0.63 | 0.76 | 1.00 |
| 12-25 02:31 | +20 | XRP | UP | 0.63 | open |  |
| 12-25 02:31 | +15 | XRP | UP | 0.63 | open |  |
| 12-25 02:31 | +10 | XRP | UP | 0.63 | 0.76 | 1.00 |
| 12-25 02:31 | +5 | XRP | UP | 0.63 | 0.70 | 0.38 |
| 12-25 02:31 | +10 | BTC | UP | 0.71 | 0.82 | 0.84 |
| 12-25 02:31 | +10 stop | BTC | UP | 0.71 | 0.82 | 0.84 |
| 12-25 02:31 | +20 | BTC | UP | 0.71 | open |  |
| 12-25 02:31 | +15 | BTC | UP | 0.71 | open |  |
| 12-25 02:31 | +5 | BTC | UP | 0.70 | 0.75 | 0.21 |
| 12-25 02:31 | +10 stop | DOGE | UP | 0.69 | 0.82 | 1.04 |
| 12-25 02:31 | +20 | DOGE | UP | 0.69 | open |  |
| 12-25 02:31 | +15 | DOGE | UP | 0.69 | 0.84 | 1.25 |
| 12-25 02:31 | +10 | DOGE | UP | 0.69 | 0.82 | 1.04 |
| 12-25 02:31 | +5 | DOGE | UP | 0.69 | 0.74 | 0.21 |
| 12-25 02:31 | +10 stop | HYPE | UP | 0.58 | 0.74 | 1.28 |
| 12-25 02:31 | +20 | HYPE | UP | 0.58 | 0.91 | 3.00 |
| 12-25 02:31 | +15 | HYPE | UP | 0.58 | 0.74 | 1.28 |
| 12-25 02:31 | +10 | HYPE | UP | 0.59 | 0.74 | 1.19 |
| 12-25 02:31 | +5 | HYPE | UP | 0.58 | 0.66 | 0.46 |
| 12-25 02:31 | +10 stop | NEAR | UP | 0.64 | 0.74 | 0.69 |
| 12-25 02:31 | +20 | NEAR | UP | 0.64 | open |  |
| 12-25 02:31 | +15 | NEAR | UP | 0.64 | 0.80 | 1.31 |
| 12-25 02:31 | +10 | NEAR | UP | 0.64 | 0.74 | 0.69 |

# Range-Scalp Bot

*Updated Mon Dec 21 02:31 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 94154 | 82127 | 12027 (246) | 4 | $-25278.75 | -4.3% |
| **+10¢** | 69773 | 55698 | 14075 (303) | 6 | $-23937.41 | -5.5% |
| **+15¢** | 58388 | 43250 | 15138 (385) | 6 | $-21455.65 | -5.9% |
| **+20¢** | 51932 | 36019 | 15913 (470) | 6 | $-19309.74 | -5.9% |
| **+10¢ (15¢ stop)** | 113773 | 113445 | 328 (198) | 6 | $-41218.31 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-21 02:31 | +5 | SOL | DOWN | 0.49 | 0.56 | 0.34 |
| 12-21 02:31 | +10 stop | DOGE | DOWN | 0.66 | open |  |
| 12-21 02:31 | +20 | DOGE | DOWN | 0.65 | open |  |
| 12-21 02:31 | +15 | DOGE | DOWN | 0.64 | open |  |
| 12-21 02:31 | +10 | DOGE | DOWN | 0.63 | open |  |
| 12-21 02:31 | +5 | DOGE | DOWN | 0.63 | open |  |
| 12-21 02:31 | +10 stop | NEAR | DOWN | 0.60 | open |  |
| 12-21 02:31 | +20 | NEAR | DOWN | 0.60 | open |  |
| 12-21 02:31 | +15 | NEAR | DOWN | 0.60 | open |  |
| 12-21 02:31 | +10 | NEAR | DOWN | 0.60 | open |  |
| 12-21 02:31 | +5 | NEAR | DOWN | 0.60 | open |  |
| 12-21 02:31 | +10 stop | SOL | UP | 0.52 | open |  |
| 12-21 02:31 | +20 | SOL | UP | 0.52 | open |  |
| 12-21 02:31 | +15 | SOL | UP | 0.52 | open |  |
| 12-21 02:31 | +10 | SOL | UP | 0.52 | open |  |
| 12-21 02:31 | +5 | SOL | UP | 0.52 | 0.58 | 0.24 |
| 12-21 02:31 | +10 stop | BNB | DOWN | 0.66 | open |  |
| 12-21 02:31 | +20 | BNB | DOWN | 0.66 | open |  |
| 12-21 02:31 | +15 | BNB | DOWN | 0.66 | open |  |
| 12-21 02:31 | +10 | BNB | DOWN | 0.66 | open |  |
| 12-21 02:31 | +5 | BNB | DOWN | 0.66 | open |  |
| 12-21 02:31 | +10 stop | BTC | DOWN | 0.65 | open |  |
| 12-21 02:31 | +20 | BTC | DOWN | 0.65 | open |  |
| 12-21 02:31 | +15 | BTC | DOWN | 0.65 | open |  |
| 12-21 02:31 | +10 | BTC | DOWN | 0.65 | open |  |
| 12-21 02:31 | +5 | BTC | DOWN | 0.64 | open |  |
| 12-21 02:31 | +10 stop | XRP | DOWN | 0.65 | open |  |
| 12-21 02:31 | +20 | XRP | DOWN | 0.65 | open |  |
| 12-21 02:31 | +15 | XRP | DOWN | 0.65 | open |  |
| 12-21 02:31 | +10 | XRP | DOWN | 0.65 | open |  |
| 12-21 02:31 | +5 | XRP | DOWN | 0.65 | 0.71 | 0.29 |
| 12-21 02:28 | +10 stop | XRP | UP | 0.49 | 0.64 | 1.15 |
| 12-21 02:28 | +5 | XRP | UP | 0.50 | 0.64 | 1.05 |
| 12-21 02:27 | +10 stop | XRP | DOWN | 0.50 | 0.63 | 0.95 |
| 12-21 02:27 | +5 | XRP | DOWN | 0.54 | 0.63 | 0.55 |
| 12-21 02:27 | +10 stop | SOL | UP | 0.59 | 0.76 | 1.41 |
| 12-21 02:25 | +10 | ETH | DOWN | 0.70 | 0.85 | 1.26 |
| 12-21 02:24 | +10 stop | BTC | DOWN | 0.69 | 0.79 | 0.73 |
| 12-21 02:24 | +10 stop | ETH | DOWN | 0.63 | 0.76 | 1.00 |
| 12-21 02:24 | +5 | ETH | DOWN | 0.63 | 0.68 | 0.17 |

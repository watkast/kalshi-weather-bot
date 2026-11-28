# Range-Scalp Bot

*Updated Sat Nov 28 18:16 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 74845 | 65316 | 9529 (171) | 2 | $-19986.43 | -4.2% |
| **+10¢** | 55747 | 44616 | 11131 (217) | 2 | $-18612.01 | -5.3% |
| **+15¢** | 46672 | 34684 | 11988 (275) | 2 | $-16669.18 | -5.7% |
| **+20¢** | 41529 | 28907 | 12622 (343) | 2 | $-15061.36 | -5.8% |
| **+10¢ (15¢ stop)** | 91070 | 90850 | 220 (136) | 2 | $-33632.05 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 11-28 18:16 | +10 stop | BNB | UP | 0.69 | open |  |
| 11-28 18:16 | +20 | BNB | UP | 0.69 | open |  |
| 11-28 18:16 | +15 | BNB | UP | 0.69 | open |  |
| 11-28 18:16 | +10 | BNB | UP | 0.69 | open |  |
| 11-28 18:16 | +5 | BNB | UP | 0.69 | open |  |
| 11-28 18:16 | +10 stop | DOGE | UP | 0.55 | open |  |
| 11-28 18:16 | +20 | DOGE | UP | 0.55 | open |  |
| 11-28 18:16 | +15 | DOGE | UP | 0.55 | open |  |
| 11-28 18:16 | +10 | DOGE | UP | 0.55 | open |  |
| 11-28 18:16 | +5 | DOGE | UP | 0.56 | open |  |
| 11-28 18:13 | +10 stop | DOGE | DOWN | 0.70 | 0.81 | 0.84 |
| 11-28 18:13 | +20 | DOGE | DOWN | 0.68 | 0.97 | 2.69 |
| 11-28 18:13 | +15 | DOGE | DOWN | 0.68 | 0.97 | 2.69 |
| 11-28 18:13 | +10 | DOGE | DOWN | 0.68 | 0.81 | 1.03 |
| 11-28 18:13 | +5 | DOGE | DOWN | 0.68 | 0.81 | 1.03 |
| 11-28 18:11 | +10 stop | SOL | DOWN | 0.46 | 0.60 | 1.05 |
| 11-28 18:11 | +10 stop | BTC | DOWN | 0.48 | 0.65 | 1.36 |
| 11-28 18:11 | +5 | XRP | DOWN | 0.38 | 0.54 | 1.25 |
| 11-28 18:10 | +10 stop | BTC | DOWN | 0.56 | 0.41 | -1.85 |
| 11-28 18:10 | +10 stop | SOL | DOWN | 0.48 | 0.61 | 0.95 |
| 11-28 18:10 | +10 stop | BTC | DOWN | 0.58 | 0.68 | 0.66 |
| 11-28 18:10 | +10 stop | XRP | DOWN | 0.52 | 0.37 | -1.85 |
| 11-28 18:10 | +20 | XRP | DOWN | 0.52 | yes | -5.38 |
| 11-28 18:10 | +15 | XRP | DOWN | 0.52 | yes | -5.38 |
| 11-28 18:10 | +10 | XRP | DOWN | 0.52 | yes | -5.38 |
| 11-28 18:10 | +5 | XRP | DOWN | 0.52 | 0.60 | 0.45 |
| 11-28 18:08 | +10 stop | SOL | DOWN | 0.49 | 0.60 | 0.75 |
| 11-28 18:08 | +10 | XRP | DOWN | 0.47 | 0.63 | 1.25 |
| 11-28 18:08 | +5 | XRP | DOWN | 0.47 | 0.63 | 1.25 |
| 11-28 18:08 | +5 | BNB | DOWN | 0.70 | 0.75 | 0.21 |
| 11-28 18:08 | +10 stop | BTC | DOWN | 0.61 | 0.71 | 0.68 |
| 11-28 18:07 | +15 | DOGE | DOWN | 0.68 | 0.84 | 1.34 |
| 11-28 18:07 | +5 | DOGE | DOWN | 0.68 | 0.78 | 0.71 |
| 11-28 18:07 | +5 | BNB | DOWN | 0.62 | 0.67 | 0.17 |
| 11-28 18:07 | +10 stop | ETH | DOWN | 0.59 | 0.83 | 2.15 |
| 11-28 18:07 | +10 | ETH | DOWN | 0.59 | 0.83 | 2.15 |
| 11-28 18:07 | +5 | ETH | DOWN | 0.58 | 0.64 | 0.21 |
| 11-28 18:07 | +10 stop | XRP | DOWN | 0.55 | 0.78 | 1.99 |
| 11-28 18:07 | +5 | XRP | DOWN | 0.55 | 0.64 | 0.55 |
| 11-28 18:06 | +10 stop | DOGE | DOWN | 0.61 | 0.78 | 1.40 |

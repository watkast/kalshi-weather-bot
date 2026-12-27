# Range-Scalp Bot

*Updated Sun Dec 27 10:55 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 103046 | 89935 | 13111 (270) | 2 | $-27403.82 | -4.2% |
| **+10¢** | 76161 | 60785 | 15376 (329) | 2 | $-26218.24 | -5.5% |
| **+15¢** | 63700 | 47180 | 16520 (413) | 2 | $-23423.91 | -5.9% |
| **+20¢** | 56668 | 39281 | 17387 (513) | 4 | $-21111.72 | -5.9% |
| **+10¢ (15¢ stop)** | 123982 | 123616 | 366 (219) | 1 | $-44093.53 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-27 10:54 | +10 stop | BTC | DOWN | 0.63 | open |  |
| 12-27 10:53 | +10 stop | BTC | UP | 0.66 | 0.51 | -1.84 |
| 12-27 10:53 | +5 | BTC | UP | 0.66 | open |  |
| 12-27 10:53 | +5 | BNB | DOWN | 0.54 | 0.61 | 0.35 |
| 12-27 10:52 | +10 | SOL | DOWN | 0.68 | 0.82 | 1.13 |
| 12-27 10:52 | +5 | SOL | DOWN | 0.68 | 0.75 | 0.40 |
| 12-27 10:52 | +5 | XRP | DOWN | 0.71 | 0.78 | 0.42 |
| 12-27 10:51 | +5 | BTC | DOWN | 0.50 | 0.56 | 0.24 |
| 12-27 10:51 | +10 stop | ETH | UP | 0.58 | 0.75 | 1.38 |
| 12-27 10:51 | +10 stop | BTC | DOWN | 0.60 | 0.39 | -2.44 |
| 12-27 10:51 | +10 | BTC | DOWN | 0.60 | open |  |
| 12-27 10:51 | +5 | BTC | DOWN | 0.61 | 0.67 | 0.27 |
| 12-27 10:50 | +10 stop | BNB | DOWN | 0.68 | 0.52 | -1.94 |
| 12-27 10:50 | +10 | BNB | DOWN | 0.68 | 0.79 | 0.82 |
| 12-27 10:50 | +5 | BNB | DOWN | 0.68 | 0.73 | 0.20 |
| 12-27 10:50 | +10 stop | XRP | DOWN | 0.65 | 0.78 | 1.01 |
| 12-27 10:50 | +20 | XRP | DOWN | 0.65 | 0.87 | 1.96 |
| 12-27 10:50 | +15 | XRP | DOWN | 0.65 | 0.87 | 1.96 |
| 12-27 10:50 | +10 | XRP | DOWN | 0.65 | 0.78 | 1.01 |
| 12-27 10:50 | +5 | XRP | DOWN | 0.65 | 0.72 | 0.39 |
| 12-27 10:49 | +5 | ETH | DOWN | 0.61 | open |  |
| 12-27 10:47 | +5 | BNB | DOWN | 0.65 | 0.75 | 0.70 |
| 12-27 10:47 | +5 | ZEC | DOWN | 0.69 | 0.74 | 0.21 |
| 12-27 10:46 | +10 stop | BNB | DOWN | 0.64 | 0.75 | 0.79 |
| 12-27 10:46 | +20 | BNB | DOWN | 0.64 | open |  |
| 12-27 10:46 | +15 | BNB | DOWN | 0.64 | 0.79 | 1.21 |
| 12-27 10:46 | +10 | BNB | DOWN | 0.64 | 0.75 | 0.79 |
| 12-27 10:46 | +5 | BNB | DOWN | 0.64 | 0.69 | 0.18 |
| 12-27 10:46 | +10 stop | ETH | DOWN | 0.65 | 0.48 | -2.04 |
| 12-27 10:46 | +20 | ETH | DOWN | 0.65 | open |  |
| 12-27 10:46 | +15 | ETH | DOWN | 0.65 | open |  |
| 12-27 10:46 | +10 | ETH | DOWN | 0.65 | open |  |
| 12-27 10:46 | +5 | ETH | DOWN | 0.65 | 0.71 | 0.29 |
| 12-27 10:46 | +10 stop | BTC | DOWN | 0.70 | 0.80 | 0.73 |
| 12-27 10:46 | +20 | BTC | DOWN | 0.70 | open |  |
| 12-27 10:46 | +15 | BTC | DOWN | 0.70 | open |  |
| 12-27 10:46 | +10 | BTC | DOWN | 0.70 | 0.80 | 0.73 |
| 12-27 10:46 | +5 | BTC | DOWN | 0.70 | 0.75 | 0.21 |
| 12-27 10:46 | +10 stop | DOGE | DOWN | 0.65 | 0.75 | 0.71 |
| 12-27 10:46 | +20 | DOGE | DOWN | 0.65 | 0.86 | 1.86 |

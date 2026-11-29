# Range-Scalp Bot

*Updated Sun Nov 29 10:54 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 75540 | 65905 | 9635 (172) | 4 | $-20315.84 | -4.3% |
| **+10¢** | 56256 | 45014 | 11242 (218) | 6 | $-18880.29 | -5.3% |
| **+15¢** | 47094 | 34988 | 12106 (277) | 6 | $-16901.14 | -5.7% |
| **+20¢** | 41904 | 29166 | 12738 (346) | 6 | $-15222.07 | -5.8% |
| **+10¢ (15¢ stop)** | 91935 | 91715 | 220 (136) | 2 | $-33984.44 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 11-29 10:54 | +5 | BTC | UP | 0.68 | 0.76 | 0.51 |
| 11-29 10:54 | +10 stop | XRP | UP | 0.56 | open |  |
| 11-29 10:54 | +10 stop | DOGE | UP | 0.60 | open |  |
| 11-29 10:54 | +15 | DOGE | UP | 0.60 | open |  |
| 11-29 10:54 | +10 | DOGE | UP | 0.60 | open |  |
| 11-29 10:54 | +5 | DOGE | UP | 0.60 | 0.67 | 0.37 |
| 11-29 10:54 | +5 | ETH | DOWN | 0.53 | open |  |
| 11-29 10:54 | +10 stop | BTC | UP | 0.57 | 0.67 | 0.66 |
| 11-29 10:54 | +5 | BTC | UP | 0.57 | 0.64 | 0.35 |
| 11-29 10:53 | +10 stop | XRP | DOWN | 0.39 | 0.54 | 1.15 |
| 11-29 10:53 | +10 stop | ETH | DOWN | 0.56 | 0.40 | -1.95 |
| 11-29 10:53 | +20 | ETH | DOWN | 0.56 | open |  |
| 11-29 10:53 | +5 | ETH | DOWN | 0.56 | 0.61 | 0.15 |
| 11-29 10:53 | +10 stop | SOL | DOWN | 0.68 | 0.49 | -2.24 |
| 11-29 10:51 | +10 stop | BTC | UP | 0.71 | 0.49 | -2.53 |
| 11-29 10:51 | +10 stop | XRP | UP | 0.63 | 0.44 | -2.25 |
| 11-29 10:51 | +10 stop | ETH | UP | 0.69 | 0.50 | -2.23 |
| 11-29 10:51 | +10 | ETH | UP | 0.69 | open |  |
| 11-29 10:50 | +15 | ETH | UP | 0.68 | open |  |
| 11-29 10:50 | +5 | ETH | UP | 0.67 | 0.72 | 0.19 |
| 11-29 10:50 | +10 stop | BTC | UP | 0.68 | 0.52 | -1.94 |
| 11-29 10:50 | +20 | BTC | UP | 0.68 | open |  |
| 11-29 10:50 | +5 | BTC | UP | 0.68 | 0.75 | 0.40 |
| 11-29 10:49 | +10 stop | DOGE | UP | 0.70 | 0.51 | -2.23 |
| 11-29 10:49 | +10 | DOGE | UP | 0.69 | 0.79 | 0.73 |
| 11-29 10:49 | +5 | DOGE | UP | 0.69 | 0.76 | 0.42 |
| 11-29 10:49 | +15 | BTC | UP | 0.68 | open |  |
| 11-29 10:49 | +10 stop | ZEC | DOWN | 0.67 | 0.79 | 0.92 |
| 11-29 10:49 | +10 | ZEC | DOWN | 0.67 | 0.79 | 0.92 |
| 11-29 10:49 | +10 stop | XRP | DOWN | 0.61 | 0.42 | -2.25 |
| 11-29 10:49 | +10 | XRP | DOWN | 0.61 | open |  |
| 11-29 10:49 | +10 stop | BNB | DOWN | 0.55 | 0.73 | 1.48 |
| 11-29 10:49 | +10 stop | SOL | UP | 0.66 | 0.45 | -2.44 |
| 11-29 10:49 | +10 | SOL | UP | 0.66 | open |  |
| 11-29 10:49 | +5 | SOL | UP | 0.66 | open |  |
| 11-29 10:48 | +5 | BTC | UP | 0.55 | 0.67 | 0.86 |
| 11-29 10:48 | +5 | XRP | UP | 0.70 | open |  |
| 11-29 10:47 | +5 | ZEC | DOWN | 0.64 | 0.70 | 0.28 |
| 11-29 10:47 | +10 stop | ETH | UP | 0.58 | 0.69 | 0.77 |
| 11-29 10:47 | +10 | ETH | UP | 0.58 | 0.69 | 0.77 |

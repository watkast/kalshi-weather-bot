# Range-Scalp Bot

*Updated Sun Nov 29 01:38 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 75246 | 65661 | 9585 (172) | 4 | $-20132.31 | -4.3% |
| **+10¢** | 56042 | 44856 | 11186 (218) | 6 | $-18694.82 | -5.3% |
| **+15¢** | 46918 | 34868 | 12050 (276) | 7 | $-16755.47 | -5.7% |
| **+20¢** | 41743 | 29062 | 12681 (344) | 7 | $-15096.94 | -5.8% |
| **+10¢ (15¢ stop)** | 91560 | 91340 | 220 (136) | 4 | $-33820.05 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 11-29 01:38 | +10 stop | DOGE | DOWN | 0.56 | open |  |
| 11-29 01:38 | +10 | DOGE | DOWN | 0.56 | open |  |
| 11-29 01:38 | +5 | DOGE | DOWN | 0.56 | open |  |
| 11-29 01:37 | +10 stop | ZEC | DOWN | 0.61 | open |  |
| 11-29 01:37 | +10 stop | BTC | DOWN | 0.55 | open |  |
| 11-29 01:37 | +5 | BTC | DOWN | 0.55 | open |  |
| 11-29 01:37 | +10 stop | NEAR | DOWN | 0.68 | open |  |
| 11-29 01:37 | +5 | HYPE | DOWN | 0.65 | open |  |
| 11-29 01:37 | +5 | NEAR | DOWN | 0.69 | 0.78 | 0.62 |
| 11-29 01:37 | +10 stop | BTC | UP | 0.57 | 0.28 | -3.23 |
| 11-29 01:37 | +10 | BTC | UP | 0.57 | open |  |
| 11-29 01:37 | +5 | BTC | UP | 0.57 | 0.62 | 0.15 |
| 11-29 01:37 | +5 | ETH | UP | 0.49 | 0.62 | 0.95 |
| 11-29 01:36 | +10 stop | SOL | DOWN | 0.69 | 0.83 | 1.15 |
| 11-29 01:36 | +20 | SOL | DOWN | 0.69 | 0.89 | 1.78 |
| 11-29 01:36 | +15 | SOL | DOWN | 0.69 | 0.85 | 1.36 |
| 11-29 01:36 | +10 | SOL | DOWN | 0.69 | 0.83 | 1.15 |
| 11-29 01:36 | +5 | SOL | DOWN | 0.69 | 0.83 | 1.15 |
| 11-29 01:36 | +10 stop | HYPE | UP | 0.47 | 0.31 | -1.93 |
| 11-29 01:36 | +10 | HYPE | UP | 0.47 | open |  |
| 11-29 01:36 | +5 | HYPE | UP | 0.47 | 0.55 | 0.44 |
| 11-29 01:36 | +5 | NEAR | UP | 0.50 | 0.56 | 0.24 |
| 11-29 01:36 | +10 stop | ZEC | UP | 0.63 | 0.47 | -1.95 |
| 11-29 01:36 | +20 | ZEC | UP | 0.64 | open |  |
| 11-29 01:36 | +15 | ZEC | UP | 0.62 | open |  |
| 11-29 01:36 | +10 | ZEC | UP | 0.63 | open |  |
| 11-29 01:36 | +5 | ZEC | UP | 0.63 | open |  |
| 11-29 01:35 | +5 | NEAR | UP | 0.58 | 0.70 | 0.87 |
| 11-29 01:33 | +10 stop | XRP | UP | 0.71 | 0.83 | 0.95 |
| 11-29 01:33 | +20 | XRP | UP | 0.71 | open |  |
| 11-29 01:33 | +15 | XRP | UP | 0.71 | open |  |
| 11-29 01:33 | +10 | XRP | UP | 0.71 | 0.83 | 0.95 |
| 11-29 01:33 | +5 | XRP | UP | 0.71 | 0.77 | 0.32 |
| 11-29 01:32 | +5 | BNB | UP | 0.71 | 0.80 | 0.63 |
| 11-29 01:31 | +10 stop | DOGE | UP | 0.71 | 0.81 | 0.74 |
| 11-29 01:31 | +20 | DOGE | UP | 0.71 | open |  |
| 11-29 01:31 | +15 | DOGE | UP | 0.71 | open |  |
| 11-29 01:31 | +10 | DOGE | UP | 0.71 | 0.81 | 0.74 |
| 11-29 01:31 | +5 | DOGE | UP | 0.71 | 0.76 | 0.22 |
| 11-29 01:31 | +10 stop | BNB | UP | 0.65 | 0.80 | 1.22 |

# Range-Scalp Bot

*Updated Sun Nov 29 03:00 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 75334 | 65740 | 9594 (172) | 3 | $-20147.12 | -4.3% |
| **+10¢** | 56113 | 44921 | 11192 (218) | 4 | $-18657.89 | -5.3% |
| **+15¢** | 46982 | 34928 | 12054 (276) | 4 | $-16679.12 | -5.7% |
| **+20¢** | 41799 | 29113 | 12686 (344) | 3 | $-15021.86 | -5.7% |
| **+10¢ (15¢ stop)** | 91667 | 91447 | 220 (136) | 0 | $-33860.37 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 11-29 02:56 | +10 stop | XRP | UP | 0.57 | 0.39 | -2.15 |
| 11-29 02:56 | +15 | XRP | UP | 0.57 | open |  |
| 11-29 02:56 | +10 | XRP | UP | 0.57 | open |  |
| 11-29 02:56 | +5 | XRP | UP | 0.57 | open |  |
| 11-29 02:55 | +10 stop | DOGE | DOWN | 0.60 | 0.73 | 0.99 |
| 11-29 02:53 | +10 stop | BNB | UP | 0.65 | 0.83 | 1.54 |
| 11-29 02:53 | +10 stop | HYPE | DOWN | 0.48 | 0.21 | -3.05 |
| 11-29 02:53 | +10 | HYPE | DOWN | 0.50 | open |  |
| 11-29 02:53 | +5 | HYPE | DOWN | 0.50 | 0.55 | 0.18 |
| 11-29 02:53 | +10 stop | SOL | DOWN | 0.52 | 0.37 | -1.85 |
| 11-29 02:53 | +10 stop | DOGE | DOWN | 0.68 | 0.53 | -1.84 |
| 11-29 02:53 | +10 | DOGE | DOWN | 0.68 | 0.82 | 1.13 |
| 11-29 02:53 | +5 | DOGE | DOWN | 0.68 | 0.73 | 0.20 |
| 11-29 02:52 | +10 stop | BTC | UP | 0.53 | 0.69 | 1.27 |
| 11-29 02:52 | +10 stop | NEAR | UP | 0.69 | 0.82 | 1.08 |
| 11-29 02:52 | +10 stop | ZEC | UP | 0.65 | 0.85 | 1.75 |
| 11-29 02:52 | +10 stop | ZEC | UP | 0.55 | 0.65 | 0.66 |
| 11-29 02:52 | +10 stop | HYPE | UP | 0.55 | 0.39 | -1.95 |
| 11-29 02:52 | +20 | HYPE | UP | 0.56 | 0.78 | 1.89 |
| 11-29 02:52 | +15 | HYPE | UP | 0.56 | 0.78 | 1.89 |
| 11-29 02:52 | +10 | HYPE | UP | 0.52 | 0.62 | 0.65 |
| 11-29 02:52 | +5 | HYPE | UP | 0.52 | 0.62 | 0.65 |
| 11-29 02:51 | +5 | DOGE | DOWN | 0.64 | 0.73 | 0.59 |
| 11-29 02:51 | +10 stop | NEAR | UP | 0.69 | 0.52 | -2.03 |
| 11-29 02:51 | +15 | NEAR | UP | 0.69 | 0.89 | 1.78 |
| 11-29 02:51 | +10 | NEAR | UP | 0.69 | 0.82 | 1.04 |
| 11-29 02:51 | +5 | NEAR | UP | 0.69 | 0.82 | 1.04 |
| 11-29 02:51 | +10 stop | SOL | UP | 0.57 | 0.40 | -2.05 |
| 11-29 02:50 | +10 stop | BTC | UP | 0.62 | 0.40 | -2.54 |
| 11-29 02:50 | +10 stop | SOL | UP | 0.69 | 0.54 | -1.83 |
| 11-29 02:48 | +10 stop | ETH | UP | 0.71 | 0.81 | 0.74 |
| 11-29 02:48 | +20 | ETH | UP | 0.71 | 0.92 | 1.88 |
| 11-29 02:48 | +15 | ETH | UP | 0.71 | 0.86 | 1.26 |
| 11-29 02:48 | +10 | ETH | UP | 0.71 | 0.81 | 0.74 |
| 11-29 02:48 | +5 | ETH | UP | 0.71 | 0.77 | 0.32 |
| 11-29 02:48 | +10 stop | ZEC | UP | 0.60 | 0.72 | 0.88 |
| 11-29 02:48 | +5 | HYPE | UP | 0.64 | 0.72 | 0.48 |
| 11-29 02:47 | +10 stop | BNB | UP | 0.62 | 0.43 | -2.25 |
| 11-29 02:47 | +20 | BNB | UP | 0.62 | 0.83 | 1.83 |
| 11-29 02:47 | +15 | BNB | UP | 0.62 | 0.83 | 1.83 |

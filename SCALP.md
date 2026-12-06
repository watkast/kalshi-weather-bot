# Range-Scalp Bot

*Updated Sun Dec 06 16:44 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 80751 | 70428 | 10323 (184) | 4 | $-21941.83 | -4.3% |
| **+10¢** | 60038 | 47951 | 12087 (229) | 4 | $-20816.97 | -5.5% |
| **+15¢** | 50299 | 37290 | 13009 (291) | 5 | $-18760.95 | -5.9% |
| **+20¢** | 44768 | 31082 | 13686 (365) | 4 | $-16976.74 | -6.0% |
| **+10¢ (15¢ stop)** | 98112 | 97867 | 245 (146) | 0 | $-36272.84 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-06 16:43 | +10 | SOL | DOWN | 0.69 | 0.89 | 1.80 |
| 12-06 16:43 | +5 | SOL | DOWN | 0.68 | 0.89 | 1.86 |
| 12-06 16:42 | +10 stop | XRP | UP | 0.62 | 0.76 | 1.09 |
| 12-06 16:41 | +10 stop | ETH | DOWN | 0.61 | 0.76 | 1.20 |
| 12-06 16:40 | +10 stop | SOL | DOWN | 0.66 | 0.89 | 2.07 |
| 12-06 16:40 | +20 | SOL | DOWN | 0.69 | 0.89 | 1.78 |
| 12-06 16:40 | +10 | SOL | DOWN | 0.64 | 0.74 | 0.69 |
| 12-06 16:40 | +5 | SOL | DOWN | 0.64 | 0.74 | 0.69 |
| 12-06 16:40 | +10 stop | DOGE | UP | 0.69 | 0.85 | 1.36 |
| 12-06 16:40 | +10 | DOGE | UP | 0.71 | 0.85 | 1.16 |
| 12-06 16:40 | +5 | DOGE | UP | 0.71 | 0.85 | 1.16 |
| 12-06 16:40 | +10 stop | NEAR | DOWN | 0.70 | 0.81 | 0.84 |
| 12-06 16:39 | +10 stop | XRP | DOWN | 0.61 | 0.39 | -2.54 |
| 12-06 16:39 | +5 | BTC | UP | 0.56 | open |  |
| 12-06 16:39 | +10 stop | NEAR | UP | 0.61 | 0.41 | -2.34 |
| 12-06 16:39 | +15 | NEAR | UP | 0.62 | open |  |
| 12-06 16:39 | +10 | NEAR | UP | 0.62 | open |  |
| 12-06 16:39 | +5 | NEAR | UP | 0.62 | open |  |
| 12-06 16:38 | +10 stop | HYPE | DOWN | 0.63 | 0.75 | 0.89 |
| 12-06 16:38 | +15 | HYPE | DOWN | 0.63 | 0.78 | 1.20 |
| 12-06 16:38 | +10 | HYPE | DOWN | 0.64 | 0.75 | 0.79 |
| 12-06 16:37 | +10 stop | BTC | UP | 0.70 | 0.54 | -1.93 |
| 12-06 16:37 | +10 | BTC | UP | 0.70 | open |  |
| 12-06 16:37 | +10 stop | XRP | UP | 0.56 | 0.36 | -2.35 |
| 12-06 16:37 | +5 | HYPE | DOWN | 0.69 | 0.75 | 0.27 |
| 12-06 16:37 | +10 stop | ETH | UP | 0.60 | 0.42 | -2.15 |
| 12-06 16:37 | +5 | BTC | UP | 0.68 | 0.73 | 0.20 |
| 12-06 16:37 | +10 stop | HYPE | DOWN | 0.61 | 0.71 | 0.68 |
| 12-06 16:36 | +10 stop | SOL | UP | 0.70 | 0.80 | 0.75 |
| 12-06 16:36 | +15 | SOL | UP | 0.70 | open |  |
| 12-06 16:36 | +10 | SOL | UP | 0.70 | 0.80 | 0.75 |
| 12-06 16:36 | +5 | SOL | UP | 0.70 | 0.78 | 0.53 |
| 12-06 16:36 | +10 stop | BTC | UP | 0.58 | 0.68 | 0.66 |
| 12-06 16:36 | +10 | BTC | UP | 0.58 | 0.68 | 0.66 |
| 12-06 16:36 | +5 | BTC | UP | 0.58 | 0.63 | 0.15 |
| 12-06 16:36 | +10 stop | BNB | UP | 0.54 | 0.37 | -2.05 |
| 12-06 16:36 | +10 stop | ETH | UP | 0.61 | 0.45 | -1.95 |
| 12-06 16:36 | +5 | ETH | UP | 0.61 | open |  |
| 12-06 16:35 | +10 stop | HYPE | UP | 0.61 | 0.42 | -2.25 |
| 12-06 16:35 | +10 stop | XRP | UP | 0.66 | 0.49 | -2.04 |

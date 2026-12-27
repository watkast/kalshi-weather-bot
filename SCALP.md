# Range-Scalp Bot

*Updated Sun Dec 27 20:06 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 103734 | 90555 | 13179 (270) | 1 | $-27487.22 | -4.2% |
| **+10¢** | 76664 | 61208 | 15456 (329) | 1 | $-26248.06 | -5.5% |
| **+15¢** | 64114 | 47509 | 16605 (413) | 1 | $-23403.47 | -5.8% |
| **+20¢** | 57038 | 39564 | 17474 (513) | 1 | $-21054.42 | -5.9% |
| **+10¢ (15¢ stop)** | 124770 | 124403 | 367 (219) | 1 | $-44264.34 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-27 20:06 | +10 stop | HYPE | DOWN | 0.68 | open |  |
| 12-27 20:06 | +20 | HYPE | DOWN | 0.68 | open |  |
| 12-27 20:06 | +15 | HYPE | DOWN | 0.68 | open |  |
| 12-27 20:06 | +10 | HYPE | DOWN | 0.68 | open |  |
| 12-27 20:06 | +5 | HYPE | DOWN | 0.60 | open |  |
| 12-27 19:57 | +10 stop | XRP | DOWN | 0.43 | 0.64 | 1.75 |
| 12-27 19:57 | +10 | XRP | DOWN | 0.43 | 0.64 | 1.75 |
| 12-27 19:57 | +5 | XRP | DOWN | 0.43 | 0.64 | 1.75 |
| 12-27 19:55 | +5 | ETH | UP | 0.60 | 0.65 | 0.17 |
| 12-27 19:55 | +10 stop | NEAR | UP | 0.56 | 0.81 | 2.21 |
| 12-27 19:54 | +5 | ETH | UP | 0.58 | 0.65 | 0.37 |
| 12-27 19:54 | +5 | ETH | UP | 0.61 | 0.66 | 0.19 |
| 12-27 19:53 | +10 stop | XRP | UP | 0.62 | 0.73 | 0.79 |
| 12-27 19:53 | +10 | XRP | UP | 0.62 | 0.73 | 0.79 |
| 12-27 19:53 | +5 | XRP | UP | 0.62 | 0.67 | 0.17 |
| 12-27 19:53 | +10 stop | NEAR | UP | 0.54 | 0.65 | 0.76 |
| 12-27 19:52 | +10 stop | SOL | UP | 0.68 | 0.85 | 1.45 |
| 12-27 19:52 | +20 | SOL | UP | 0.68 | 0.96 | 2.66 |
| 12-27 19:52 | +15 | SOL | UP | 0.68 | 0.85 | 1.45 |
| 12-27 19:52 | +10 | SOL | UP | 0.68 | 0.85 | 1.45 |
| 12-27 19:52 | +5 | SOL | UP | 0.68 | 0.74 | 0.30 |
| 12-27 19:51 | +10 stop | NEAR | UP | 0.70 | 0.50 | -2.33 |
| 12-27 19:50 | +5 | BNB | UP | 0.65 | 0.70 | 0.19 |
| 12-27 19:50 | +5 | BNB | UP | 0.55 | 0.61 | 0.25 |
| 12-27 19:50 | +10 stop | BTC | UP | 0.62 | 0.73 | 0.79 |
| 12-27 19:50 | +5 | BTC | UP | 0.62 | 0.67 | 0.17 |
| 12-27 19:50 | +10 stop | DOGE | UP | 0.65 | 0.76 | 0.81 |
| 12-27 19:50 | +10 | DOGE | UP | 0.66 | 0.76 | 0.71 |
| 12-27 19:50 | +5 | DOGE | UP | 0.66 | 0.71 | 0.19 |
| 12-27 19:50 | +10 stop | NEAR | UP | 0.53 | 0.66 | 0.96 |
| 12-27 19:50 | +10 stop | SOL | UP | 0.52 | 0.64 | 0.85 |
| 12-27 19:50 | +10 | SOL | UP | 0.52 | 0.64 | 0.85 |
| 12-27 19:49 | +5 | SOL | UP | 0.56 | 0.64 | 0.45 |
| 12-27 19:48 | +5 | XRP | DOWN | 0.64 | 0.69 | 0.18 |
| 12-27 19:48 | +10 stop | BNB | UP | 0.67 | 0.78 | 0.81 |
| 12-27 19:48 | +10 | BNB | UP | 0.67 | 0.78 | 0.81 |
| 12-27 19:48 | +5 | BNB | UP | 0.67 | 0.73 | 0.30 |
| 12-27 19:48 | +10 | BTC | UP | 0.71 | 0.82 | 0.84 |
| 12-27 19:48 | +5 | BTC | UP | 0.70 | 0.75 | 0.21 |
| 12-27 19:47 | +10 stop | BNB | UP | 0.65 | 0.75 | 0.70 |

# Range-Scalp Bot

*Updated Tue Dec 29 13:42 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 105612 | 92141 | 13471 (279) | 4 | $-28328.01 | -4.3% |
| **+10¢** | 78066 | 62272 | 15794 (347) | 4 | $-27054.73 | -5.5% |
| **+15¢** | 65293 | 48319 | 16974 (434) | 5 | $-24225.37 | -5.9% |
| **+20¢** | 58116 | 40261 | 17855 (535) | 5 | $-21789.79 | -6.0% |
| **+10¢ (15¢ stop)** | 127098 | 126719 | 379 (227) | 0 | $-45014.83 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-29 13:39 | +10 stop | BNB | DOWN | 0.60 | 0.70 | 0.68 |
| 12-29 13:39 | +10 stop | BTC | DOWN | 0.69 | 0.89 | 1.78 |
| 12-29 13:39 | +20 | BTC | DOWN | 0.68 | 0.89 | 1.87 |
| 12-29 13:39 | +15 | BTC | DOWN | 0.68 | 0.89 | 1.87 |
| 12-29 13:39 | +10 | BTC | DOWN | 0.68 | 0.89 | 1.87 |
| 12-29 13:39 | +5 | BTC | DOWN | 0.68 | 0.77 | 0.61 |
| 12-29 13:39 | +10 stop | HYPE | DOWN | 0.64 | 0.74 | 0.69 |
| 12-29 13:39 | +10 stop | ETH | DOWN | 0.70 | 0.85 | 1.26 |
| 12-29 13:39 | +10 | ETH | DOWN | 0.70 | 0.85 | 1.26 |
| 12-29 13:39 | +5 | ETH | DOWN | 0.71 | 0.85 | 1.16 |
| 12-29 13:39 | +10 stop | SOL | DOWN | 0.69 | 0.83 | 1.15 |
| 12-29 13:39 | +20 | SOL | DOWN | 0.69 | 0.89 | 1.78 |
| 12-29 13:39 | +15 | SOL | DOWN | 0.69 | 0.89 | 1.78 |
| 12-29 13:39 | +10 | SOL | DOWN | 0.68 | 0.83 | 1.24 |
| 12-29 13:39 | +5 | SOL | DOWN | 0.68 | 0.83 | 1.24 |
| 12-29 13:38 | +10 stop | ETH | UP | 0.46 | 0.60 | 1.05 |
| 12-29 13:38 | +20 | ETH | UP | 0.46 | open |  |
| 12-29 13:38 | +15 | ETH | UP | 0.46 | open |  |
| 12-29 13:38 | +10 | ETH | UP | 0.46 | 0.60 | 1.05 |
| 12-29 13:38 | +5 | ETH | UP | 0.46 | 0.60 | 1.05 |
| 12-29 13:38 | +10 | HYPE | UP | 0.60 | open |  |
| 12-29 13:38 | +20 | NEAR | UP | 0.58 | open |  |
| 12-29 13:38 | +15 | NEAR | UP | 0.58 | open |  |
| 12-29 13:37 | +10 stop | HYPE | UP | 0.70 | 0.55 | -1.83 |
| 12-29 13:37 | +5 | HYPE | UP | 0.70 | open |  |
| 12-29 13:37 | +10 stop | DOGE | DOWN | 0.63 | 0.75 | 0.89 |
| 12-29 13:37 | +10 | NEAR | UP | 0.71 | open |  |
| 12-29 13:37 | +5 | NEAR | UP | 0.70 | open |  |
| 12-29 13:37 | +5 | ZEC | UP | 0.66 | open |  |
| 12-29 13:37 | +10 stop | XRP | UP | 0.52 | 0.62 | 0.65 |
| 12-29 13:37 | +10 stop | NEAR | UP | 0.66 | 0.47 | -2.24 |
| 12-29 13:36 | +10 stop | ZEC | UP | 0.61 | 0.38 | -2.64 |
| 12-29 13:36 | +10 | ZEC | UP | 0.61 | open |  |
| 12-29 13:36 | +5 | ZEC | UP | 0.61 | 0.68 | 0.37 |
| 12-29 13:36 | +10 | ETH | UP | 0.58 | 0.69 | 0.77 |
| 12-29 13:36 | +5 | SOL | UP | 0.48 | 0.56 | 0.44 |
| 12-29 13:35 | +10 stop | BTC | UP | 0.65 | 0.81 | 1.33 |
| 12-29 13:35 | +20 | BNB | UP | 0.71 | open |  |
| 12-29 13:35 | +15 | BNB | UP | 0.71 | open |  |
| 12-29 13:35 | +5 | ETH | UP | 0.67 | 0.75 | 0.50 |

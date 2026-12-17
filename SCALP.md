# Range-Scalp Bot

*Updated Thu Dec 17 14:54 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 88421 | 77110 | 11311 (229) | 3 | $-23882.72 | -4.3% |
| **+10¢** | 65618 | 52401 | 13217 (284) | 3 | $-22402.02 | -5.4% |
| **+15¢** | 54923 | 40695 | 14228 (361) | 3 | $-20164.18 | -5.9% |
| **+20¢** | 48880 | 33913 | 14967 (442) | 3 | $-18194.37 | -5.9% |
| **+10¢ (15¢ stop)** | 107050 | 106746 | 304 (185) | 0 | $-38949.97 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-17 14:52 | +10 stop | SOL | UP | 0.64 | 0.82 | 1.52 |
| 12-17 14:52 | +10 stop | ZEC | UP | 0.54 | 0.86 | 2.93 |
| 12-17 14:51 | +10 stop | SOL | UP | 0.61 | 0.75 | 1.09 |
| 12-17 14:49 | +10 stop | ZEC | DOWN | 0.61 | 0.45 | -1.95 |
| 12-17 14:49 | +10 | ZEC | DOWN | 0.61 | open |  |
| 12-17 14:49 | +5 | ZEC | DOWN | 0.61 | open |  |
| 12-17 14:49 | +5 | SOL | DOWN | 0.64 | open |  |
| 12-17 14:49 | +5 | BTC | UP | 0.58 | 0.63 | 0.15 |
| 12-17 14:48 | +10 stop | ETH | DOWN | 0.59 | 0.43 | -1.95 |
| 12-17 14:48 | +20 | ETH | DOWN | 0.60 | open |  |
| 12-17 14:48 | +15 | ETH | DOWN | 0.60 | open |  |
| 12-17 14:48 | +10 | ETH | DOWN | 0.60 | open |  |
| 12-17 14:48 | +5 | ETH | DOWN | 0.61 | open |  |
| 12-17 14:48 | +10 stop | NEAR | UP | 0.60 | 0.79 | 1.56 |
| 12-17 14:48 | +20 | NEAR | UP | 0.60 | 0.81 | 1.77 |
| 12-17 14:48 | +15 | NEAR | UP | 0.60 | 0.79 | 1.56 |
| 12-17 14:48 | +10 | NEAR | UP | 0.60 | 0.79 | 1.56 |
| 12-17 14:48 | +5 | NEAR | UP | 0.60 | 0.66 | 0.22 |
| 12-17 14:48 | +5 | HYPE | UP | 0.58 | 0.69 | 0.77 |
| 12-17 14:47 | +10 stop | SOL | DOWN | 0.68 | 0.43 | -2.84 |
| 12-17 14:47 | +20 | SOL | DOWN | 0.68 | open |  |
| 12-17 14:47 | +15 | SOL | DOWN | 0.67 | open |  |
| 12-17 14:47 | +10 | SOL | DOWN | 0.67 | open |  |
| 12-17 14:47 | +5 | SOL | DOWN | 0.67 | 0.73 | 0.30 |
| 12-17 14:47 | +5 | DOGE | UP | 0.57 | 0.76 | 1.59 |
| 12-17 14:47 | +10 stop | BTC | UP | 0.52 | 0.63 | 0.75 |
| 12-17 14:47 | +20 | BTC | UP | 0.51 | 0.78 | 2.39 |
| 12-17 14:47 | +15 | BTC | UP | 0.51 | 0.67 | 1.26 |
| 12-17 14:47 | +10 | BTC | UP | 0.51 | 0.63 | 0.85 |
| 12-17 14:47 | +5 | BTC | UP | 0.52 | 0.59 | 0.35 |
| 12-17 14:47 | +10 stop | XRP | UP | 0.66 | 0.82 | 1.33 |
| 12-17 14:47 | +20 | XRP | UP | 0.66 | 0.87 | 1.86 |
| 12-17 14:47 | +15 | XRP | UP | 0.66 | 0.82 | 1.33 |
| 12-17 14:47 | +10 | XRP | UP | 0.66 | 0.82 | 1.33 |
| 12-17 14:47 | +5 | XRP | UP | 0.66 | 0.74 | 0.50 |
| 12-17 14:46 | +10 stop | HYPE | UP | 0.61 | 0.77 | 1.32 |
| 12-17 14:46 | +20 | HYPE | UP | 0.61 | 0.83 | 1.97 |
| 12-17 14:46 | +15 | HYPE | UP | 0.60 | 0.77 | 1.41 |
| 12-17 14:46 | +10 | HYPE | UP | 0.59 | 0.69 | 0.68 |
| 12-17 14:46 | +5 | HYPE | UP | 0.59 | 0.64 | 0.18 |

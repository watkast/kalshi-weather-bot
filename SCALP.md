# Range-Scalp Bot

*Updated Fri Dec 18 16:54 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 90197 | 78684 | 11513 (233) | 0 | $-24192.19 | -4.3% |
| **+10¢** | 66897 | 53436 | 13461 (289) | 1 | $-22712.87 | -5.4% |
| **+15¢** | 56011 | 41530 | 14481 (366) | 2 | $-20341.66 | -5.8% |
| **+20¢** | 49838 | 34611 | 15227 (449) | 2 | $-18251.34 | -5.8% |
| **+10¢ (15¢ stop)** | 109108 | 108801 | 307 (187) | 1 | $-39542.52 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-18 16:54 | +10 stop | NEAR | DOWN | 0.61 | open |  |
| 12-18 16:53 | +10 stop | ETH | DOWN | 0.66 | 0.78 | 0.91 |
| 12-18 16:53 | +5 | ETH | DOWN | 0.67 | 0.78 | 0.84 |
| 12-18 16:52 | +10 stop | NEAR | DOWN | 0.54 | 0.66 | 0.86 |
| 12-18 16:51 | +10 stop | NEAR | UP | 0.62 | 0.44 | -2.15 |
| 12-18 16:51 | +10 stop | NEAR | DOWN | 0.50 | 0.64 | 1.05 |
| 12-18 16:50 | +5 | ETH | DOWN | 0.60 | 0.65 | 0.17 |
| 12-18 16:49 | +10 stop | NEAR | DOWN | 0.53 | 0.63 | 0.65 |
| 12-18 16:49 | +10 stop | BNB | DOWN | 0.67 | 0.78 | 0.85 |
| 12-18 16:49 | +10 stop | SOL | DOWN | 0.69 | 0.80 | 0.83 |
| 12-18 16:49 | +5 | SOL | DOWN | 0.69 | 0.78 | 0.62 |
| 12-18 16:49 | +10 stop | BNB | UP | 0.39 | 0.58 | 1.55 |
| 12-18 16:49 | +10 stop | BTC | DOWN | 0.69 | 0.79 | 0.73 |
| 12-18 16:49 | +10 stop | ETH | UP | 0.51 | 0.34 | -2.04 |
| 12-18 16:49 | +10 stop | HYPE | UP | 0.58 | 0.36 | -2.52 |
| 12-18 16:49 | +5 | ETH | UP | 0.54 | 0.59 | 0.15 |
| 12-18 16:47 | +5 | ETH | DOWN | 0.66 | 0.72 | 0.29 |
| 12-18 16:46 | +10 stop | HYPE | DOWN | 0.69 | 0.38 | -3.42 |
| 12-18 16:46 | +20 | HYPE | DOWN | 0.69 | 0.92 | 2.06 |
| 12-18 16:46 | +15 | HYPE | DOWN | 0.69 | 0.84 | 1.25 |
| 12-18 16:46 | +10 | HYPE | DOWN | 0.69 | 0.84 | 1.25 |
| 12-18 16:46 | +5 | HYPE | DOWN | 0.68 | 0.75 | 0.40 |
| 12-18 16:46 | +10 stop | BTC | DOWN | 0.71 | 0.56 | -1.83 |
| 12-18 16:46 | +20 | BTC | DOWN | 0.71 | 0.91 | 1.81 |
| 12-18 16:46 | +15 | BTC | DOWN | 0.71 | 0.87 | 1.37 |
| 12-18 16:46 | +10 | BTC | DOWN | 0.71 | 0.83 | 0.95 |
| 12-18 16:46 | +5 | BTC | DOWN | 0.71 | 0.76 | 0.22 |
| 12-18 16:46 | +10 stop | NEAR | DOWN | 0.62 | 0.45 | -2.05 |
| 12-18 16:46 | +20 | NEAR | DOWN | 0.62 | open |  |
| 12-18 16:46 | +15 | NEAR | DOWN | 0.62 | open |  |
| 12-18 16:46 | +10 | NEAR | DOWN | 0.62 | open |  |
| 12-18 16:46 | +5 | NEAR | DOWN | 0.62 | 0.67 | 0.17 |
| 12-18 16:46 | +10 stop | SOL | DOWN | 0.70 | 0.55 | -1.83 |
| 12-18 16:46 | +20 | SOL | DOWN | 0.70 | 0.91 | 1.92 |
| 12-18 16:46 | +15 | SOL | DOWN | 0.70 | 0.91 | 1.92 |
| 12-18 16:46 | +10 | SOL | DOWN | 0.70 | 0.80 | 0.73 |
| 12-18 16:46 | +5 | SOL | DOWN | 0.70 | 0.76 | 0.32 |
| 12-18 16:46 | +10 stop | BNB | DOWN | 0.69 | 0.45 | -2.72 |
| 12-18 16:46 | +20 | BNB | DOWN | 0.69 | 0.91 | 2.00 |
| 12-18 16:46 | +15 | BNB | DOWN | 0.69 | 0.86 | 1.47 |

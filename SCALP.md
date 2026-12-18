# Range-Scalp Bot

*Updated Fri Dec 18 13:59 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 89986 | 78487 | 11499 (233) | 3 | $-24224.86 | -4.3% |
| **+10¢** | 66750 | 53307 | 13443 (289) | 3 | $-22748.53 | -5.4% |
| **+15¢** | 55882 | 41420 | 14462 (366) | 3 | $-20404.07 | -5.8% |
| **+20¢** | 49722 | 34514 | 15208 (449) | 2 | $-18338.67 | -5.9% |
| **+10¢ (15¢ stop)** | 108900 | 108593 | 307 (187) | 0 | $-39528.90 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-18 13:59 | +10 stop | HYPE | DOWN | 0.54 | 0.06 | -4.99 |
| 12-18 13:59 | +15 | HYPE | DOWN | 0.56 | open |  |
| 12-18 13:59 | +10 | HYPE | DOWN | 0.57 | open |  |
| 12-18 13:59 | +5 | HYPE | DOWN | 0.57 | open |  |
| 12-18 13:58 | +10 stop | SOL | DOWN | 0.38 | 0.69 | 2.78 |
| 12-18 13:57 | +10 stop | SOL | UP | 0.54 | 0.39 | -1.85 |
| 12-18 13:55 | +10 stop | BTC | UP | 0.50 | 0.78 | 2.49 |
| 12-18 13:54 | +10 stop | NEAR | DOWN | 0.70 | 0.52 | -2.13 |
| 12-18 13:53 | +5 | BTC | UP | 0.67 | 0.78 | 0.81 |
| 12-18 13:53 | +10 stop | SOL | DOWN | 0.56 | 0.70 | 1.07 |
| 12-18 13:53 | +10 stop | NEAR | DOWN | 0.57 | 0.69 | 0.87 |
| 12-18 13:53 | +10 stop | DOGE | DOWN | 0.65 | 0.77 | 0.91 |
| 12-18 13:53 | +10 stop | ETH | DOWN | 0.62 | 0.45 | -2.05 |
| 12-18 13:53 | +10 stop | BTC | UP | 0.70 | 0.50 | -2.33 |
| 12-18 13:52 | +10 stop | XRP | DOWN | 0.70 | 0.83 | 1.05 |
| 12-18 13:50 | +10 stop | HYPE | DOWN | 0.70 | 0.86 | 1.37 |
| 12-18 13:50 | +15 | HYPE | DOWN | 0.70 | 0.86 | 1.37 |
| 12-18 13:50 | +10 | HYPE | DOWN | 0.69 | 0.86 | 1.46 |
| 12-18 13:50 | +5 | HYPE | DOWN | 0.69 | 0.75 | 0.31 |
| 12-18 13:50 | +10 stop | ZEC | DOWN | 0.69 | 0.79 | 0.73 |
| 12-18 13:50 | +10 stop | BTC | DOWN | 0.69 | 0.43 | -2.93 |
| 12-18 13:50 | +10 stop | NEAR | DOWN | 0.66 | 0.76 | 0.71 |
| 12-18 13:50 | +10 stop | SOL | DOWN | 0.70 | 0.54 | -1.93 |
| 12-18 13:50 | +10 stop | XRP | DOWN | 0.70 | 0.81 | 0.84 |
| 12-18 13:50 | +10 stop | XRP | UP | 0.45 | 0.57 | 0.84 |
| 12-18 13:50 | +10 stop | DOGE | DOWN | 0.65 | 0.76 | 0.80 |
| 12-18 13:49 | +10 stop | BTC | UP | 0.63 | 0.45 | -2.15 |
| 12-18 13:49 | +15 | BTC | UP | 0.63 | 0.78 | 1.20 |
| 12-18 13:49 | +10 | BTC | UP | 0.63 | 0.78 | 1.20 |
| 12-18 13:49 | +5 | BTC | UP | 0.63 | 0.70 | 0.38 |
| 12-18 13:49 | +5 | BNB | DOWN | 0.70 | 0.76 | 0.32 |
| 12-18 13:49 | +10 stop | BNB | DOWN | 0.65 | 0.76 | 0.82 |
| 12-18 13:48 | +10 stop | SOL | UP | 0.71 | 0.51 | -2.33 |
| 12-18 13:48 | +10 | SOL | UP | 0.71 | 0.98 | 2.54 |
| 12-18 13:48 | +5 | SOL | UP | 0.71 | 0.98 | 2.54 |
| 12-18 13:48 | +10 stop | NEAR | UP | 0.70 | 0.42 | -3.13 |
| 12-18 13:48 | +5 | NEAR | UP | 0.70 | 0.75 | 0.21 |
| 12-18 13:48 | +10 stop | ETH | UP | 0.65 | 0.40 | -2.83 |
| 12-18 13:48 | +15 | ETH | UP | 0.65 | 0.81 | 1.33 |
| 12-18 13:48 | +10 | ETH | UP | 0.65 | 0.81 | 1.33 |

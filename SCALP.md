# Range-Scalp Bot

*Updated Thu Dec 17 21:41 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 88930 | 77556 | 11374 (229) | 2 | $-24015.15 | -4.3% |
| **+10¢** | 65974 | 52675 | 13299 (285) | 4 | $-22590.26 | -5.4% |
| **+15¢** | 55229 | 40921 | 14308 (362) | 4 | $-20285.40 | -5.9% |
| **+20¢** | 49149 | 34102 | 15047 (443) | 4 | $-18273.23 | -5.9% |
| **+10¢ (15¢ stop)** | 107651 | 107347 | 304 (185) | 1 | $-39169.28 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-17 21:41 | +10 stop | ETH | DOWN | 0.68 | open |  |
| 12-17 21:41 | +10 | ETH | DOWN | 0.70 | open |  |
| 12-17 21:41 | +5 | ETH | DOWN | 0.69 | open |  |
| 12-17 21:40 | +10 stop | ETH | DOWN | 0.58 | 0.69 | 0.77 |
| 12-17 21:40 | +20 | ETH | DOWN | 0.58 | open |  |
| 12-17 21:40 | +10 | ETH | DOWN | 0.58 | 0.69 | 0.77 |
| 12-17 21:40 | +5 | ETH | DOWN | 0.58 | 0.69 | 0.77 |
| 12-17 21:40 | +10 stop | HYPE | UP | 0.63 | 0.37 | -2.94 |
| 12-17 21:40 | +15 | HYPE | UP | 0.63 | open |  |
| 12-17 21:40 | +10 | HYPE | UP | 0.63 | open |  |
| 12-17 21:40 | +5 | HYPE | UP | 0.63 | 0.68 | 0.17 |
| 12-17 21:39 | +15 | NEAR | DOWN | 0.70 | 0.91 | 1.85 |
| 12-17 21:39 | +5 | NEAR | DOWN | 0.71 | 0.79 | 0.53 |
| 12-17 21:37 | +10 stop | NEAR | DOWN | 0.64 | 0.74 | 0.69 |
| 12-17 21:37 | +10 | NEAR | DOWN | 0.65 | 0.75 | 0.70 |
| 12-17 21:36 | +5 | NEAR | DOWN | 0.63 | 0.68 | 0.17 |
| 12-17 21:36 | +10 stop | BTC | DOWN | 0.67 | 0.77 | 0.71 |
| 12-17 21:36 | +10 stop | DOGE | DOWN | 0.70 | 0.82 | 0.94 |
| 12-17 21:36 | +10 | DOGE | DOWN | 0.70 | 0.82 | 0.94 |
| 12-17 21:36 | +5 | DOGE | DOWN | 0.70 | 0.76 | 0.32 |
| 12-17 21:36 | +10 stop | BNB | DOWN | 0.64 | 0.78 | 1.10 |
| 12-17 21:36 | +10 stop | HYPE | UP | 0.50 | 0.61 | 0.75 |
| 12-17 21:36 | +15 | HYPE | UP | 0.50 | 0.76 | 2.29 |
| 12-17 21:36 | +10 | HYPE | UP | 0.50 | 0.61 | 0.75 |
| 12-17 21:36 | +5 | HYPE | UP | 0.50 | 0.61 | 0.75 |
| 12-17 21:36 | +5 | BNB | DOWN | 0.61 | 0.70 | 0.58 |
| 12-17 21:35 | +10 stop | ETH | UP | 0.67 | 0.79 | 0.92 |
| 12-17 21:35 | +15 | ETH | UP | 0.67 | open |  |
| 12-17 21:35 | +10 | ETH | UP | 0.67 | 0.79 | 0.92 |
| 12-17 21:35 | +5 | ETH | UP | 0.67 | 0.74 | 0.40 |
| 12-17 21:34 | +5 | BNB | UP | 0.57 | 0.65 | 0.46 |
| 12-17 21:34 | +5 | ETH | UP | 0.62 | 0.73 | 0.79 |
| 12-17 21:33 | +10 stop | XRP | DOWN | 0.64 | 0.77 | 1.04 |
| 12-17 21:33 | +20 | XRP | DOWN | 0.64 | 0.89 | 2.30 |
| 12-17 21:33 | +15 | XRP | DOWN | 0.64 | 0.81 | 1.46 |
| 12-17 21:33 | +10 | XRP | DOWN | 0.64 | 0.77 | 1.04 |
| 12-17 21:33 | +5 | XRP | DOWN | 0.63 | 0.69 | 0.29 |
| 12-17 21:33 | +10 stop | BTC | UP | 0.60 | 0.44 | -1.95 |
| 12-17 21:33 | +20 | BTC | UP | 0.60 | open |  |
| 12-17 21:33 | +15 | BTC | UP | 0.60 | open |  |

# Range-Scalp Bot

*Updated Sat Dec 26 14:29 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 101771 | 88824 | 12947 (268) | 3 | $-27022.62 | -4.2% |
| **+10¢** | 75248 | 60073 | 15175 (327) | 4 | $-25754.88 | -5.4% |
| **+15¢** | 62937 | 46629 | 16308 (410) | 4 | $-23030.96 | -5.8% |
| **+20¢** | 55984 | 38813 | 17171 (509) | 4 | $-20791.72 | -5.9% |
| **+10¢ (15¢ stop)** | 122504 | 122138 | 366 (219) | 0 | $-43620.45 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-26 14:27 | +10 stop | ZEC | DOWN | 0.71 | 0.84 | 1.06 |
| 12-26 14:25 | +10 stop | ETH | DOWN | 0.61 | 0.74 | 0.99 |
| 12-26 14:25 | +20 | ETH | DOWN | 0.61 | 0.81 | 1.72 |
| 12-26 14:25 | +15 | ETH | DOWN | 0.61 | 0.76 | 1.20 |
| 12-26 14:25 | +10 | ETH | DOWN | 0.61 | 0.74 | 0.99 |
| 12-26 14:25 | +5 | ETH | DOWN | 0.61 | 0.68 | 0.37 |
| 12-26 14:24 | +10 stop | NEAR | UP | 0.63 | 0.80 | 1.41 |
| 12-26 14:24 | +5 | NEAR | UP | 0.63 | 0.70 | 0.38 |
| 12-26 14:23 | +10 stop | ZEC | DOWN | 0.54 | 0.66 | 0.86 |
| 12-26 14:22 | +10 stop | NEAR | DOWN | 0.48 | 0.31 | -2.03 |
| 12-26 14:22 | +10 | NEAR | DOWN | 0.48 | open |  |
| 12-26 14:22 | +5 | NEAR | DOWN | 0.48 | 0.54 | 0.24 |
| 12-26 14:22 | +10 stop | ETH | UP | 0.55 | 0.15 | -4.27 |
| 12-26 14:22 | +5 | NEAR | DOWN | 0.53 | 0.61 | 0.45 |
| 12-26 14:21 | +15 | HYPE | DOWN | 0.69 | 0.85 | 1.36 |
| 12-26 14:21 | +10 | HYPE | DOWN | 0.69 | 0.81 | 0.94 |
| 12-26 14:21 | +5 | HYPE | DOWN | 0.69 | 0.74 | 0.21 |
| 12-26 14:21 | +10 stop | DOGE | DOWN | 0.64 | 0.80 | 1.31 |
| 12-26 14:20 | +10 stop | SOL | DOWN | 0.62 | 0.73 | 0.79 |
| 12-26 14:19 | +10 stop | BTC | DOWN | 0.65 | 0.77 | 0.91 |
| 12-26 14:19 | +10 | BTC | DOWN | 0.65 | 0.77 | 0.91 |
| 12-26 14:19 | +10 stop | HYPE | DOWN | 0.70 | 0.81 | 0.84 |
| 12-26 14:19 | +5 | HYPE | DOWN | 0.70 | 0.76 | 0.32 |
| 12-26 14:18 | +10 stop | ETH | UP | 0.60 | 0.70 | 0.68 |
| 12-26 14:18 | +10 stop | HYPE | UP | 0.50 | 0.30 | -2.33 |
| 12-26 14:18 | +10 stop | XRP | DOWN | 0.70 | 0.86 | 1.36 |
| 12-26 14:18 | +10 stop | DOGE | DOWN | 0.54 | 0.65 | 0.76 |
| 12-26 14:18 | +5 | BTC | DOWN | 0.69 | 0.77 | 0.52 |
| 12-26 14:18 | +10 | XRP | DOWN | 0.70 | 0.86 | 1.36 |
| 12-26 14:17 | +10 stop | HYPE | DOWN | 0.60 | 0.45 | -1.85 |
| 12-26 14:17 | +20 | HYPE | DOWN | 0.60 | 0.81 | 1.82 |
| 12-26 14:17 | +15 | HYPE | DOWN | 0.60 | 0.76 | 1.30 |
| 12-26 14:17 | +10 | HYPE | DOWN | 0.60 | 0.70 | 0.68 |
| 12-26 14:17 | +5 | HYPE | DOWN | 0.60 | 0.69 | 0.58 |
| 12-26 14:17 | +5 | XRP | DOWN | 0.68 | 0.74 | 0.30 |
| 12-26 14:16 | +10 stop | DOGE | UP | 0.57 | 0.42 | -1.86 |
| 12-26 14:16 | +20 | DOGE | UP | 0.57 | open |  |
| 12-26 14:16 | +15 | DOGE | UP | 0.57 | open |  |
| 12-26 14:16 | +10 | DOGE | UP | 0.57 | open |  |
| 12-26 14:16 | +5 | DOGE | UP | 0.57 | open |  |

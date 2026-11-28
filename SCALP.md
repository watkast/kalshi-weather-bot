# Range-Scalp Bot

*Updated Sat Nov 28 18:57 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 74897 | 65365 | 9532 (171) | 4 | $-19979.22 | -4.2% |
| **+10¢** | 55795 | 44661 | 11134 (217) | 4 | $-18584.08 | -5.3% |
| **+15¢** | 46710 | 34719 | 11991 (275) | 5 | $-16634.93 | -5.7% |
| **+20¢** | 41555 | 28930 | 12625 (343) | 5 | $-15031.83 | -5.8% |
| **+10¢ (15¢ stop)** | 91152 | 90932 | 220 (136) | 2 | $-33660.55 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 11-28 18:56 | +10 stop | ETH | UP | 0.57 | open |  |
| 11-28 18:56 | +10 stop | BTC | UP | 0.57 | open |  |
| 11-28 18:56 | +15 | BTC | UP | 0.57 | open |  |
| 11-28 18:55 | +10 stop | ETH | UP | 0.56 | 0.71 | 1.17 |
| 11-28 18:55 | +10 stop | NEAR | DOWN | 0.62 | 0.36 | -2.94 |
| 11-28 18:55 | +10 stop | BNB | DOWN | 0.50 | 0.75 | 2.18 |
| 11-28 18:55 | +10 stop | BTC | DOWN | 0.62 | 0.43 | -2.25 |
| 11-28 18:55 | +10 | BTC | DOWN | 0.62 | open |  |
| 11-28 18:55 | +5 | BTC | DOWN | 0.62 | open |  |
| 11-28 18:54 | +10 stop | ZEC | DOWN | 0.65 | 0.45 | -2.34 |
| 11-28 18:54 | +10 stop | BTC | UP | 0.49 | 0.64 | 1.15 |
| 11-28 18:54 | +10 | BTC | UP | 0.50 | 0.64 | 1.05 |
| 11-28 18:54 | +5 | BTC | UP | 0.50 | 0.64 | 1.05 |
| 11-28 18:54 | +10 stop | DOGE | DOWN | 0.56 | 0.71 | 1.17 |
| 11-28 18:53 | +10 stop | ZEC | UP | 0.58 | 0.40 | -2.15 |
| 11-28 18:53 | +10 stop | ETH | UP | 0.68 | 0.46 | -2.54 |
| 11-28 18:53 | +15 | ETH | UP | 0.69 | open |  |
| 11-28 18:53 | +10 | ETH | UP | 0.69 | open |  |
| 11-28 18:53 | +5 | ETH | UP | 0.69 | open |  |
| 11-28 18:53 | +10 stop | NEAR | UP | 0.56 | 0.39 | -2.05 |
| 11-28 18:53 | +10 stop | BTC | UP | 0.58 | 0.71 | 0.97 |
| 11-28 18:53 | +15 | BTC | UP | 0.58 | 0.75 | 1.38 |
| 11-28 18:53 | +10 | BTC | UP | 0.58 | 0.71 | 0.97 |
| 11-28 18:53 | +5 | BTC | UP | 0.58 | 0.66 | 0.46 |
| 11-28 18:52 | +10 stop | NEAR | UP | 0.71 | 0.56 | -1.83 |
| 11-28 18:52 | +10 stop | DOGE | UP | 0.63 | 0.46 | -2.05 |
| 11-28 18:52 | +15 | DOGE | UP | 0.63 | open |  |
| 11-28 18:52 | +10 | DOGE | UP | 0.63 | open |  |
| 11-28 18:52 | +5 | DOGE | UP | 0.64 | open |  |
| 11-28 18:51 | +10 stop | HYPE | DOWN | 0.71 | 0.52 | -2.23 |
| 11-28 18:51 | +10 | HYPE | DOWN | 0.71 | 0.83 | 0.95 |
| 11-28 18:51 | +5 | HYPE | DOWN | 0.71 | 0.76 | 0.22 |
| 11-28 18:51 | +10 stop | ZEC | UP | 0.69 | 0.49 | -2.32 |
| 11-28 18:51 | +10 stop | NEAR | UP | 0.47 | 0.58 | 0.78 |
| 11-28 18:50 | +10 stop | ETH | UP | 0.64 | 0.74 | 0.69 |
| 11-28 18:50 | +10 | ETH | UP | 0.64 | 0.74 | 0.69 |
| 11-28 18:50 | +5 | ETH | UP | 0.64 | 0.74 | 0.69 |
| 11-28 18:50 | +10 stop | BTC | UP | 0.60 | 0.70 | 0.68 |
| 11-28 18:50 | +10 | BTC | UP | 0.60 | 0.70 | 0.68 |
| 11-28 18:50 | +5 | BTC | UP | 0.60 | 0.70 | 0.68 |

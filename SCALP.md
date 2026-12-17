# Range-Scalp Bot

*Updated Thu Dec 17 17:58 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 88660 | 77321 | 11339 (229) | 2 | $-23935.43 | -4.3% |
| **+10¢** | 65779 | 52525 | 13254 (284) | 2 | $-22498.95 | -5.4% |
| **+15¢** | 55063 | 40800 | 14263 (361) | 2 | $-20214.46 | -5.9% |
| **+20¢** | 49004 | 34005 | 14999 (442) | 3 | $-18200.32 | -5.9% |
| **+10¢ (15¢ stop)** | 107331 | 107027 | 304 (185) | 1 | $-39063.78 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-17 17:58 | +20 | ZEC | DOWN | 0.60 | open |  |
| 12-17 17:58 | +10 stop | ZEC | DOWN | 0.58 | open |  |
| 12-17 17:58 | +10 stop | XRP | UP | 0.32 | 0.64 | 2.87 |
| 12-17 17:58 | +20 | XRP | UP | 0.32 | 0.64 | 2.87 |
| 12-17 17:58 | +15 | XRP | UP | 0.33 | 0.64 | 2.77 |
| 12-17 17:58 | +10 | XRP | UP | 0.37 | 0.64 | 2.36 |
| 12-17 17:58 | +5 | XRP | UP | 0.37 | 0.64 | 2.36 |
| 12-17 17:57 | +5 | DOGE | UP | 0.66 | 0.74 | 0.50 |
| 12-17 17:57 | +5 | DOGE | UP | 0.54 | 0.61 | 0.35 |
| 12-17 17:55 | +10 stop | ZEC | UP | 0.70 | 0.50 | -2.33 |
| 12-17 17:55 | +15 | ZEC | UP | 0.70 | open |  |
| 12-17 17:55 | +10 | ZEC | UP | 0.70 | open |  |
| 12-17 17:55 | +5 | ZEC | UP | 0.70 | open |  |
| 12-17 17:55 | +5 | XRP | UP | 0.60 | 0.68 | 0.43 |
| 12-17 17:55 | +5 | HYPE | UP | 0.38 | 0.56 | 1.45 |
| 12-17 17:54 | +10 | XRP | UP | 0.67 | 0.81 | 1.14 |
| 12-17 17:54 | +5 | XRP | UP | 0.66 | 0.72 | 0.29 |
| 12-17 17:54 | +10 stop | DOGE | UP | 0.55 | 0.74 | 1.59 |
| 12-17 17:54 | +10 stop | XRP | UP | 0.70 | 0.81 | 0.84 |
| 12-17 17:54 | +10 stop | ZEC | DOWN | 0.39 | 0.56 | 1.35 |
| 12-17 17:54 | +20 | ZEC | DOWN | 0.39 | 0.63 | 2.06 |
| 12-17 17:54 | +15 | ZEC | DOWN | 0.40 | 0.56 | 1.25 |
| 12-17 17:54 | +10 | ZEC | DOWN | 0.41 | 0.56 | 1.15 |
| 12-17 17:54 | +5 | ZEC | DOWN | 0.43 | 0.56 | 0.94 |
| 12-17 17:52 | +10 stop | HYPE | DOWN | 0.48 | 0.72 | 2.07 |
| 12-17 17:52 | +20 | HYPE | DOWN | 0.49 | 0.72 | 1.97 |
| 12-17 17:52 | +15 | HYPE | DOWN | 0.49 | 0.72 | 1.97 |
| 12-17 17:52 | +10 | HYPE | DOWN | 0.49 | 0.72 | 1.97 |
| 12-17 17:52 | +5 | HYPE | DOWN | 0.48 | 0.54 | 0.24 |
| 12-17 17:52 | +10 stop | SOL | UP | 0.57 | 0.73 | 1.28 |
| 12-17 17:52 | +10 stop | BTC | UP | 0.46 | 0.56 | 0.64 |
| 12-17 17:51 | +10 stop | XRP | DOWN | 0.58 | 0.42 | -1.96 |
| 12-17 17:51 | +10 stop | DOGE | DOWN | 0.68 | 0.43 | -2.84 |
| 12-17 17:51 | +10 stop | BNB | DOWN | 0.56 | 0.36 | -2.35 |
| 12-17 17:49 | +5 | BNB | UP | 0.54 | 0.63 | 0.55 |
| 12-17 17:48 | +5 | XRP | UP | 0.66 | 0.71 | 0.19 |
| 12-17 17:48 | +10 stop | ETH | UP | 0.60 | 0.75 | 1.19 |
| 12-17 17:48 | +10 stop | BTC | UP | 0.67 | 0.50 | -2.04 |
| 12-17 17:48 | +10 | BTC | UP | 0.68 | 0.82 | 1.13 |
| 12-17 17:48 | +5 | BTC | UP | 0.68 | 0.76 | 0.51 |

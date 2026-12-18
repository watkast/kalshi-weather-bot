# Range-Scalp Bot

*Updated Fri Dec 18 09:44 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 89766 | 78284 | 11482 (230) | 4 | $-24261.19 | -4.3% |
| **+10¢** | 66588 | 53166 | 13422 (286) | 4 | $-22807.55 | -5.5% |
| **+15¢** | 55744 | 41306 | 14438 (363) | 5 | $-20464.48 | -5.9% |
| **+20¢** | 49601 | 34421 | 15180 (446) | 5 | $-18392.22 | -5.9% |
| **+10¢ (15¢ stop)** | 108626 | 108321 | 305 (185) | 0 | $-39477.74 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-18 09:43 | +5 | ZEC | UP | 0.61 | open |  |
| 12-18 09:42 | +5 | ZEC | UP | 0.63 | 0.68 | 0.17 |
| 12-18 09:41 | +10 stop | ZEC | UP | 0.60 | 0.20 | -4.29 |
| 12-18 09:41 | +10 | ZEC | UP | 0.60 | open |  |
| 12-18 09:41 | +5 | ZEC | UP | 0.60 | 0.69 | 0.58 |
| 12-18 09:40 | +10 stop | XRP | UP | 0.62 | 0.42 | -2.35 |
| 12-18 09:40 | +10 stop | ZEC | UP | 0.60 | 0.72 | 0.88 |
| 12-18 09:40 | +20 | ZEC | UP | 0.60 | open |  |
| 12-18 09:40 | +15 | ZEC | UP | 0.60 | open |  |
| 12-18 09:40 | +10 | ZEC | UP | 0.60 | 0.72 | 0.88 |
| 12-18 09:40 | +5 | ZEC | UP | 0.60 | 0.67 | 0.37 |
| 12-18 09:40 | +10 stop | SOL | DOWN | 0.70 | 0.83 | 1.05 |
| 12-18 09:40 | +10 | SOL | DOWN | 0.70 | 0.83 | 1.05 |
| 12-18 09:40 | +5 | SOL | DOWN | 0.70 | 0.78 | 0.52 |
| 12-18 09:39 | +10 stop | ETH | DOWN | 0.57 | 0.68 | 0.76 |
| 12-18 09:39 | +10 stop | BTC | DOWN | 0.69 | 0.84 | 1.25 |
| 12-18 09:39 | +10 stop | XRP | UP | 0.69 | 0.51 | -2.13 |
| 12-18 09:39 | +10 | XRP | UP | 0.69 | open |  |
| 12-18 09:39 | +5 | XRP | UP | 0.69 | open |  |
| 12-18 09:38 | +10 stop | ETH | UP | 0.70 | 0.52 | -2.13 |
| 12-18 09:36 | +10 stop | ZEC | UP | 0.68 | 0.78 | 0.71 |
| 12-18 09:36 | +15 | ZEC | UP | 0.68 | 0.83 | 1.24 |
| 12-18 09:36 | +10 | ZEC | UP | 0.68 | 0.78 | 0.71 |
| 12-18 09:36 | +5 | ZEC | UP | 0.68 | 0.73 | 0.20 |
| 12-18 09:36 | +5 | BTC | UP | 0.66 | open |  |
| 12-18 09:35 | +5 | BTC | UP | 0.62 | 0.67 | 0.17 |
| 12-18 09:35 | +5 | ZEC | UP | 0.68 | 0.75 | 0.40 |
| 12-18 09:34 | +5 | SOL | UP | 0.69 | 0.78 | 0.63 |
| 12-18 09:34 | +10 stop | HYPE | UP | 0.65 | 0.75 | 0.70 |
| 12-18 09:33 | +5 | NEAR | UP | 0.70 | 0.90 | 1.82 |
| 12-18 09:33 | +10 stop | ZEC | UP | 0.58 | 0.75 | 1.39 |
| 12-18 09:33 | +20 | ZEC | UP | 0.58 | 0.78 | 1.70 |
| 12-18 09:33 | +15 | ZEC | UP | 0.58 | 0.75 | 1.41 |
| 12-18 09:33 | +10 | ZEC | UP | 0.58 | 0.75 | 1.42 |
| 12-18 09:33 | +5 | ZEC | UP | 0.58 | 0.64 | 0.29 |
| 12-18 09:32 | +10 stop | XRP | UP | 0.67 | 0.79 | 0.91 |
| 12-18 09:32 | +20 | XRP | UP | 0.67 | open |  |
| 12-18 09:32 | +15 | XRP | UP | 0.68 | open |  |
| 12-18 09:32 | +10 | XRP | UP | 0.68 | 0.79 | 0.82 |
| 12-18 09:32 | +5 | XRP | UP | 0.68 | 0.75 | 0.40 |

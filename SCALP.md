# Range-Scalp Bot

*Updated Thu Dec 31 20:00 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 108556 | 94718 | 13838 (284) | 5 | $-29090.33 | -4.3% |
| **+10¢** | 80240 | 64013 | 16227 (355) | 6 | $-27744.87 | -5.5% |
| **+15¢** | 67087 | 49643 | 17444 (447) | 7 | $-24914.45 | -5.9% |
| **+20¢** | 59690 | 41348 | 18342 (550) | 6 | $-22362.08 | -6.0% |
| **+10¢ (15¢ stop)** | 130475 | 130085 | 390 (235) | 0 | $-46113.39 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-31 19:59 | +10 stop | ZEC | UP | 0.38 | 0.61 | 1.96 |
| 12-31 19:58 | +5 | BTC | DOWN | 0.46 | open |  |
| 12-31 19:58 | +10 stop | BTC | DOWN | 0.68 | 0.23 | -4.79 |
| 12-31 19:57 | +10 stop | XRP | DOWN | 0.70 | 0.41 | -3.22 |
| 12-31 19:57 | +20 | XRP | DOWN | 0.67 | open |  |
| 12-31 19:57 | +15 | XRP | DOWN | 0.67 | open |  |
| 12-31 19:57 | +10 | XRP | DOWN | 0.67 | open |  |
| 12-31 19:57 | +5 | XRP | DOWN | 0.66 | open |  |
| 12-31 19:57 | +10 stop | HYPE | UP | 0.69 | 0.36 | -3.61 |
| 12-31 19:57 | +10 | HYPE | UP | 0.68 | 0.82 | 1.17 |
| 12-31 19:57 | +5 | HYPE | UP | 0.70 | 0.76 | 0.32 |
| 12-31 19:55 | +10 stop | ZEC | DOWN | 0.52 | 0.34 | -2.14 |
| 12-31 19:55 | +5 | DOGE | UP | 0.66 | 0.76 | 0.71 |
| 12-31 19:55 | +10 stop | BTC | UP | 0.65 | 0.80 | 1.22 |
| 12-31 19:55 | +10 stop | HYPE | UP | 0.62 | 0.72 | 0.68 |
| 12-31 19:55 | +10 stop | DOGE | UP | 0.61 | 0.76 | 1.22 |
| 12-31 19:55 | +5 | DOGE | UP | 0.60 | 0.67 | 0.37 |
| 12-31 19:55 | +20 | HYPE | UP | 0.60 | 0.82 | 1.92 |
| 12-31 19:54 | +10 stop | HYPE | DOWN | 0.67 | 0.33 | -3.72 |
| 12-31 19:54 | +15 | HYPE | DOWN | 0.67 | open |  |
| 12-31 19:53 | +5 | HYPE | UP | 0.64 | 0.69 | 0.18 |
| 12-31 19:53 | +5 | DOGE | UP | 0.51 | 0.58 | 0.34 |
| 12-31 19:53 | +10 stop | ZEC | DOWN | 0.68 | 0.52 | -1.94 |
| 12-31 19:53 | +10 | ZEC | DOWN | 0.68 | 0.94 | 2.43 |
| 12-31 19:53 | +5 | ZEC | DOWN | 0.68 | 0.94 | 2.43 |
| 12-31 19:52 | +10 stop | ETH | UP | 0.64 | 0.76 | 0.93 |
| 12-31 19:52 | +10 stop | DOGE | UP | 0.69 | 0.51 | -2.13 |
| 12-31 19:52 | +10 stop | HYPE | UP | 0.67 | 0.41 | -2.93 |
| 12-31 19:52 | +10 | HYPE | UP | 0.67 | 0.77 | 0.71 |
| 12-31 19:52 | +5 | HYPE | UP | 0.67 | 0.72 | 0.19 |
| 12-31 19:51 | +5 | DOGE | UP | 0.71 | 0.77 | 0.35 |
| 12-31 19:51 | +10 stop | HYPE | DOWN | 0.42 | 0.54 | 0.84 |
| 12-31 19:51 | +20 | HYPE | DOWN | 0.42 | 0.63 | 1.75 |
| 12-31 19:51 | +15 | HYPE | DOWN | 0.42 | 0.58 | 1.24 |
| 12-31 19:51 | +10 | HYPE | DOWN | 0.42 | 0.54 | 0.84 |
| 12-31 19:51 | +5 | HYPE | DOWN | 0.42 | 0.54 | 0.84 |
| 12-31 19:51 | +10 stop | ZEC | DOWN | 0.58 | 0.71 | 0.97 |
| 12-31 19:51 | +10 | BTC | DOWN | 0.60 | open |  |
| 12-31 19:50 | +10 stop | ETH | DOWN | 0.71 | 0.45 | -2.93 |
| 12-31 19:50 | +10 | ETH | DOWN | 0.71 | open |  |

# Range-Scalp Bot

*Updated Fri Jan 01 00:41 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 108912 | 95014 | 13898 (289) | 2 | $-29237.74 | -4.3% |
| **+10¢** | 80501 | 64206 | 16295 (361) | 2 | $-27898.19 | -5.5% |
| **+15¢** | 67303 | 49782 | 17521 (456) | 2 | $-25078.12 | -5.9% |
| **+20¢** | 59880 | 41461 | 18419 (559) | 2 | $-22507.45 | -6.0% |
| **+10¢ (15¢ stop)** | 130915 | 130519 | 396 (239) | 1 | $-46283.84 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 01-01 00:40 | +10 stop | BTC | DOWN | 0.67 | 0.78 | 0.81 |
| 01-01 00:40 | +10 stop | HYPE | UP | 0.57 | open |  |
| 01-01 00:40 | +20 | HYPE | UP | 0.57 | open |  |
| 01-01 00:40 | +15 | HYPE | UP | 0.57 | open |  |
| 01-01 00:40 | +10 | HYPE | UP | 0.57 | open |  |
| 01-01 00:40 | +5 | HYPE | UP | 0.57 | open |  |
| 01-01 00:38 | +10 stop | BTC | DOWN | 0.70 | 0.55 | -1.83 |
| 01-01 00:38 | +10 stop | DOGE | DOWN | 0.70 | 0.80 | 0.73 |
| 01-01 00:38 | +10 | DOGE | DOWN | 0.70 | 0.80 | 0.73 |
| 01-01 00:38 | +5 | HYPE | DOWN | 0.65 | 0.83 | 1.54 |
| 01-01 00:38 | +5 | DOGE | DOWN | 0.67 | 0.72 | 0.19 |
| 01-01 00:37 | +10 stop | XRP | DOWN | 0.66 | 0.77 | 0.81 |
| 01-01 00:37 | +10 stop | DOGE | DOWN | 0.48 | 0.61 | 0.95 |
| 01-01 00:37 | +10 | DOGE | DOWN | 0.48 | 0.61 | 0.95 |
| 01-01 00:37 | +10 stop | BNB | DOWN | 0.62 | 0.73 | 0.79 |
| 01-01 00:37 | +10 stop | ETH | DOWN | 0.64 | 0.74 | 0.69 |
| 01-01 00:36 | +5 | DOGE | DOWN | 0.56 | 0.64 | 0.45 |
| 01-01 00:36 | +5 | SOL | DOWN | 0.61 | 0.74 | 0.99 |
| 01-01 00:36 | +10 stop | ETH | UP | 0.68 | 0.50 | -2.14 |
| 01-01 00:36 | +10 stop | ZEC | DOWN | 0.54 | 0.64 | 0.65 |
| 01-01 00:36 | +20 | ZEC | DOWN | 0.55 | 0.80 | 2.20 |
| 01-01 00:36 | +15 | ZEC | DOWN | 0.55 | 0.71 | 1.27 |
| 01-01 00:36 | +10 | ZEC | DOWN | 0.56 | 0.71 | 1.17 |
| 01-01 00:36 | +5 | ZEC | DOWN | 0.56 | 0.61 | 0.17 |
| 01-01 00:35 | +5 | BTC | UP | 0.58 | open |  |
| 01-01 00:35 | +10 stop | XRP | UP | 0.55 | 0.37 | -2.15 |
| 01-01 00:35 | +10 stop | DOGE | DOWN | 0.53 | 0.64 | 0.75 |
| 01-01 00:35 | +10 | DOGE | DOWN | 0.53 | 0.64 | 0.75 |
| 01-01 00:35 | +5 | DOGE | DOWN | 0.53 | 0.60 | 0.35 |
| 01-01 00:35 | +10 stop | SOL | DOWN | 0.57 | 0.74 | 1.38 |
| 01-01 00:35 | +10 | SOL | DOWN | 0.57 | 0.74 | 1.38 |
| 01-01 00:35 | +5 | SOL | DOWN | 0.57 | 0.63 | 0.25 |
| 01-01 00:34 | +5 | HYPE | DOWN | 0.56 | 0.65 | 0.56 |
| 01-01 00:33 | +10 stop | XRP | DOWN | 0.70 | 0.54 | -1.93 |
| 01-01 00:33 | +10 | XRP | DOWN | 0.70 | 0.81 | 0.84 |
| 01-01 00:33 | +5 | XRP | DOWN | 0.70 | 0.77 | 0.42 |
| 01-01 00:33 | +10 stop | BNB | DOWN | 0.67 | 0.50 | -2.04 |
| 01-01 00:33 | +20 | BNB | DOWN | 0.67 | 0.91 | 2.18 |
| 01-01 00:33 | +15 | BNB | DOWN | 0.67 | 0.85 | 1.55 |
| 01-01 00:33 | +10 | BNB | DOWN | 0.67 | 0.77 | 0.71 |

# Range-Scalp Bot

*Updated Tue Dec 08 20:01 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 82589 | 72017 | 10572 (197) | 2 | $-22505.46 | -4.3% |
| **+10¢** | 61368 | 48989 | 12379 (245) | 4 | $-21359.54 | -5.5% |
| **+15¢** | 51392 | 38071 | 13321 (310) | 4 | $-19275.95 | -6.0% |
| **+20¢** | 45752 | 31737 | 14015 (385) | 4 | $-17465.88 | -6.1% |
| **+10¢ (15¢ stop)** | 100293 | 100030 | 263 (157) | 4 | $-37072.98 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-08 20:01 | +10 stop | ETH | UP | 0.55 | open |  |
| 12-08 20:01 | +20 | ETH | UP | 0.55 | open |  |
| 12-08 20:01 | +15 | ETH | UP | 0.54 | open |  |
| 12-08 20:01 | +10 | ETH | UP | 0.54 | open |  |
| 12-08 20:01 | +5 | ETH | UP | 0.53 | open |  |
| 12-08 20:01 | +10 stop | NEAR | DOWN | 0.53 | open |  |
| 12-08 20:01 | +20 | NEAR | DOWN | 0.53 | open |  |
| 12-08 20:01 | +15 | NEAR | DOWN | 0.53 | open |  |
| 12-08 20:01 | +10 | NEAR | DOWN | 0.53 | open |  |
| 12-08 20:01 | +5 | NEAR | DOWN | 0.53 | 0.58 | 0.14 |
| 12-08 20:01 | +10 stop | BTC | UP | 0.54 | open |  |
| 12-08 20:01 | +20 | BTC | UP | 0.54 | open |  |
| 12-08 20:01 | +15 | BTC | UP | 0.54 | open |  |
| 12-08 20:01 | +10 | BTC | UP | 0.54 | open |  |
| 12-08 20:01 | +5 | BTC | UP | 0.54 | 0.62 | 0.45 |
| 12-08 20:01 | +10 stop | SOL | DOWN | 0.59 | open |  |
| 12-08 20:01 | +20 | SOL | DOWN | 0.59 | open |  |
| 12-08 20:01 | +15 | SOL | DOWN | 0.59 | open |  |
| 12-08 20:01 | +10 | SOL | DOWN | 0.59 | open |  |
| 12-08 20:01 | +5 | SOL | DOWN | 0.59 | open |  |
| 12-08 19:53 | +5 | BTC | DOWN | 0.64 | 0.70 | 0.28 |
| 12-08 19:53 | +10 stop | BTC | DOWN | 0.71 | 0.83 | 0.95 |
| 12-08 19:53 | +15 | BTC | DOWN | 0.71 | 0.87 | 1.37 |
| 12-08 19:53 | +10 | BTC | DOWN | 0.71 | 0.83 | 0.95 |
| 12-08 19:50 | +10 stop | HYPE | DOWN | 0.62 | 0.79 | 1.41 |
| 12-08 19:50 | +20 | HYPE | DOWN | 0.62 | 0.82 | 1.72 |
| 12-08 19:50 | +15 | HYPE | DOWN | 0.62 | 0.79 | 1.41 |
| 12-08 19:50 | +10 | HYPE | DOWN | 0.61 | 0.79 | 1.51 |
| 12-08 19:50 | +5 | HYPE | DOWN | 0.60 | 0.67 | 0.37 |
| 12-08 19:49 | +5 | ZEC | DOWN | 0.69 | 0.80 | 0.83 |
| 12-08 19:48 | +5 | BTC | DOWN | 0.66 | 0.76 | 0.71 |
| 12-08 19:48 | +10 stop | ETH | DOWN | 0.71 | 0.83 | 0.95 |
| 12-08 19:48 | +10 | ETH | DOWN | 0.71 | 0.83 | 0.95 |
| 12-08 19:48 | +10 stop | ZEC | DOWN | 0.62 | 0.80 | 1.52 |
| 12-08 19:48 | +20 | ZEC | DOWN | 0.62 | 0.85 | 2.05 |
| 12-08 19:48 | +15 | ZEC | DOWN | 0.61 | 0.80 | 1.61 |
| 12-08 19:48 | +10 | ZEC | DOWN | 0.61 | 0.80 | 1.61 |
| 12-08 19:48 | +5 | ZEC | DOWN | 0.61 | 0.66 | 0.17 |
| 12-08 19:47 | +5 | ETH | DOWN | 0.68 | 0.73 | 0.20 |
| 12-08 19:47 | +5 | BTC | DOWN | 0.64 | 0.69 | 0.18 |

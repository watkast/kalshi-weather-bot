# Range-Scalp Bot

*Updated Fri Jan 01 05:08 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 109225 | 95277 | 13948 (291) | 6 | $-29386.73 | -4.3% |
| **+10¢** | 80739 | 64392 | 16347 (362) | 7 | $-28018.06 | -5.5% |
| **+15¢** | 67495 | 49916 | 17579 (457) | 7 | $-25222.78 | -6.0% |
| **+20¢** | 60056 | 41579 | 18477 (560) | 7 | $-22618.81 | -6.0% |
| **+10¢ (15¢ stop)** | 131309 | 130913 | 396 (239) | 3 | $-46413.10 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 01-01 05:06 | +10 stop | BTC | UP | 0.68 | open |  |
| 01-01 05:06 | +10 stop | HYPE | UP | 0.56 | open |  |
| 01-01 05:06 | +10 stop | ZEC | UP | 0.65 | open |  |
| 01-01 05:05 | +10 stop | DOGE | UP | 0.71 | 0.81 | 0.74 |
| 01-01 05:05 | +10 stop | NEAR | UP | 0.59 | 0.70 | 0.78 |
| 01-01 05:05 | +10 stop | HYPE | DOWN | 0.59 | 0.28 | -3.42 |
| 01-01 05:04 | +10 stop | ZEC | UP | 0.53 | 0.66 | 0.97 |
| 01-01 05:04 | +5 | XRP | UP | 0.62 | 0.74 | 0.89 |
| 01-01 05:03 | +10 | SOL | DOWN | 0.53 | open |  |
| 01-01 05:03 | +10 stop | BTC | DOWN | 0.62 | 0.40 | -2.54 |
| 01-01 05:03 | +20 | BTC | DOWN | 0.62 | open |  |
| 01-01 05:03 | +15 | BTC | DOWN | 0.63 | open |  |
| 01-01 05:03 | +10 | BTC | DOWN | 0.63 | open |  |
| 01-01 05:03 | +5 | BTC | DOWN | 0.64 | open |  |
| 01-01 05:03 | +5 | SOL | DOWN | 0.62 | open |  |
| 01-01 05:02 | +10 stop | ETH | UP | 0.55 | 0.71 | 1.27 |
| 01-01 05:02 | +20 | ETH | UP | 0.55 | 0.76 | 1.79 |
| 01-01 05:02 | +15 | ETH | UP | 0.55 | 0.71 | 1.27 |
| 01-01 05:02 | +10 | ETH | UP | 0.55 | 0.71 | 1.27 |
| 01-01 05:02 | +5 | ETH | UP | 0.55 | 0.60 | 0.15 |
| 01-01 05:01 | +10 stop | DOGE | DOWN | 0.65 | 0.46 | -2.24 |
| 01-01 05:01 | +20 | DOGE | DOWN | 0.65 | open |  |
| 01-01 05:01 | +15 | DOGE | DOWN | 0.64 | open |  |
| 01-01 05:01 | +10 | DOGE | DOWN | 0.64 | open |  |
| 01-01 05:01 | +5 | DOGE | DOWN | 0.64 | open |  |
| 01-01 05:01 | +10 stop | NEAR | DOWN | 0.64 | 0.47 | -2.05 |
| 01-01 05:01 | +20 | NEAR | DOWN | 0.64 | open |  |
| 01-01 05:01 | +15 | NEAR | DOWN | 0.64 | open |  |
| 01-01 05:01 | +10 | NEAR | DOWN | 0.64 | open |  |
| 01-01 05:01 | +5 | NEAR | DOWN | 0.64 | open |  |
| 01-01 05:01 | +10 stop | SOL | DOWN | 0.54 | 0.38 | -1.95 |
| 01-01 05:01 | +20 | SOL | DOWN | 0.54 | open |  |
| 01-01 05:01 | +15 | SOL | DOWN | 0.52 | open |  |
| 01-01 05:01 | +10 | SOL | DOWN | 0.52 | 0.62 | 0.65 |
| 01-01 05:01 | +5 | SOL | DOWN | 0.50 | 0.59 | 0.55 |
| 01-01 05:01 | +10 stop | XRP | DOWN | 0.48 | 0.25 | -2.62 |
| 01-01 05:01 | +20 | XRP | DOWN | 0.48 | open |  |
| 01-01 05:01 | +15 | XRP | DOWN | 0.48 | open |  |
| 01-01 05:01 | +10 | XRP | DOWN | 0.48 | open |  |
| 01-01 05:01 | +5 | XRP | DOWN | 0.48 | 0.57 | 0.54 |

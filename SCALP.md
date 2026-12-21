# Range-Scalp Bot

*Updated Mon Dec 21 23:30 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 95286 | 83123 | 12163 (250) | 2 | $-25525.72 | -4.3% |
| **+10¢** | 70580 | 56354 | 14226 (306) | 2 | $-24124.91 | -5.4% |
| **+15¢** | 59064 | 43762 | 15302 (390) | 2 | $-21594.97 | -5.8% |
| **+20¢** | 52526 | 36434 | 16092 (480) | 2 | $-19433.11 | -5.9% |
| **+10¢ (15¢ stop)** | 115063 | 114732 | 331 (199) | 0 | $-41579.87 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-21 23:27 | +10 stop | SOL | DOWN | 0.66 | 0.81 | 1.23 |
| 12-21 23:27 | +20 | SOL | DOWN | 0.66 | 0.95 | 2.68 |
| 12-21 23:27 | +15 | SOL | DOWN | 0.66 | 0.81 | 1.23 |
| 12-21 23:27 | +10 | SOL | DOWN | 0.66 | 0.81 | 1.23 |
| 12-21 23:27 | +5 | SOL | DOWN | 0.65 | 0.81 | 1.33 |
| 12-21 23:27 | +10 stop | DOGE | DOWN | 0.70 | 0.83 | 1.05 |
| 12-21 23:27 | +20 | DOGE | DOWN | 0.70 | 0.93 | 2.12 |
| 12-21 23:27 | +15 | DOGE | DOWN | 0.70 | 0.85 | 1.26 |
| 12-21 23:27 | +10 | DOGE | DOWN | 0.71 | 0.83 | 0.95 |
| 12-21 23:27 | +5 | DOGE | DOWN | 0.71 | 0.83 | 0.95 |
| 12-21 23:26 | +10 stop | ZEC | UP | 0.65 | 0.41 | -2.73 |
| 12-21 23:26 | +20 | ZEC | UP | 0.66 | open |  |
| 12-21 23:26 | +15 | ZEC | UP | 0.66 | open |  |
| 12-21 23:26 | +10 | ZEC | UP | 0.66 | open |  |
| 12-21 23:26 | +5 | ZEC | UP | 0.67 | open |  |
| 12-21 23:25 | +10 stop | BTC | UP | 0.56 | 0.35 | -2.44 |
| 12-21 23:25 | +15 | BTC | UP | 0.58 | open |  |
| 12-21 23:25 | +10 | BTC | UP | 0.58 | open |  |
| 12-21 23:25 | +5 | BTC | UP | 0.58 | open |  |
| 12-21 23:25 | +10 stop | XRP | DOWN | 0.66 | 0.84 | 1.54 |
| 12-21 23:21 | +10 stop | SOL | UP | 0.69 | 0.85 | 1.36 |
| 12-21 23:21 | +20 | SOL | UP | 0.69 | 0.89 | 1.78 |
| 12-21 23:21 | +15 | SOL | UP | 0.69 | 0.85 | 1.36 |
| 12-21 23:21 | +10 | SOL | UP | 0.69 | 0.85 | 1.36 |
| 12-21 23:21 | +5 | SOL | UP | 0.69 | 0.75 | 0.31 |
| 12-21 23:21 | +5 | HYPE | UP | 0.71 | 0.76 | 0.22 |
| 12-21 23:20 | +10 stop | BTC | UP | 0.68 | 0.84 | 1.34 |
| 12-21 23:20 | +20 | BTC | UP | 0.68 | open |  |
| 12-21 23:20 | +15 | BTC | UP | 0.68 | 0.84 | 1.34 |
| 12-21 23:20 | +10 | BTC | UP | 0.68 | 0.84 | 1.34 |
| 12-21 23:20 | +5 | BTC | UP | 0.68 | 0.73 | 0.20 |
| 12-21 23:20 | +10 stop | XRP | DOWN | 0.56 | 0.40 | -1.95 |
| 12-21 23:20 | +20 | XRP | DOWN | 0.56 | 0.84 | 2.52 |
| 12-21 23:20 | +15 | XRP | DOWN | 0.56 | 0.84 | 2.52 |
| 12-21 23:20 | +10 | XRP | DOWN | 0.56 | 0.68 | 0.86 |
| 12-21 23:20 | +5 | XRP | DOWN | 0.57 | 0.65 | 0.47 |
| 12-21 21:49 | +5 | BNB | UP | 0.71 | yes | 2.75 |
| 12-21 21:48 | +10 stop | XRP | UP | 0.63 | 0.74 | 0.79 |
| 12-21 21:48 | +20 | XRP | UP | 0.63 | yes | 3.53 |
| 12-21 21:48 | +15 | XRP | UP | 0.63 | yes | 3.53 |

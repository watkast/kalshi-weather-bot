# Range-Scalp Bot

*Updated Fri Jan 01 09:06 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 109340 | 95378 | 13962 (291) | 3 | $-29413.91 | -4.3% |
| **+10¢** | 80824 | 64459 | 16365 (362) | 3 | $-28054.63 | -5.5% |
| **+15¢** | 67567 | 49969 | 17598 (457) | 4 | $-25251.39 | -6.0% |
| **+20¢** | 60122 | 41625 | 18497 (560) | 4 | $-22640.72 | -6.0% |
| **+10¢ (15¢ stop)** | 131452 | 131056 | 396 (239) | 0 | $-46442.18 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 01-01 09:05 | +10 stop | DOGE | UP | 0.63 | 0.76 | 1.00 |
| 01-01 09:04 | +10 stop | ZEC | UP | 0.64 | 0.82 | 1.52 |
| 01-01 09:03 | +5 | BTC | UP | 0.64 | 0.82 | 1.52 |
| 01-01 09:03 | +5 | ETH | UP | 0.70 | 0.87 | 1.47 |
| 01-01 09:03 | +10 stop | SOL | UP | 0.56 | 0.77 | 1.79 |
| 01-01 09:03 | +20 | SOL | UP | 0.56 | 0.77 | 1.79 |
| 01-01 09:03 | +15 | SOL | UP | 0.56 | 0.77 | 1.79 |
| 01-01 09:03 | +10 | SOL | UP | 0.56 | 0.77 | 1.79 |
| 01-01 09:03 | +5 | SOL | UP | 0.56 | 0.64 | 0.45 |
| 01-01 09:01 | +10 stop | BTC | UP | 0.56 | 0.66 | 0.66 |
| 01-01 09:01 | +20 | BTC | UP | 0.56 | 0.82 | 2.31 |
| 01-01 09:01 | +15 | BTC | UP | 0.56 | 0.82 | 2.31 |
| 01-01 09:01 | +10 | BTC | UP | 0.56 | 0.66 | 0.66 |
| 01-01 09:01 | +5 | BTC | UP | 0.56 | 0.62 | 0.25 |
| 01-01 09:01 | +10 stop | ETH | UP | 0.60 | 0.74 | 1.09 |
| 01-01 09:01 | +20 | ETH | UP | 0.60 | 0.87 | 2.45 |
| 01-01 09:01 | +15 | ETH | UP | 0.60 | 0.87 | 2.45 |
| 01-01 09:01 | +10 | ETH | UP | 0.60 | 0.74 | 1.09 |
| 01-01 09:01 | +5 | ETH | UP | 0.60 | 0.66 | 0.27 |
| 01-01 09:01 | +10 stop | HYPE | DOWN | 0.55 | 0.37 | -2.15 |
| 01-01 09:01 | +20 | HYPE | DOWN | 0.55 | open |  |
| 01-01 09:01 | +15 | HYPE | DOWN | 0.55 | open |  |
| 01-01 09:01 | +10 | HYPE | DOWN | 0.55 | open |  |
| 01-01 09:01 | +5 | HYPE | DOWN | 0.55 | open |  |
| 01-01 09:01 | +10 stop | ZEC | DOWN | 0.66 | 0.41 | -2.83 |
| 01-01 09:01 | +20 | ZEC | DOWN | 0.66 | open |  |
| 01-01 09:01 | +15 | ZEC | DOWN | 0.66 | open |  |
| 01-01 09:01 | +10 | ZEC | DOWN | 0.66 | open |  |
| 01-01 09:01 | +5 | ZEC | DOWN | 0.66 | open |  |
| 01-01 09:01 | +10 stop | BNB | UP | 0.68 | 0.83 | 1.24 |
| 01-01 09:01 | +20 | BNB | UP | 0.68 | 0.89 | 1.87 |
| 01-01 09:01 | +15 | BNB | UP | 0.68 | 0.83 | 1.24 |
| 01-01 09:01 | +10 | BNB | UP | 0.68 | 0.83 | 1.24 |
| 01-01 09:01 | +5 | BNB | UP | 0.68 | 0.83 | 1.24 |
| 01-01 09:01 | +10 stop | DOGE | DOWN | 0.56 | 0.31 | -2.83 |
| 01-01 09:01 | +20 | DOGE | DOWN | 0.56 | open |  |
| 01-01 09:01 | +15 | DOGE | DOWN | 0.58 | open |  |
| 01-01 09:01 | +10 | DOGE | DOWN | 0.58 | open |  |
| 01-01 09:01 | +5 | DOGE | DOWN | 0.58 | open |  |
| 01-01 09:01 | +10 stop | NEAR | DOWN | 0.64 | 0.74 | 0.69 |

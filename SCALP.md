# Range-Scalp Bot

*Updated Sat Dec 19 19:05 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 91984 | 80232 | 11752 (237) | 1 | $-24764.75 | -4.3% |
| **+10¢** | 68201 | 54452 | 13749 (294) | 2 | $-23355.69 | -5.4% |
| **+15¢** | 57093 | 42295 | 14798 (375) | 4 | $-20995.10 | -5.9% |
| **+20¢** | 50799 | 35240 | 15559 (459) | 4 | $-18893.81 | -5.9% |
| **+10¢ (15¢ stop)** | 111225 | 110906 | 319 (192) | 1 | $-40324.50 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-19 19:03 | +10 stop | HYPE | UP | 0.65 | 0.75 | 0.70 |
| 12-19 19:02 | +10 stop | ZEC | UP | 0.66 | open |  |
| 12-19 19:02 | +20 | ZEC | UP | 0.66 | open |  |
| 12-19 19:02 | +15 | ZEC | UP | 0.66 | open |  |
| 12-19 19:02 | +10 | ZEC | UP | 0.65 | open |  |
| 12-19 19:02 | +5 | ZEC | UP | 0.65 | 0.74 | 0.60 |
| 12-19 19:02 | +10 stop | HYPE | UP | 0.54 | 0.64 | 0.65 |
| 12-19 19:02 | +10 stop | NEAR | UP | 0.63 | 0.77 | 1.08 |
| 12-19 19:02 | +20 | NEAR | UP | 0.63 | open |  |
| 12-19 19:02 | +15 | NEAR | UP | 0.63 | open |  |
| 12-19 19:02 | +10 | NEAR | UP | 0.63 | 0.77 | 1.11 |
| 12-19 19:02 | +5 | NEAR | UP | 0.62 | 0.70 | 0.50 |
| 12-19 19:01 | +10 stop | DOGE | UP | 0.70 | 0.81 | 0.81 |
| 12-19 19:01 | +20 | DOGE | UP | 0.70 | open |  |
| 12-19 19:01 | +15 | DOGE | UP | 0.70 | open |  |
| 12-19 19:01 | +10 | DOGE | UP | 0.70 | 0.81 | 0.81 |
| 12-19 19:01 | +5 | DOGE | UP | 0.70 | 0.77 | 0.39 |
| 12-19 19:01 | +10 stop | HYPE | DOWN | 0.65 | 0.37 | -3.13 |
| 12-19 19:01 | +20 | HYPE | DOWN | 0.65 | open |  |
| 12-19 19:01 | +15 | HYPE | DOWN | 0.65 | open |  |
| 12-19 19:01 | +10 | HYPE | DOWN | 0.65 | open |  |
| 12-19 19:01 | +5 | HYPE | DOWN | 0.65 | open |  |
| 12-19 19:01 | +10 stop | XRP | UP | 0.52 | 0.73 | 1.78 |
| 12-19 19:01 | +20 | XRP | UP | 0.52 | 0.73 | 1.78 |
| 12-19 19:01 | +15 | XRP | UP | 0.52 | 0.73 | 1.78 |
| 12-19 19:01 | +10 | XRP | UP | 0.52 | 0.73 | 1.78 |
| 12-19 19:01 | +5 | XRP | UP | 0.52 | 0.60 | 0.45 |
| 12-19 19:01 | +10 stop | SOL | UP | 0.55 | 0.71 | 1.27 |
| 12-19 19:01 | +20 | SOL | UP | 0.55 | 0.79 | 2.10 |
| 12-19 19:01 | +15 | SOL | UP | 0.55 | 0.71 | 1.27 |
| 12-19 19:01 | +10 | SOL | UP | 0.55 | 0.71 | 1.27 |
| 12-19 19:01 | +5 | SOL | UP | 0.55 | 0.71 | 1.27 |
| 12-19 19:01 | +10 stop | BTC | UP | 0.63 | 0.79 | 1.31 |
| 12-19 19:01 | +20 | BTC | UP | 0.63 | 0.84 | 1.83 |
| 12-19 19:01 | +15 | BTC | UP | 0.63 | 0.79 | 1.31 |
| 12-19 19:01 | +10 | BTC | UP | 0.63 | 0.79 | 1.31 |
| 12-19 19:01 | +5 | BTC | UP | 0.63 | 0.68 | 0.17 |
| 12-19 19:01 | +10 stop | BNB | UP | 0.66 | 0.76 | 0.71 |
| 12-19 19:01 | +20 | BNB | UP | 0.66 | 0.88 | 1.96 |
| 12-19 19:01 | +15 | BNB | UP | 0.67 | 0.83 | 1.34 |

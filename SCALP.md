# Range-Scalp Bot

*Updated Mon Dec 28 11:05 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 104685 | 91363 | 13322 (271) | 6 | $-27909.72 | -4.2% |
| **+10¢** | 77378 | 61764 | 15614 (331) | 8 | $-26630.53 | -5.5% |
| **+15¢** | 64718 | 47938 | 16780 (415) | 8 | $-23795.80 | -5.9% |
| **+20¢** | 57601 | 39945 | 17656 (515) | 8 | $-21389.75 | -5.9% |
| **+10¢ (15¢ stop)** | 125941 | 125574 | 367 (219) | 0 | $-44542.15 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-28 11:03 | +10 stop | BNB | UP | 0.60 | 0.84 | 2.13 |
| 12-28 11:03 | +10 stop | ETH | UP | 0.58 | 0.95 | 3.53 |
| 12-28 11:03 | +10 stop | HYPE | UP | 0.63 | 0.83 | 1.73 |
| 12-28 11:03 | +10 stop | XRP | UP | 0.57 | 0.92 | 3.23 |
| 12-28 11:03 | +5 | BNB | UP | 0.60 | 0.84 | 2.13 |
| 12-28 11:03 | +10 stop | BTC | UP | 0.63 | 0.94 | 2.93 |
| 12-28 11:03 | +5 | HYPE | UP | 0.63 | 0.83 | 1.73 |
| 12-28 11:03 | +5 | BNB | DOWN | 0.50 | 0.57 | 0.34 |
| 12-28 11:02 | +10 stop | ZEC | UP | 0.67 | 0.77 | 0.71 |
| 12-28 11:02 | +5 | BNB | DOWN | 0.49 | 0.57 | 0.44 |
| 12-28 11:02 | +10 stop | NEAR | UP | 0.70 | 0.85 | 1.25 |
| 12-28 11:02 | +20 | NEAR | UP | 0.70 | 0.90 | 1.78 |
| 12-28 11:02 | +15 | NEAR | UP | 0.70 | 0.90 | 1.78 |
| 12-28 11:02 | +10 | NEAR | UP | 0.70 | 0.85 | 1.25 |
| 12-28 11:02 | +5 | NEAR | UP | 0.70 | 0.85 | 1.25 |
| 12-28 11:02 | +5 | HYPE | DOWN | 0.52 | 0.58 | 0.24 |
| 12-28 11:01 | +10 stop | HYPE | DOWN | 0.60 | 0.40 | -2.34 |
| 12-28 11:01 | +20 | HYPE | DOWN | 0.60 | open |  |
| 12-28 11:01 | +15 | HYPE | DOWN | 0.60 | open |  |
| 12-28 11:01 | +10 | HYPE | DOWN | 0.60 | open |  |
| 12-28 11:01 | +5 | HYPE | DOWN | 0.61 | 0.69 | 0.48 |
| 12-28 11:01 | +10 stop | BNB | DOWN | 0.63 | 0.42 | -2.45 |
| 12-28 11:01 | +20 | BNB | DOWN | 0.63 | open |  |
| 12-28 11:01 | +15 | BNB | DOWN | 0.63 | open |  |
| 12-28 11:01 | +10 | BNB | DOWN | 0.64 | open |  |
| 12-28 11:01 | +5 | BNB | DOWN | 0.65 | 0.72 | 0.39 |
| 12-28 11:01 | +10 stop | BTC | DOWN | 0.62 | 0.47 | -1.85 |
| 12-28 11:01 | +20 | BTC | DOWN | 0.62 | open |  |
| 12-28 11:01 | +15 | BTC | DOWN | 0.62 | open |  |
| 12-28 11:01 | +10 | BTC | DOWN | 0.62 | open |  |
| 12-28 11:01 | +5 | BTC | DOWN | 0.62 | open |  |
| 12-28 11:01 | +10 stop | DOGE | DOWN | 0.64 | 0.48 | -1.95 |
| 12-28 11:01 | +20 | DOGE | DOWN | 0.64 | open |  |
| 12-28 11:01 | +15 | DOGE | DOWN | 0.64 | open |  |
| 12-28 11:01 | +10 | DOGE | DOWN | 0.64 | open |  |
| 12-28 11:01 | +5 | DOGE | DOWN | 0.64 | open |  |
| 12-28 11:01 | +10 stop | ETH | DOWN | 0.60 | 0.42 | -2.15 |
| 12-28 11:01 | +20 | ETH | DOWN | 0.60 | open |  |
| 12-28 11:01 | +15 | ETH | DOWN | 0.60 | open |  |
| 12-28 11:01 | +10 | ETH | DOWN | 0.60 | open |  |

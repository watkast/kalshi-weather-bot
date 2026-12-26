# Range-Scalp Bot

*Updated Sat Dec 26 19:38 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 101956 | 88977 | 12979 (268) | 8 | $-27147.97 | -4.2% |
| **+10¢** | 75388 | 60180 | 15208 (327) | 9 | $-25857.69 | -5.5% |
| **+15¢** | 63061 | 46721 | 16340 (410) | 9 | $-23094.10 | -5.8% |
| **+20¢** | 56101 | 38899 | 17202 (509) | 9 | $-20812.26 | -5.9% |
| **+10¢ (15¢ stop)** | 122739 | 122373 | 366 (219) | 5 | $-43699.03 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-26 19:37 | +5 | ZEC | DOWN | 0.55 | open |  |
| 12-26 19:36 | +10 stop | SOL | UP | 0.60 | open |  |
| 12-26 19:36 | +10 stop | ZEC | DOWN | 0.50 | open |  |
| 12-26 19:36 | +10 | ZEC | DOWN | 0.50 | open |  |
| 12-26 19:36 | +5 | ZEC | DOWN | 0.50 | 0.57 | 0.34 |
| 12-26 19:35 | +10 stop | BTC | DOWN | 0.60 | open |  |
| 12-26 19:35 | +10 stop | ETH | DOWN | 0.51 | open |  |
| 12-26 19:35 | +10 stop | SOL | DOWN | 0.63 | 0.45 | -2.15 |
| 12-26 19:35 | +10 stop | NEAR | DOWN | 0.70 | 0.80 | 0.73 |
| 12-26 19:34 | +10 stop | XRP | DOWN | 0.65 | 0.75 | 0.70 |
| 12-26 19:34 | +5 | ZEC | UP | 0.64 | 0.73 | 0.59 |
| 12-26 19:33 | +10 stop | NEAR | UP | 0.55 | 0.40 | -1.85 |
| 12-26 19:33 | +10 stop | BNB | DOWN | 0.62 | 0.73 | 0.79 |
| 12-26 19:33 | +5 | BNB | DOWN | 0.62 | 0.73 | 0.79 |
| 12-26 19:33 | +10 stop | ETH | UP | 0.66 | 0.45 | -2.44 |
| 12-26 19:33 | +10 stop | NEAR | UP | 0.51 | 0.63 | 0.85 |
| 12-26 19:33 | +10 stop | SOL | UP | 0.62 | 0.38 | -2.74 |
| 12-26 19:32 | +10 stop | DOGE | DOWN | 0.48 | 0.60 | 0.85 |
| 12-26 19:32 | +10 stop | HYPE | DOWN | 0.56 | open |  |
| 12-26 19:32 | +10 stop | XRP | DOWN | 0.55 | 0.65 | 0.66 |
| 12-26 19:32 | +10 stop | NEAR | UP | 0.63 | 0.48 | -1.85 |
| 12-26 19:32 | +20 | NEAR | UP | 0.63 | open |  |
| 12-26 19:32 | +15 | NEAR | UP | 0.63 | open |  |
| 12-26 19:32 | +10 | NEAR | UP | 0.63 | open |  |
| 12-26 19:32 | +5 | NEAR | UP | 0.63 | open |  |
| 12-26 19:31 | +10 stop | BNB | UP | 0.47 | 0.28 | -2.23 |
| 12-26 19:31 | +20 | BNB | UP | 0.47 | open |  |
| 12-26 19:31 | +15 | BNB | UP | 0.47 | open |  |
| 12-26 19:31 | +10 | BNB | UP | 0.47 | open |  |
| 12-26 19:31 | +5 | BNB | UP | 0.47 | 0.54 | 0.34 |
| 12-26 19:30 | +10 stop | BTC | UP | 0.60 | 0.40 | -2.34 |
| 12-26 19:30 | +20 | BTC | UP | 0.60 | open |  |
| 12-26 19:30 | +15 | BTC | UP | 0.60 | open |  |
| 12-26 19:30 | +10 | BTC | UP | 0.60 | open |  |
| 12-26 19:30 | +5 | BTC | UP | 0.61 | open |  |
| 12-26 19:30 | +10 stop | DOGE | UP | 0.62 | 0.45 | -2.05 |
| 12-26 19:30 | +20 | DOGE | UP | 0.62 | open |  |
| 12-26 19:30 | +15 | DOGE | UP | 0.62 | open |  |
| 12-26 19:30 | +10 | DOGE | UP | 0.62 | open |  |
| 12-26 19:30 | +5 | DOGE | UP | 0.64 | open |  |

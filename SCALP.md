# Range-Scalp Bot

*Updated Sun Dec 06 03:00 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 80068 | 69834 | 10234 (183) | 4 | $-21750.75 | -4.3% |
| **+10¢** | 59544 | 47563 | 11981 (229) | 2 | $-20584.09 | -5.5% |
| **+15¢** | 49891 | 36999 | 12892 (290) | 2 | $-18485.45 | -5.9% |
| **+20¢** | 44410 | 30844 | 13566 (364) | 2 | $-16735.46 | -6.0% |
| **+10¢ (15¢ stop)** | 97349 | 97107 | 242 (145) | 0 | $-36084.63 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-06 02:57 | +5 | BNB | DOWN | 0.70 | 0.83 | 1.05 |
| 12-06 02:56 | +10 stop | BNB | DOWN | 0.59 | 0.83 | 2.13 |
| 12-06 02:56 | +15 | BNB | DOWN | 0.59 | 0.83 | 2.13 |
| 12-06 02:56 | +10 | BNB | DOWN | 0.59 | 0.83 | 2.13 |
| 12-06 02:56 | +5 | BNB | DOWN | 0.59 | 0.67 | 0.47 |
| 12-06 02:56 | +10 stop | DOGE | DOWN | 0.64 | 0.79 | 1.21 |
| 12-06 02:56 | +10 stop | BNB | UP | 0.44 | 0.60 | 1.25 |
| 12-06 02:56 | +20 | BNB | UP | 0.45 | 0.77 | 2.90 |
| 12-06 02:56 | +15 | BNB | UP | 0.44 | 0.60 | 1.25 |
| 12-06 02:56 | +10 | BNB | UP | 0.44 | 0.60 | 1.25 |
| 12-06 02:56 | +5 | BNB | UP | 0.44 | 0.60 | 1.25 |
| 12-06 02:56 | +10 stop | BTC | DOWN | 0.64 | 0.76 | 0.90 |
| 12-06 02:54 | +5 | SOL | UP | 0.50 | open |  |
| 12-06 02:54 | +5 | SOL | UP | 0.59 | 0.67 | 0.47 |
| 12-06 02:53 | +10 stop | DOGE | UP | 0.65 | 0.43 | -2.54 |
| 12-06 02:53 | +5 | DOGE | UP | 0.65 | 0.88 | 2.06 |
| 12-06 02:53 | +10 stop | NEAR | UP | 0.62 | 0.47 | -1.85 |
| 12-06 02:52 | +10 stop | HYPE | UP | 0.59 | 0.37 | -2.52 |
| 12-06 02:52 | +15 | HYPE | UP | 0.59 | open |  |
| 12-06 02:52 | +10 | HYPE | UP | 0.59 | open |  |
| 12-06 02:52 | +5 | HYPE | UP | 0.59 | open |  |
| 12-06 02:52 | +10 stop | BTC | UP | 0.71 | 0.56 | -1.83 |
| 12-06 02:52 | +10 | BTC | UP | 0.71 | open |  |
| 12-06 02:52 | +5 | BTC | UP | 0.71 | open |  |
| 12-06 02:52 | +10 stop | SOL | UP | 0.63 | 0.44 | -2.25 |
| 12-06 02:52 | +5 | SOL | UP | 0.64 | 0.72 | 0.53 |
| 12-06 02:52 | +10 stop | XRP | UP | 0.54 | 0.39 | -1.85 |
| 12-06 02:51 | +5 | DOGE | UP | 0.68 | 0.73 | 0.20 |
| 12-06 02:50 | +10 stop | XRP | DOWN | 0.55 | 0.40 | -1.85 |
| 12-06 02:50 | +10 | XRP | DOWN | 0.55 | 0.69 | 1.07 |
| 12-06 02:50 | +10 stop | DOGE | UP | 0.63 | 0.73 | 0.69 |
| 12-06 02:50 | +5 | DOGE | UP | 0.61 | 0.67 | 0.27 |
| 12-06 02:49 | +10 stop | NEAR | UP | 0.65 | 0.43 | -2.54 |
| 12-06 02:49 | +5 | XRP | UP | 0.60 | open |  |
| 12-06 02:49 | +10 stop | ZEC | DOWN | 0.65 | 0.75 | 0.70 |
| 12-06 02:49 | +20 | ZEC | DOWN | 0.65 | 0.86 | 1.85 |
| 12-06 02:49 | +15 | ZEC | DOWN | 0.65 | 0.83 | 1.54 |
| 12-06 02:49 | +10 | ZEC | DOWN | 0.65 | 0.75 | 0.70 |
| 12-06 02:49 | +5 | ZEC | DOWN | 0.65 | 0.71 | 0.29 |
| 12-06 02:49 | +5 | DOGE | UP | 0.67 | 0.72 | 0.19 |

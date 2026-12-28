# Range-Scalp Bot

*Updated Mon Dec 28 09:43 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 104574 | 91263 | 13311 (271) | 3 | $-27894.05 | -4.2% |
| **+10¢** | 77303 | 61700 | 15603 (331) | 4 | $-26627.55 | -5.5% |
| **+15¢** | 64657 | 47889 | 16768 (415) | 3 | $-23794.33 | -5.9% |
| **+20¢** | 57546 | 39903 | 17643 (515) | 3 | $-21391.82 | -5.9% |
| **+10¢ (15¢ stop)** | 125832 | 125465 | 367 (219) | 0 | $-44553.49 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-28 09:40 | +10 stop | XRP | UP | 0.64 | 0.35 | -3.23 |
| 12-28 09:40 | +10 | XRP | UP | 0.64 | open |  |
| 12-28 09:40 | +10 stop | XRP | DOWN | 0.48 | 0.69 | 1.77 |
| 12-28 09:40 | +10 | XRP | DOWN | 0.48 | 0.69 | 1.77 |
| 12-28 09:36 | +5 | SOL | DOWN | 0.71 | 0.78 | 0.42 |
| 12-28 09:35 | +10 stop | ZEC | DOWN | 0.65 | 0.81 | 1.34 |
| 12-28 09:35 | +10 stop | SOL | DOWN | 0.60 | 0.70 | 0.68 |
| 12-28 09:35 | +15 | SOL | DOWN | 0.60 | 0.75 | 1.19 |
| 12-28 09:35 | +10 | SOL | DOWN | 0.60 | 0.70 | 0.68 |
| 12-28 09:35 | +5 | SOL | DOWN | 0.60 | 0.69 | 0.58 |
| 12-28 09:34 | +5 | XRP | DOWN | 0.65 | 0.72 | 0.39 |
| 12-28 09:34 | +10 stop | BNB | DOWN | 0.71 | 0.86 | 1.26 |
| 12-28 09:34 | +10 stop | BTC | DOWN | 0.67 | 0.81 | 1.13 |
| 12-28 09:34 | +10 stop | ZEC | DOWN | 0.58 | 0.69 | 0.77 |
| 12-28 09:34 | +5 | SOL | DOWN | 0.65 | 0.70 | 0.19 |
| 12-28 09:34 | +5 | DOGE | DOWN | 0.61 | 0.70 | 0.58 |
| 12-28 09:33 | +10 stop | HYPE | DOWN | 0.63 | 0.75 | 0.89 |
| 12-28 09:33 | +20 | HYPE | DOWN | 0.63 | 0.86 | 2.04 |
| 12-28 09:33 | +15 | HYPE | DOWN | 0.63 | 0.82 | 1.62 |
| 12-28 09:33 | +10 | HYPE | DOWN | 0.63 | 0.75 | 0.89 |
| 12-28 09:33 | +5 | HYPE | DOWN | 0.63 | 0.71 | 0.48 |
| 12-28 09:32 | +10 stop | BNB | UP | 0.57 | 0.40 | -2.05 |
| 12-28 09:32 | +20 | BNB | UP | 0.57 | open |  |
| 12-28 09:32 | +15 | BNB | UP | 0.57 | open |  |
| 12-28 09:32 | +10 | BNB | UP | 0.57 | open |  |
| 12-28 09:32 | +5 | BNB | UP | 0.57 | open |  |
| 12-28 09:32 | +10 stop | BTC | UP | 0.64 | 0.44 | -2.35 |
| 12-28 09:32 | +20 | BTC | UP | 0.64 | open |  |
| 12-28 09:32 | +15 | BTC | UP | 0.64 | open |  |
| 12-28 09:32 | +10 | BTC | UP | 0.64 | open |  |
| 12-28 09:32 | +5 | BTC | UP | 0.62 | open |  |
| 12-28 09:31 | +5 | ETH | DOWN | 0.60 | 0.66 | 0.27 |
| 12-28 09:31 | +10 stop | ZEC | UP | 0.63 | 0.47 | -1.95 |
| 12-28 09:31 | +15 | ZEC | UP | 0.63 | open |  |
| 12-28 09:31 | +10 | ZEC | UP | 0.63 | open |  |
| 12-28 09:31 | +5 | ZEC | UP | 0.67 | open |  |
| 12-28 09:30 | +10 stop | DOGE | DOWN | 0.53 | 0.63 | 0.65 |
| 12-28 09:30 | +20 | DOGE | DOWN | 0.53 | 0.73 | 1.68 |
| 12-28 09:30 | +15 | DOGE | DOWN | 0.53 | 0.70 | 1.37 |
| 12-28 09:30 | +10 | DOGE | DOWN | 0.53 | 0.63 | 0.65 |

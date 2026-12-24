# Range-Scalp Bot

*Updated Thu Dec 24 23:30 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 99298 | 86619 | 12679 (258) | 3 | $-26721.47 | -4.3% |
| **+10¢** | 73479 | 58633 | 14846 (315) | 3 | $-25413.30 | -5.5% |
| **+15¢** | 61497 | 45541 | 15956 (399) | 3 | $-22712.37 | -5.9% |
| **+20¢** | 54688 | 37900 | 16788 (495) | 3 | $-20505.25 | -6.0% |
| **+10¢ (15¢ stop)** | 119672 | 119320 | 352 (209) | 0 | $-42908.08 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-24 23:27 | +10 stop | ETH | DOWN | 0.71 | 0.93 | 2.02 |
| 12-24 23:27 | +20 | ETH | DOWN | 0.71 | 0.93 | 2.02 |
| 12-24 23:27 | +15 | ETH | DOWN | 0.71 | 0.93 | 2.02 |
| 12-24 23:27 | +10 | ETH | DOWN | 0.71 | 0.93 | 2.02 |
| 12-24 23:27 | +5 | ETH | DOWN | 0.71 | 0.77 | 0.32 |
| 12-24 23:26 | +10 stop | BNB | UP | 0.67 | 0.50 | -2.04 |
| 12-24 23:26 | +10 | BNB | UP | 0.67 | 0.83 | 1.34 |
| 12-24 23:26 | +10 stop | DOGE | DOWN | 0.65 | 0.78 | 1.01 |
| 12-24 23:25 | +10 stop | HYPE | UP | 0.58 | 0.72 | 1.07 |
| 12-24 23:25 | +10 stop | BNB | DOWN | 0.50 | 0.66 | 1.26 |
| 12-24 23:25 | +10 | BNB | DOWN | 0.50 | 0.66 | 1.26 |
| 12-24 23:24 | +5 | BNB | DOWN | 0.71 | 0.87 | 1.37 |
| 12-24 23:23 | +5 | HYPE | DOWN | 0.62 | open |  |
| 12-24 23:23 | +10 stop | BNB | DOWN | 0.54 | 0.68 | 1.06 |
| 12-24 23:23 | +20 | BNB | DOWN | 0.54 | 0.87 | 3.04 |
| 12-24 23:23 | +15 | BNB | DOWN | 0.54 | 0.87 | 3.04 |
| 12-24 23:23 | +10 | BNB | DOWN | 0.54 | 0.68 | 1.06 |
| 12-24 23:23 | +5 | BNB | DOWN | 0.54 | 0.59 | 0.15 |
| 12-24 23:23 | +10 stop | DOGE | DOWN | 0.69 | 0.82 | 1.04 |
| 12-24 23:22 | +10 stop | BTC | DOWN | 0.60 | 0.78 | 1.50 |
| 12-24 23:22 | +20 | BTC | DOWN | 0.60 | 0.81 | 1.82 |
| 12-24 23:22 | +15 | BTC | DOWN | 0.58 | 0.78 | 1.69 |
| 12-24 23:22 | +10 | BTC | DOWN | 0.58 | 0.68 | 0.66 |
| 12-24 23:22 | +5 | BTC | DOWN | 0.57 | 0.68 | 0.76 |
| 12-24 23:21 | +10 stop | ZEC | DOWN | 0.66 | 0.77 | 0.81 |
| 12-24 23:21 | +20 | ZEC | DOWN | 0.66 | 0.88 | 1.96 |
| 12-24 23:21 | +15 | ZEC | DOWN | 0.67 | 0.88 | 1.86 |
| 12-24 23:21 | +10 | ZEC | DOWN | 0.67 | 0.77 | 0.71 |
| 12-24 23:21 | +5 | ZEC | DOWN | 0.67 | 0.77 | 0.71 |
| 12-24 23:21 | +10 stop | ETH | DOWN | 0.57 | 0.69 | 0.87 |
| 12-24 23:21 | +20 | ETH | DOWN | 0.57 | 0.80 | 2.00 |
| 12-24 23:21 | +15 | ETH | DOWN | 0.57 | 0.74 | 1.38 |
| 12-24 23:21 | +10 | ETH | DOWN | 0.57 | 0.69 | 0.87 |
| 12-24 23:21 | +5 | ETH | DOWN | 0.57 | 0.66 | 0.56 |
| 12-24 23:21 | +10 stop | HYPE | DOWN | 0.56 | 0.40 | -1.95 |
| 12-24 23:21 | +20 | HYPE | DOWN | 0.56 | open |  |
| 12-24 23:21 | +15 | HYPE | DOWN | 0.56 | open |  |
| 12-24 23:21 | +10 | HYPE | DOWN | 0.56 | open |  |
| 12-24 23:21 | +5 | HYPE | DOWN | 0.56 | 0.65 | 0.56 |
| 12-24 23:21 | +10 stop | NEAR | DOWN | 0.64 | 0.77 | 1.00 |

# Range-Scalp Bot

*Updated Thu Dec 31 23:45 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 108836 | 94949 | 13887 (286) | 4 | $-29231.88 | -4.3% |
| **+10¢** | 80445 | 64161 | 16284 (357) | 4 | $-27913.76 | -5.5% |
| **+15¢** | 67261 | 49756 | 17505 (449) | 5 | $-25089.96 | -5.9% |
| **+20¢** | 59841 | 41438 | 18403 (552) | 5 | $-22525.96 | -6.0% |
| **+10¢ (15¢ stop)** | 130832 | 130442 | 390 (235) | 3 | $-46283.06 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-31 23:45 | +10 stop | BNB | UP | 0.59 | open |  |
| 12-31 23:45 | +20 | BNB | UP | 0.59 | open |  |
| 12-31 23:45 | +15 | BNB | UP | 0.59 | open |  |
| 12-31 23:45 | +10 | BNB | UP | 0.59 | open |  |
| 12-31 23:45 | +5 | BNB | UP | 0.60 | open |  |
| 12-31 23:45 | +10 stop | ETH | UP | 0.63 | open |  |
| 12-31 23:45 | +20 | ETH | UP | 0.63 | open |  |
| 12-31 23:45 | +15 | ETH | UP | 0.63 | open |  |
| 12-31 23:45 | +10 | ETH | UP | 0.63 | open |  |
| 12-31 23:45 | +5 | ETH | UP | 0.63 | open |  |
| 12-31 23:45 | +10 stop | HYPE | DOWN | 0.56 | open |  |
| 12-31 23:45 | +20 | HYPE | DOWN | 0.55 | open |  |
| 12-31 23:45 | +15 | HYPE | DOWN | 0.55 | open |  |
| 12-31 23:45 | +10 | HYPE | DOWN | 0.56 | open |  |
| 12-31 23:45 | +5 | HYPE | DOWN | 0.56 | open |  |
| 12-31 23:42 | +10 stop | HYPE | DOWN | 0.70 | 0.84 | 1.15 |
| 12-31 23:42 | +20 | HYPE | DOWN | 0.70 | open |  |
| 12-31 23:42 | +15 | HYPE | DOWN | 0.70 | open |  |
| 12-31 23:42 | +10 | HYPE | DOWN | 0.71 | 0.84 | 1.05 |
| 12-31 23:42 | +5 | HYPE | DOWN | 0.71 | 0.84 | 1.05 |
| 12-31 23:42 | +10 stop | BTC | UP | 0.64 | 0.88 | 2.15 |
| 12-31 23:42 | +10 stop | ZEC | DOWN | 0.68 | 0.82 | 1.13 |
| 12-31 23:40 | +10 stop | XRP | UP | 0.67 | 0.77 | 0.71 |
| 12-31 23:40 | +10 | XRP | UP | 0.67 | 0.77 | 0.71 |
| 12-31 23:40 | +5 | XRP | UP | 0.67 | 0.77 | 0.71 |
| 12-31 23:40 | +10 stop | NEAR | DOWN | 0.58 | 0.71 | 0.97 |
| 12-31 23:40 | +5 | NEAR | DOWN | 0.58 | 0.64 | 0.25 |
| 12-31 23:39 | +10 stop | SOL | DOWN | 0.67 | 0.77 | 0.71 |
| 12-31 23:39 | +10 | ZEC | DOWN | 0.70 | 0.82 | 0.94 |
| 12-31 23:39 | +5 | ZEC | DOWN | 0.70 | 0.82 | 0.94 |
| 12-31 23:39 | +10 stop | ETH | DOWN | 0.65 | 0.76 | 0.81 |
| 12-31 23:39 | +10 stop | BTC | DOWN | 0.42 | 0.65 | 1.96 |
| 12-31 23:39 | +10 stop | XRP | UP | 0.62 | 0.72 | 0.68 |
| 12-31 23:39 | +10 | XRP | UP | 0.62 | 0.72 | 0.68 |
| 12-31 23:39 | +5 | XRP | UP | 0.62 | 0.68 | 0.27 |
| 12-31 23:37 | +10 stop | ZEC | DOWN | 0.66 | 0.48 | -2.14 |
| 12-31 23:37 | +5 | ZEC | DOWN | 0.66 | 0.74 | 0.50 |
| 12-31 23:36 | +10 stop | BNB | DOWN | 0.56 | 0.77 | 1.79 |
| 12-31 23:36 | +10 stop | SOL | DOWN | 0.61 | 0.75 | 1.09 |
| 12-31 23:36 | +10 stop | DOGE | DOWN | 0.61 | 0.76 | 1.20 |

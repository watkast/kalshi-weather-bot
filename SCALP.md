# Range-Scalp Bot

*Updated Mon Dec 28 12:48 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 104816 | 91472 | 13344 (271) | 3 | $-27990.84 | -4.2% |
| **+10¢** | 77472 | 61831 | 15641 (331) | 5 | $-26730.52 | -5.5% |
| **+15¢** | 64792 | 47982 | 16810 (415) | 6 | $-23916.04 | -5.9% |
| **+20¢** | 57666 | 39979 | 17687 (515) | 6 | $-21514.94 | -6.0% |
| **+10¢ (15¢ stop)** | 126081 | 125714 | 367 (219) | 4 | $-44570.17 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-28 12:46 | +10 stop | NEAR | DOWN | 0.70 | open |  |
| 12-28 12:46 | +20 | NEAR | DOWN | 0.70 | open |  |
| 12-28 12:46 | +15 | NEAR | DOWN | 0.70 | open |  |
| 12-28 12:46 | +10 | NEAR | DOWN | 0.70 | open |  |
| 12-28 12:46 | +5 | NEAR | DOWN | 0.70 | open |  |
| 12-28 12:46 | +10 stop | DOGE | DOWN | 0.62 | 0.42 | -2.35 |
| 12-28 12:46 | +20 | DOGE | DOWN | 0.62 | open |  |
| 12-28 12:46 | +15 | DOGE | DOWN | 0.62 | open |  |
| 12-28 12:46 | +10 | DOGE | DOWN | 0.62 | open |  |
| 12-28 12:46 | +5 | DOGE | DOWN | 0.62 | open |  |
| 12-28 12:46 | +10 stop | ZEC | DOWN | 0.62 | open |  |
| 12-28 12:46 | +20 | ZEC | DOWN | 0.63 | open |  |
| 12-28 12:46 | +15 | ZEC | DOWN | 0.63 | open |  |
| 12-28 12:46 | +10 | ZEC | DOWN | 0.63 | open |  |
| 12-28 12:46 | +5 | ZEC | DOWN | 0.63 | open |  |
| 12-28 12:46 | +10 stop | BTC | DOWN | 0.69 | open |  |
| 12-28 12:46 | +20 | BTC | DOWN | 0.69 | open |  |
| 12-28 12:46 | +15 | BTC | DOWN | 0.69 | open |  |
| 12-28 12:46 | +10 | BTC | DOWN | 0.69 | open |  |
| 12-28 12:46 | +5 | BTC | DOWN | 0.69 | 0.75 | 0.31 |
| 12-28 12:46 | +10 stop | HYPE | DOWN | 0.67 | open |  |
| 12-28 12:46 | +20 | HYPE | DOWN | 0.67 | open |  |
| 12-28 12:46 | +15 | HYPE | DOWN | 0.67 | open |  |
| 12-28 12:46 | +10 | HYPE | DOWN | 0.67 | open |  |
| 12-28 12:46 | +5 | HYPE | DOWN | 0.67 | 0.74 | 0.40 |
| 12-28 12:46 | +10 stop | SOL | DOWN | 0.67 | 0.77 | 0.71 |
| 12-28 12:46 | +20 | SOL | DOWN | 0.67 | open |  |
| 12-28 12:46 | +15 | SOL | DOWN | 0.67 | open |  |
| 12-28 12:46 | +10 | SOL | DOWN | 0.67 | 0.77 | 0.71 |
| 12-28 12:46 | +5 | SOL | DOWN | 0.67 | 0.73 | 0.30 |
| 12-28 12:33 | +10 stop | NEAR | UP | 0.71 | 0.84 | 1.05 |
| 12-28 12:33 | +10 | NEAR | UP | 0.70 | 0.84 | 1.15 |
| 12-28 12:33 | +5 | NEAR | UP | 0.70 | 0.77 | 0.42 |
| 12-28 12:31 | +10 stop | NEAR | UP | 0.60 | 0.71 | 0.78 |
| 12-28 12:31 | +20 | NEAR | UP | 0.60 | 0.84 | 2.13 |
| 12-28 12:31 | +15 | NEAR | UP | 0.60 | 0.77 | 1.40 |
| 12-28 12:31 | +10 | NEAR | UP | 0.60 | 0.71 | 0.78 |
| 12-28 12:31 | +5 | NEAR | UP | 0.60 | 0.67 | 0.37 |
| 12-28 12:30 | +10 stop | BNB | UP | 0.70 | 0.84 | 1.15 |
| 12-28 12:30 | +20 | BNB | UP | 0.70 | 0.90 | 1.81 |

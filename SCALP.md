# Range-Scalp Bot

*Updated Tue Dec 01 07:40 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 77166 | 67291 | 9875 (172) | 5 | $-21044.28 | -4.3% |
| **+10¢** | 57439 | 45896 | 11543 (219) | 5 | $-19758.01 | -5.5% |
| **+15¢** | 48101 | 35671 | 12430 (279) | 5 | $-17803.51 | -5.9% |
| **+20¢** | 42796 | 29716 | 13080 (349) | 6 | $-16155.41 | -6.0% |
| **+10¢ (15¢ stop)** | 93971 | 93742 | 229 (138) | 2 | $-34916.29 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-01 07:39 | +10 stop | HYPE | UP | 0.71 | open |  |
| 12-01 07:37 | +10 stop | ZEC | UP | 0.71 | open |  |
| 12-01 07:37 | +10 stop | HYPE | UP | 0.66 | 0.50 | -1.94 |
| 12-01 07:37 | +10 | HYPE | UP | 0.66 | open |  |
| 12-01 07:37 | +5 | HYPE | UP | 0.66 | open |  |
| 12-01 07:36 | +10 stop | ZEC | UP | 0.71 | 0.56 | -1.83 |
| 12-01 07:33 | +5 | DOGE | UP | 0.70 | 0.78 | 0.52 |
| 12-01 07:32 | +10 stop | ETH | DOWN | 0.57 | 0.37 | -2.35 |
| 12-01 07:32 | +20 | ETH | DOWN | 0.57 | open |  |
| 12-01 07:32 | +15 | ETH | DOWN | 0.57 | open |  |
| 12-01 07:32 | +10 | ETH | DOWN | 0.56 | open |  |
| 12-01 07:32 | +5 | ETH | DOWN | 0.56 | open |  |
| 12-01 07:32 | +10 stop | HYPE | UP | 0.69 | 0.81 | 0.89 |
| 12-01 07:32 | +20 | HYPE | UP | 0.69 | open |  |
| 12-01 07:32 | +15 | HYPE | UP | 0.69 | open |  |
| 12-01 07:32 | +10 | HYPE | UP | 0.69 | 0.81 | 0.89 |
| 12-01 07:32 | +5 | HYPE | UP | 0.69 | 0.81 | 0.89 |
| 12-01 07:32 | +10 stop | BTC | DOWN | 0.58 | 0.38 | -2.35 |
| 12-01 07:32 | +20 | BTC | DOWN | 0.58 | open |  |
| 12-01 07:32 | +15 | BTC | DOWN | 0.59 | open |  |
| 12-01 07:32 | +10 | BTC | DOWN | 0.59 | open |  |
| 12-01 07:32 | +5 | BTC | DOWN | 0.59 | open |  |
| 12-01 07:32 | +10 stop | SOL | UP | 0.59 | 0.69 | 0.68 |
| 12-01 07:31 | +10 stop | ZEC | UP | 0.67 | 0.52 | -1.84 |
| 12-01 07:31 | +20 | ZEC | UP | 0.67 | open |  |
| 12-01 07:31 | +15 | ZEC | UP | 0.67 | open |  |
| 12-01 07:31 | +10 | ZEC | UP | 0.67 | open |  |
| 12-01 07:31 | +5 | ZEC | UP | 0.68 | open |  |
| 12-01 07:31 | +10 stop | NEAR | UP | 0.70 | 0.81 | 0.84 |
| 12-01 07:31 | +20 | NEAR | UP | 0.70 | open |  |
| 12-01 07:31 | +15 | NEAR | UP | 0.70 | 0.86 | 1.36 |
| 12-01 07:31 | +10 | NEAR | UP | 0.70 | 0.81 | 0.84 |
| 12-01 07:31 | +5 | NEAR | UP | 0.70 | 0.76 | 0.32 |
| 12-01 07:31 | +10 stop | BNB | UP | 0.59 | 0.69 | 0.68 |
| 12-01 07:31 | +20 | BNB | UP | 0.59 | 0.79 | 1.71 |
| 12-01 07:31 | +15 | BNB | UP | 0.59 | 0.74 | 1.19 |
| 12-01 07:31 | +10 | BNB | UP | 0.60 | 0.73 | 0.99 |
| 12-01 07:31 | +5 | BNB | UP | 0.61 | 0.69 | 0.48 |
| 12-01 07:31 | +10 stop | DOGE | UP | 0.61 | 0.78 | 1.35 |
| 12-01 07:31 | +20 | DOGE | UP | 0.62 | 0.83 | 1.83 |

# Range-Scalp Bot

*Updated Thu Dec 24 05:36 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 98423 | 85883 | 12540 (252) | 5 | $-26346.33 | -4.3% |
| **+10¢** | 72835 | 58144 | 14691 (308) | 5 | $-25051.87 | -5.5% |
| **+15¢** | 60983 | 45186 | 15797 (392) | 5 | $-22382.41 | -5.9% |
| **+20¢** | 54222 | 37605 | 16617 (486) | 6 | $-20167.37 | -5.9% |
| **+10¢ (15¢ stop)** | 118687 | 118344 | 343 (203) | 4 | $-42648.93 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-24 05:36 | +10 stop | SOL | DOWN | 0.52 | open |  |
| 12-24 05:35 | +10 stop | ZEC | DOWN | 0.59 | open |  |
| 12-24 05:35 | +10 stop | ETH | DOWN | 0.57 | open |  |
| 12-24 05:35 | +10 stop | DOGE | DOWN | 0.67 | open |  |
| 12-24 05:35 | +10 stop | SOL | UP | 0.63 | 0.39 | -2.74 |
| 12-24 05:35 | +10 | SOL | UP | 0.63 | open |  |
| 12-24 05:35 | +5 | SOL | UP | 0.63 | open |  |
| 12-24 05:35 | +5 | NEAR | UP | 0.62 | open |  |
| 12-24 05:34 | +10 stop | ZEC | UP | 0.61 | 0.45 | -1.95 |
| 12-24 05:33 | +10 stop | SOL | UP | 0.65 | 0.75 | 0.70 |
| 12-24 05:33 | +15 | SOL | UP | 0.65 | open |  |
| 12-24 05:33 | +10 | SOL | UP | 0.65 | 0.75 | 0.70 |
| 12-24 05:33 | +5 | SOL | UP | 0.65 | 0.72 | 0.39 |
| 12-24 05:33 | +20 | NEAR | UP | 0.65 | open |  |
| 12-24 05:33 | +15 | NEAR | UP | 0.65 | open |  |
| 12-24 05:33 | +5 | NEAR | UP | 0.60 | 0.66 | 0.27 |
| 12-24 05:32 | +10 stop | DOGE | UP | 0.67 | 0.50 | -2.04 |
| 12-24 05:32 | +15 | DOGE | UP | 0.67 | open |  |
| 12-24 05:32 | +10 | DOGE | UP | 0.67 | open |  |
| 12-24 05:32 | +5 | DOGE | UP | 0.67 | open |  |
| 12-24 05:32 | +10 stop | ETH | UP | 0.64 | 0.32 | -3.53 |
| 12-24 05:32 | +15 | ETH | UP | 0.64 | open |  |
| 12-24 05:32 | +10 | ETH | UP | 0.64 | open |  |
| 12-24 05:32 | +5 | ETH | UP | 0.64 | open |  |
| 12-24 05:31 | +5 | XRP | UP | 0.69 | 0.76 | 0.42 |
| 12-24 05:31 | +10 stop | NEAR | UP | 0.69 | 0.50 | -2.23 |
| 12-24 05:31 | +10 | NEAR | UP | 0.69 | open |  |
| 12-24 05:31 | +5 | NEAR | UP | 0.69 | 0.76 | 0.42 |
| 12-24 05:31 | +10 | ZEC | UP | 0.68 | open |  |
| 12-24 05:31 | +5 | ZEC | UP | 0.68 | open |  |
| 12-24 05:31 | +10 stop | ZEC | UP | 0.71 | 0.56 | -1.83 |
| 12-24 05:31 | +20 | ZEC | UP | 0.71 | open |  |
| 12-24 05:31 | +15 | ZEC | UP | 0.71 | open |  |
| 12-24 05:30 | +10 stop | BTC | UP | 0.63 | 0.80 | 1.41 |
| 12-24 05:30 | +20 | BTC | UP | 0.60 | 0.80 | 1.71 |
| 12-24 05:30 | +15 | BTC | UP | 0.60 | 0.80 | 1.71 |
| 12-24 05:30 | +10 | BTC | UP | 0.60 | 0.80 | 1.71 |
| 12-24 05:30 | +5 | BTC | UP | 0.59 | 0.80 | 1.81 |
| 12-24 05:30 | +10 stop | XRP | UP | 0.53 | 0.69 | 1.27 |
| 12-24 05:30 | +20 | XRP | UP | 0.53 | 0.73 | 1.68 |

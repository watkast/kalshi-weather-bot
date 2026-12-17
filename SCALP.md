# Range-Scalp Bot

*Updated Thu Dec 17 14:02 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 88371 | 77064 | 11307 (229) | 3 | $-23884.25 | -4.3% |
| **+10¢** | 65580 | 52367 | 13213 (284) | 6 | $-22417.19 | -5.4% |
| **+15¢** | 54889 | 40666 | 14223 (361) | 6 | $-20179.36 | -5.9% |
| **+20¢** | 48847 | 33884 | 14963 (442) | 6 | $-18226.80 | -5.9% |
| **+10¢ (15¢ stop)** | 106972 | 106668 | 304 (185) | 6 | $-38894.99 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-17 14:02 | +10 stop | ZEC | UP | 0.55 | open |  |
| 12-17 14:02 | +20 | ZEC | UP | 0.55 | open |  |
| 12-17 14:02 | +15 | ZEC | UP | 0.55 | open |  |
| 12-17 14:02 | +10 | ZEC | UP | 0.53 | open |  |
| 12-17 14:02 | +5 | ZEC | UP | 0.53 | open |  |
| 12-17 14:01 | +10 stop | NEAR | UP | 0.53 | open |  |
| 12-17 14:01 | +20 | NEAR | UP | 0.53 | open |  |
| 12-17 14:01 | +15 | NEAR | UP | 0.53 | open |  |
| 12-17 14:01 | +10 | NEAR | UP | 0.53 | open |  |
| 12-17 14:01 | +5 | NEAR | UP | 0.53 | open |  |
| 12-17 14:01 | +10 stop | SOL | DOWN | 0.65 | open |  |
| 12-17 14:01 | +20 | SOL | DOWN | 0.65 | open |  |
| 12-17 14:01 | +15 | SOL | DOWN | 0.65 | open |  |
| 12-17 14:01 | +10 | SOL | DOWN | 0.65 | open |  |
| 12-17 14:01 | +5 | SOL | DOWN | 0.65 | 0.70 | 0.19 |
| 12-17 14:01 | +10 stop | DOGE | DOWN | 0.67 | open |  |
| 12-17 14:01 | +20 | DOGE | DOWN | 0.67 | open |  |
| 12-17 14:01 | +15 | DOGE | DOWN | 0.67 | open |  |
| 12-17 14:01 | +10 | DOGE | DOWN | 0.67 | open |  |
| 12-17 14:01 | +5 | DOGE | DOWN | 0.67 | open |  |
| 12-17 14:01 | +10 stop | ETH | DOWN | 0.69 | open |  |
| 12-17 14:01 | +20 | ETH | DOWN | 0.69 | open |  |
| 12-17 14:01 | +15 | ETH | DOWN | 0.67 | open |  |
| 12-17 14:01 | +10 | ETH | DOWN | 0.67 | open |  |
| 12-17 14:01 | +5 | ETH | DOWN | 0.67 | 0.72 | 0.19 |
| 12-17 14:01 | +10 stop | BNB | DOWN | 0.64 | open |  |
| 12-17 14:01 | +20 | BNB | DOWN | 0.64 | open |  |
| 12-17 14:01 | +15 | BNB | DOWN | 0.64 | open |  |
| 12-17 14:01 | +10 | BNB | DOWN | 0.64 | open |  |
| 12-17 14:01 | +5 | BNB | DOWN | 0.64 | 0.70 | 0.27 |
| 12-17 13:55 | +10 stop | ZEC | UP | 0.69 | 0.81 | 0.94 |
| 12-17 13:55 | +20 | ZEC | UP | 0.69 | 0.92 | 2.10 |
| 12-17 13:55 | +15 | ZEC | UP | 0.68 | 0.92 | 2.19 |
| 12-17 13:55 | +10 | ZEC | UP | 0.68 | 0.81 | 1.03 |
| 12-17 13:55 | +5 | ZEC | UP | 0.68 | 0.73 | 0.20 |
| 12-17 13:53 | +10 stop | SOL | UP | 0.67 | 0.77 | 0.72 |
| 12-17 13:53 | +20 | SOL | UP | 0.67 | 0.88 | 1.87 |
| 12-17 13:53 | +15 | SOL | UP | 0.67 | 0.83 | 1.35 |
| 12-17 13:53 | +10 | SOL | UP | 0.67 | 0.77 | 0.72 |
| 12-17 13:53 | +5 | SOL | UP | 0.67 | 0.73 | 0.31 |

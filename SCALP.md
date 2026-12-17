# Range-Scalp Bot

*Updated Thu Dec 17 14:12 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 88373 | 77066 | 11307 (229) | 2 | $-23882.35 | -4.3% |
| **+10¢** | 65585 | 52372 | 13213 (284) | 2 | $-22411.64 | -5.4% |
| **+15¢** | 54894 | 40671 | 14223 (361) | 2 | $-20172.34 | -5.9% |
| **+20¢** | 48852 | 33889 | 14963 (442) | 2 | $-18217.48 | -5.9% |
| **+10¢ (15¢ stop)** | 106983 | 106679 | 304 (185) | 0 | $-38893.56 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-17 14:09 | +10 stop | NEAR | DOWN | 0.67 | 0.77 | 0.75 |
| 12-17 14:07 | +10 stop | NEAR | DOWN | 0.66 | 0.50 | -1.94 |
| 12-17 14:03 | +10 stop | NEAR | DOWN | 0.65 | 0.78 | 1.01 |
| 12-17 14:03 | +10 stop | ZEC | DOWN | 0.63 | 0.73 | 0.69 |
| 12-17 14:03 | +10 stop | XRP | DOWN | 0.71 | 0.85 | 1.16 |
| 12-17 14:03 | +20 | XRP | DOWN | 0.71 | 0.94 | 2.07 |
| 12-17 14:03 | +15 | XRP | DOWN | 0.71 | 0.87 | 1.37 |
| 12-17 14:03 | +10 | XRP | DOWN | 0.71 | 0.85 | 1.16 |
| 12-17 14:02 | +5 | XRP | DOWN | 0.71 | 0.85 | 1.16 |
| 12-17 14:02 | +10 stop | ZEC | UP | 0.55 | 0.33 | -2.49 |
| 12-17 14:02 | +20 | ZEC | UP | 0.55 | open |  |
| 12-17 14:02 | +15 | ZEC | UP | 0.55 | open |  |
| 12-17 14:02 | +10 | ZEC | UP | 0.53 | open |  |
| 12-17 14:02 | +5 | ZEC | UP | 0.53 | open |  |
| 12-17 14:01 | +10 stop | NEAR | UP | 0.53 | 0.37 | -1.95 |
| 12-17 14:01 | +20 | NEAR | UP | 0.53 | open |  |
| 12-17 14:01 | +15 | NEAR | UP | 0.53 | open |  |
| 12-17 14:01 | +10 | NEAR | UP | 0.53 | open |  |
| 12-17 14:01 | +5 | NEAR | UP | 0.53 | open |  |
| 12-17 14:01 | +10 stop | SOL | DOWN | 0.65 | 0.82 | 1.43 |
| 12-17 14:01 | +20 | SOL | DOWN | 0.65 | 0.86 | 1.85 |
| 12-17 14:01 | +15 | SOL | DOWN | 0.65 | 0.82 | 1.43 |
| 12-17 14:01 | +10 | SOL | DOWN | 0.65 | 0.82 | 1.43 |
| 12-17 14:01 | +5 | SOL | DOWN | 0.65 | 0.70 | 0.19 |
| 12-17 14:01 | +10 stop | DOGE | DOWN | 0.67 | 0.77 | 0.74 |
| 12-17 14:01 | +20 | DOGE | DOWN | 0.67 | 0.87 | 1.79 |
| 12-17 14:01 | +15 | DOGE | DOWN | 0.67 | 0.83 | 1.37 |
| 12-17 14:01 | +10 | DOGE | DOWN | 0.67 | 0.77 | 0.74 |
| 12-17 14:01 | +5 | DOGE | DOWN | 0.67 | 0.77 | 0.74 |
| 12-17 14:01 | +10 stop | ETH | DOWN | 0.69 | 0.79 | 0.73 |
| 12-17 14:01 | +20 | ETH | DOWN | 0.69 | 0.89 | 1.78 |
| 12-17 14:01 | +15 | ETH | DOWN | 0.67 | 0.85 | 1.55 |
| 12-17 14:01 | +10 | ETH | DOWN | 0.67 | 0.79 | 0.92 |
| 12-17 14:01 | +5 | ETH | DOWN | 0.67 | 0.72 | 0.19 |
| 12-17 14:01 | +10 stop | BNB | DOWN | 0.64 | 0.80 | 1.30 |
| 12-17 14:01 | +20 | BNB | DOWN | 0.64 | 0.85 | 1.83 |
| 12-17 14:01 | +15 | BNB | DOWN | 0.64 | 0.80 | 1.30 |
| 12-17 14:01 | +10 | BNB | DOWN | 0.64 | 0.80 | 1.30 |
| 12-17 14:01 | +5 | BNB | DOWN | 0.64 | 0.70 | 0.27 |
| 12-17 13:55 | +10 stop | ZEC | UP | 0.69 | 0.81 | 0.94 |

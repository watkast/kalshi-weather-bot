# Range-Scalp Bot

*Updated Thu Dec 31 21:53 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 108696 | 94838 | 13858 (285) | 3 | $-29127.30 | -4.3% |
| **+10¢** | 80341 | 64091 | 16250 (356) | 3 | $-27788.19 | -5.5% |
| **+15¢** | 67175 | 49707 | 17468 (448) | 3 | $-24949.09 | -5.9% |
| **+20¢** | 59768 | 41403 | 18365 (551) | 3 | $-22375.95 | -6.0% |
| **+10¢ (15¢ stop)** | 130646 | 130256 | 390 (235) | 1 | $-46194.22 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-31 21:52 | +10 stop | BTC | DOWN | 0.65 | open |  |
| 12-31 21:52 | +10 | BTC | DOWN | 0.65 | open |  |
| 12-31 21:52 | +5 | BTC | DOWN | 0.65 | open |  |
| 12-31 21:50 | +10 stop | BNB | DOWN | 0.69 | 0.81 | 0.94 |
| 12-31 21:50 | +5 | XRP | DOWN | 0.67 | 0.72 | 0.19 |
| 12-31 21:49 | +5 | XRP | DOWN | 0.64 | 0.69 | 0.19 |
| 12-31 21:48 | +10 stop | BTC | DOWN | 0.63 | 0.73 | 0.69 |
| 12-31 21:48 | +20 | BTC | DOWN | 0.63 | open |  |
| 12-31 21:48 | +15 | BTC | DOWN | 0.63 | open |  |
| 12-31 21:48 | +10 | BTC | DOWN | 0.63 | 0.73 | 0.69 |
| 12-31 21:48 | +5 | BTC | DOWN | 0.63 | 0.68 | 0.17 |
| 12-31 21:48 | +10 stop | XRP | DOWN | 0.67 | 0.89 | 1.97 |
| 12-31 21:48 | +20 | XRP | DOWN | 0.67 | 0.89 | 1.97 |
| 12-31 21:48 | +15 | XRP | DOWN | 0.67 | 0.89 | 1.97 |
| 12-31 21:48 | +10 | XRP | DOWN | 0.67 | 0.89 | 1.97 |
| 12-31 21:48 | +5 | XRP | DOWN | 0.67 | 0.73 | 0.30 |
| 12-31 21:48 | +10 stop | DOGE | DOWN | 0.64 | 0.74 | 0.69 |
| 12-31 21:48 | +20 | DOGE | DOWN | 0.64 | 0.85 | 1.84 |
| 12-31 21:48 | +15 | DOGE | DOWN | 0.64 | 0.85 | 1.84 |
| 12-31 21:48 | +10 | DOGE | DOWN | 0.67 | 0.78 | 0.81 |
| 12-31 21:48 | +5 | DOGE | DOWN | 0.69 | 0.74 | 0.21 |
| 12-31 21:47 | +10 stop | SOL | DOWN | 0.56 | 0.73 | 1.38 |
| 12-31 21:47 | +20 | SOL | DOWN | 0.56 | 0.78 | 1.89 |
| 12-31 21:47 | +15 | SOL | DOWN | 0.56 | 0.73 | 1.38 |
| 12-31 21:47 | +10 | SOL | DOWN | 0.56 | 0.73 | 1.38 |
| 12-31 21:47 | +5 | SOL | DOWN | 0.56 | 0.65 | 0.56 |
| 12-31 21:47 | +5 | NEAR | DOWN | 0.70 | 0.75 | 0.21 |
| 12-31 21:46 | +10 stop | BNB | UP | 0.57 | 0.41 | -1.95 |
| 12-31 21:46 | +20 | BNB | UP | 0.57 | open |  |
| 12-31 21:46 | +15 | BNB | UP | 0.57 | open |  |
| 12-31 21:46 | +10 | BNB | UP | 0.57 | open |  |
| 12-31 21:46 | +5 | BNB | UP | 0.57 | open |  |
| 12-31 21:46 | +10 stop | NEAR | DOWN | 0.57 | 0.67 | 0.66 |
| 12-31 21:46 | +20 | NEAR | DOWN | 0.57 | 0.78 | 1.79 |
| 12-31 21:46 | +15 | NEAR | DOWN | 0.57 | 0.75 | 1.48 |
| 12-31 21:46 | +10 | NEAR | DOWN | 0.57 | 0.67 | 0.66 |
| 12-31 21:46 | +5 | NEAR | DOWN | 0.58 | 0.64 | 0.25 |
| 12-31 21:45 | +10 stop | ETH | DOWN | 0.63 | 0.73 | 0.69 |
| 12-31 21:45 | +20 | ETH | DOWN | 0.63 | 0.85 | 1.94 |
| 12-31 21:45 | +15 | ETH | DOWN | 0.65 | 0.85 | 1.75 |

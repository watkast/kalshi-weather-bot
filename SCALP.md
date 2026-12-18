# Range-Scalp Bot

*Updated Fri Dec 18 02:06 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 89234 | 77826 | 11408 (230) | 4 | $-24062.82 | -4.3% |
| **+10¢** | 66204 | 52863 | 13341 (286) | 4 | $-22637.05 | -5.4% |
| **+15¢** | 55419 | 41064 | 14355 (363) | 5 | $-20339.68 | -5.9% |
| **+20¢** | 49316 | 34225 | 15091 (445) | 5 | $-18268.26 | -5.9% |
| **+10¢ (15¢ stop)** | 108000 | 107695 | 305 (185) | 1 | $-39281.62 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-18 02:05 | +10 stop | NEAR | DOWN | 0.65 | open |  |
| 12-18 02:03 | +10 stop | ETH | DOWN | 0.66 | 0.78 | 0.91 |
| 12-18 02:03 | +10 stop | ZEC | DOWN | 0.67 | 0.79 | 0.92 |
| 12-18 02:03 | +10 | ZEC | DOWN | 0.67 | 0.79 | 0.92 |
| 12-18 02:03 | +5 | ZEC | DOWN | 0.67 | 0.79 | 0.92 |
| 12-18 02:03 | +5 | BTC | DOWN | 0.66 | 0.75 | 0.60 |
| 12-18 02:03 | +10 stop | XRP | DOWN | 0.57 | 0.70 | 0.97 |
| 12-18 02:03 | +10 stop | DOGE | DOWN | 0.62 | 0.79 | 1.41 |
| 12-18 02:03 | +20 | DOGE | DOWN | 0.62 | 0.85 | 2.04 |
| 12-18 02:03 | +15 | DOGE | DOWN | 0.62 | 0.79 | 1.41 |
| 12-18 02:03 | +10 | DOGE | DOWN | 0.62 | 0.79 | 1.41 |
| 12-18 02:03 | +5 | DOGE | DOWN | 0.62 | 0.67 | 0.17 |
| 12-18 02:02 | +10 stop | SOL | DOWN | 0.71 | 0.85 | 1.16 |
| 12-18 02:02 | +20 | SOL | DOWN | 0.71 | open |  |
| 12-18 02:02 | +15 | SOL | DOWN | 0.71 | open |  |
| 12-18 02:02 | +10 | SOL | DOWN | 0.71 | 0.85 | 1.17 |
| 12-18 02:02 | +5 | SOL | DOWN | 0.69 | 0.79 | 0.73 |
| 12-18 02:02 | +10 stop | BTC | DOWN | 0.63 | 0.75 | 0.89 |
| 12-18 02:02 | +20 | BTC | DOWN | 0.65 | 0.88 | 2.06 |
| 12-18 02:02 | +15 | BTC | DOWN | 0.64 | 0.79 | 1.21 |
| 12-18 02:02 | +10 | BTC | DOWN | 0.64 | 0.75 | 0.79 |
| 12-18 02:02 | +5 | BTC | DOWN | 0.64 | 0.72 | 0.48 |
| 12-18 02:02 | +10 stop | NEAR | UP | 0.64 | 0.49 | -1.85 |
| 12-18 02:02 | +20 | NEAR | UP | 0.64 | open |  |
| 12-18 02:02 | +15 | NEAR | UP | 0.64 | open |  |
| 12-18 02:02 | +10 | NEAR | UP | 0.64 | open |  |
| 12-18 02:02 | +5 | NEAR | UP | 0.64 | open |  |
| 12-18 02:02 | +10 stop | ZEC | DOWN | 0.62 | 0.75 | 0.99 |
| 12-18 02:02 | +20 | ZEC | DOWN | 0.62 | 0.84 | 1.93 |
| 12-18 02:02 | +15 | ZEC | DOWN | 0.62 | 0.79 | 1.41 |
| 12-18 02:02 | +10 | ZEC | DOWN | 0.62 | 0.75 | 0.99 |
| 12-18 02:02 | +5 | ZEC | DOWN | 0.62 | 0.75 | 0.99 |
| 12-18 02:02 | +10 stop | BNB | DOWN | 0.59 | 0.69 | 0.68 |
| 12-18 02:02 | +20 | BNB | DOWN | 0.59 | 0.79 | 1.71 |
| 12-18 02:02 | +15 | BNB | DOWN | 0.59 | 0.77 | 1.50 |
| 12-18 02:02 | +10 | BNB | DOWN | 0.59 | 0.69 | 0.68 |
| 12-18 02:02 | +5 | BNB | DOWN | 0.59 | 0.67 | 0.47 |
| 12-18 02:01 | +10 stop | XRP | UP | 0.57 | 0.31 | -2.93 |
| 12-18 02:01 | +20 | XRP | UP | 0.57 | open |  |
| 12-18 02:01 | +15 | XRP | UP | 0.57 | open |  |

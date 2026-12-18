# Range-Scalp Bot

*Updated Fri Dec 18 14:10 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 90002 | 78500 | 11502 (233) | 2 | $-24239.31 | -4.3% |
| **+10¢** | 66760 | 53314 | 13446 (289) | 2 | $-22760.91 | -5.4% |
| **+15¢** | 55890 | 41425 | 14465 (366) | 3 | $-20417.79 | -5.8% |
| **+20¢** | 49728 | 34518 | 15210 (449) | 4 | $-18345.31 | -5.9% |
| **+10¢ (15¢ stop)** | 108911 | 108604 | 307 (187) | 2 | $-39531.04 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-18 14:08 | +10 stop | ETH | DOWN | 0.60 | open |  |
| 12-18 14:07 | +10 stop | SOL | DOWN | 0.70 | open |  |
| 12-18 14:06 | +10 stop | ZEC | DOWN | 0.56 | 0.69 | 0.97 |
| 12-18 14:06 | +10 stop | ETH | UP | 0.58 | 0.37 | -2.45 |
| 12-18 14:06 | +5 | ETH | UP | 0.58 | open |  |
| 12-18 14:05 | +5 | BTC | DOWN | 0.66 | 0.78 | 0.91 |
| 12-18 14:05 | +10 stop | SOL | UP | 0.62 | 0.37 | -2.86 |
| 12-18 14:05 | +20 | SOL | UP | 0.62 | open |  |
| 12-18 14:05 | +15 | SOL | UP | 0.62 | open |  |
| 12-18 14:05 | +10 | SOL | UP | 0.61 | open |  |
| 12-18 14:05 | +5 | SOL | UP | 0.61 | open |  |
| 12-18 14:05 | +10 stop | BTC | DOWN | 0.62 | 0.78 | 1.30 |
| 12-18 14:05 | +10 | BTC | DOWN | 0.61 | 0.78 | 1.40 |
| 12-18 14:05 | +5 | BTC | DOWN | 0.61 | 0.67 | 0.27 |
| 12-18 14:05 | +5 | BNB | DOWN | 0.65 | 0.75 | 0.70 |
| 12-18 14:04 | +5 | ETH | DOWN | 0.54 | 0.59 | 0.15 |
| 12-18 14:04 | +5 | ZEC | DOWN | 0.70 | 0.76 | 0.32 |
| 12-18 14:03 | +5 | BTC | DOWN | 0.68 | 0.77 | 0.61 |
| 12-18 14:02 | +10 stop | BNB | DOWN | 0.63 | 0.75 | 0.89 |
| 12-18 14:02 | +20 | BNB | DOWN | 0.62 | open |  |
| 12-18 14:02 | +15 | BNB | DOWN | 0.62 | open |  |
| 12-18 14:02 | +10 | BNB | DOWN | 0.62 | 0.75 | 1.02 |
| 12-18 14:02 | +5 | BNB | DOWN | 0.62 | 0.67 | 0.20 |
| 12-18 14:02 | +10 stop | BTC | DOWN | 0.62 | 0.77 | 1.20 |
| 12-18 14:02 | +20 | BTC | DOWN | 0.63 | 0.83 | 1.73 |
| 12-18 14:02 | +15 | BTC | DOWN | 0.63 | 0.78 | 1.20 |
| 12-18 14:02 | +10 | BTC | DOWN | 0.63 | 0.77 | 1.10 |
| 12-18 14:02 | +5 | BTC | DOWN | 0.61 | 0.69 | 0.48 |
| 12-18 14:01 | +10 stop | ZEC | DOWN | 0.68 | 0.50 | -2.14 |
| 12-18 14:01 | +20 | ZEC | DOWN | 0.68 | 0.88 | 1.76 |
| 12-18 14:01 | +15 | ZEC | DOWN | 0.68 | 0.83 | 1.24 |
| 12-18 14:01 | +10 | ZEC | DOWN | 0.68 | 0.83 | 1.24 |
| 12-18 14:01 | +5 | ZEC | DOWN | 0.68 | 0.73 | 0.20 |
| 12-18 14:01 | +10 stop | NEAR | DOWN | 0.62 | 0.73 | 0.79 |
| 12-18 14:01 | +20 | NEAR | DOWN | 0.62 | 0.82 | 1.72 |
| 12-18 14:01 | +15 | NEAR | DOWN | 0.62 | 0.77 | 1.20 |
| 12-18 14:01 | +10 | NEAR | DOWN | 0.62 | 0.73 | 0.79 |
| 12-18 14:01 | +5 | NEAR | DOWN | 0.62 | 0.73 | 0.79 |
| 12-18 14:01 | +10 stop | DOGE | DOWN | 0.63 | 0.74 | 0.80 |
| 12-18 14:01 | +20 | DOGE | DOWN | 0.63 | open |  |

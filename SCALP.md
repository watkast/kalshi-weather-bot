# Range-Scalp Bot

*Updated Tue Dec 22 03:14 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 95528 | 83340 | 12188 (250) | 2 | $-25573.19 | -4.3% |
| **+10¢** | 70755 | 56497 | 14258 (306) | 2 | $-24176.48 | -5.4% |
| **+15¢** | 59213 | 43874 | 15339 (390) | 2 | $-21658.06 | -5.8% |
| **+20¢** | 52657 | 36525 | 16132 (480) | 2 | $-19500.03 | -5.9% |
| **+10¢ (15¢ stop)** | 115329 | 114998 | 331 (199) | 0 | $-41643.65 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-22 03:09 | +10 stop | NEAR | DOWN | 0.58 | 0.28 | -3.33 |
| 12-22 03:09 | +20 | NEAR | DOWN | 0.58 | open |  |
| 12-22 03:09 | +15 | NEAR | DOWN | 0.58 | open |  |
| 12-22 03:09 | +10 | NEAR | DOWN | 0.58 | open |  |
| 12-22 03:09 | +5 | NEAR | DOWN | 0.58 | open |  |
| 12-22 03:08 | +10 stop | HYPE | UP | 0.71 | 0.85 | 1.16 |
| 12-22 03:08 | +20 | HYPE | UP | 0.71 | 0.98 | 2.52 |
| 12-22 03:08 | +15 | HYPE | UP | 0.71 | 0.88 | 1.47 |
| 12-22 03:08 | +10 | HYPE | UP | 0.70 | 0.80 | 0.73 |
| 12-22 03:08 | +5 | HYPE | UP | 0.69 | 0.74 | 0.21 |
| 12-22 03:04 | +10 stop | BTC | UP | 0.71 | 0.85 | 1.16 |
| 12-22 03:04 | +10 stop | NEAR | UP | 0.59 | 0.73 | 1.09 |
| 12-22 03:04 | +10 | NEAR | UP | 0.59 | 0.73 | 1.09 |
| 12-22 03:03 | +10 stop | ZEC | UP | 0.70 | 0.80 | 0.74 |
| 12-22 03:03 | +20 | ZEC | UP | 0.70 | 0.90 | 1.80 |
| 12-22 03:03 | +15 | ZEC | UP | 0.70 | 0.85 | 1.27 |
| 12-22 03:03 | +10 | ZEC | UP | 0.70 | 0.80 | 0.74 |
| 12-22 03:03 | +5 | ZEC | UP | 0.70 | 0.78 | 0.53 |
| 12-22 03:03 | +10 stop | XRP | UP | 0.64 | 0.76 | 0.90 |
| 12-22 03:02 | +5 | NEAR | UP | 0.62 | 0.68 | 0.27 |
| 12-22 03:02 | +5 | BNB | UP | 0.70 | 0.76 | 0.32 |
| 12-22 03:02 | +5 | SOL | UP | 0.62 | 0.67 | 0.17 |
| 12-22 03:02 | +10 stop | ETH | UP | 0.58 | 0.69 | 0.77 |
| 12-22 03:02 | +20 | ETH | UP | 0.58 | 0.78 | 1.69 |
| 12-22 03:02 | +15 | ETH | UP | 0.58 | 0.75 | 1.38 |
| 12-22 03:02 | +10 | ETH | UP | 0.58 | 0.69 | 0.77 |
| 12-22 03:02 | +5 | ETH | UP | 0.58 | 0.69 | 0.77 |
| 12-22 03:01 | +10 stop | BTC | DOWN | 0.61 | 0.46 | -1.85 |
| 12-22 03:01 | +20 | BTC | DOWN | 0.61 | open |  |
| 12-22 03:01 | +15 | BTC | DOWN | 0.61 | open |  |
| 12-22 03:01 | +10 | BTC | DOWN | 0.61 | open |  |
| 12-22 03:01 | +5 | BTC | DOWN | 0.61 | open |  |
| 12-22 03:01 | +10 stop | DOGE | UP | 0.60 | 0.70 | 0.68 |
| 12-22 03:01 | +20 | DOGE | UP | 0.60 | 0.81 | 1.82 |
| 12-22 03:01 | +15 | DOGE | UP | 0.60 | 0.76 | 1.30 |
| 12-22 03:01 | +10 | DOGE | UP | 0.60 | 0.70 | 0.68 |
| 12-22 03:01 | +5 | DOGE | UP | 0.60 | 0.70 | 0.68 |
| 12-22 03:01 | +10 stop | SOL | UP | 0.58 | 0.73 | 1.18 |
| 12-22 03:01 | +20 | SOL | UP | 0.58 | 0.80 | 1.90 |
| 12-22 03:01 | +15 | SOL | UP | 0.58 | 0.73 | 1.18 |

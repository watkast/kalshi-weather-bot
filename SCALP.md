# Range-Scalp Bot

*Updated Sun Dec 27 09:14 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 102944 | 89853 | 13091 (269) | 1 | $-27332.89 | -4.2% |
| **+10¢** | 76093 | 60742 | 15351 (328) | 1 | $-26120.46 | -5.5% |
| **+15¢** | 63644 | 47151 | 16493 (411) | 1 | $-23325.54 | -5.8% |
| **+20¢** | 56616 | 39256 | 17360 (511) | 1 | $-21016.28 | -5.9% |
| **+10¢ (15¢ stop)** | 123863 | 123497 | 366 (219) | 0 | $-44043.00 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-27 09:10 | +10 stop | HYPE | DOWN | 0.66 | 0.81 | 1.23 |
| 12-27 09:05 | +10 stop | SOL | DOWN | 0.68 | 0.80 | 0.92 |
| 12-27 09:05 | +10 stop | HYPE | DOWN | 0.58 | 0.74 | 1.28 |
| 12-27 09:04 | +10 stop | NEAR | DOWN | 0.71 | 0.86 | 1.26 |
| 12-27 09:03 | +5 | XRP | DOWN | 0.70 | 0.78 | 0.52 |
| 12-27 09:03 | +20 | ZEC | DOWN | 0.65 | 0.90 | 2.31 |
| 12-27 09:02 | +10 stop | ZEC | DOWN | 0.69 | 0.52 | -2.03 |
| 12-27 09:02 | +15 | ZEC | DOWN | 0.69 | 0.90 | 1.92 |
| 12-27 09:02 | +10 | ZEC | DOWN | 0.67 | 0.90 | 2.11 |
| 12-27 09:02 | +5 | ZEC | DOWN | 0.67 | 0.73 | 0.30 |
| 12-27 09:02 | +10 stop | NEAR | DOWN | 0.68 | 0.47 | -2.44 |
| 12-27 09:02 | +20 | NEAR | DOWN | 0.68 | 0.89 | 1.87 |
| 12-27 09:02 | +15 | NEAR | DOWN | 0.69 | 0.86 | 1.46 |
| 12-27 09:02 | +10 | NEAR | DOWN | 0.69 | 0.80 | 0.83 |
| 12-27 09:02 | +5 | NEAR | DOWN | 0.69 | 0.77 | 0.52 |
| 12-27 09:02 | +10 stop | SOL | DOWN | 0.65 | 0.50 | -1.84 |
| 12-27 09:02 | +20 | SOL | DOWN | 0.65 | 0.87 | 1.96 |
| 12-27 09:02 | +15 | SOL | DOWN | 0.65 | 0.80 | 1.22 |
| 12-27 09:02 | +10 | SOL | DOWN | 0.65 | 0.80 | 1.22 |
| 12-27 09:02 | +5 | SOL | DOWN | 0.65 | 0.73 | 0.50 |
| 12-27 09:02 | +10 stop | HYPE | UP | 0.59 | 0.38 | -2.44 |
| 12-27 09:02 | +20 | HYPE | UP | 0.59 | open |  |
| 12-27 09:02 | +15 | HYPE | UP | 0.59 | open |  |
| 12-27 09:02 | +10 | HYPE | UP | 0.59 | open |  |
| 12-27 09:02 | +5 | HYPE | UP | 0.60 | open |  |
| 12-27 09:01 | +10 stop | XRP | DOWN | 0.63 | 0.78 | 1.20 |
| 12-27 09:01 | +20 | XRP | DOWN | 0.63 | 0.88 | 2.25 |
| 12-27 09:01 | +15 | XRP | DOWN | 0.63 | 0.78 | 1.20 |
| 12-27 09:01 | +10 | XRP | DOWN | 0.63 | 0.78 | 1.20 |
| 12-27 09:01 | +5 | XRP | DOWN | 0.63 | 0.70 | 0.38 |
| 12-27 09:01 | +10 stop | ZEC | DOWN | 0.47 | 0.62 | 1.15 |
| 12-27 09:01 | +20 | ZEC | DOWN | 0.46 | 0.67 | 1.76 |
| 12-27 09:01 | +15 | ZEC | DOWN | 0.46 | 0.62 | 1.25 |
| 12-27 09:01 | +10 | ZEC | DOWN | 0.46 | 0.56 | 0.64 |
| 12-27 09:01 | +5 | ZEC | DOWN | 0.46 | 0.56 | 0.64 |
| 12-27 09:01 | +10 stop | BTC | DOWN | 0.68 | 0.79 | 0.82 |
| 12-27 09:01 | +20 | BTC | DOWN | 0.68 | 0.89 | 1.87 |
| 12-27 09:01 | +15 | BTC | DOWN | 0.68 | 0.83 | 1.24 |
| 12-27 09:01 | +10 | BTC | DOWN | 0.68 | 0.79 | 0.82 |
| 12-27 09:01 | +5 | BTC | DOWN | 0.68 | 0.76 | 0.51 |

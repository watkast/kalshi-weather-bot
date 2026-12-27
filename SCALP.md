# Range-Scalp Bot

*Updated Sun Dec 27 18:14 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 103590 | 90429 | 13161 (270) | 3 | $-27439.08 | -4.2% |
| **+10¢** | 76562 | 61130 | 15432 (329) | 3 | $-26182.14 | -5.4% |
| **+15¢** | 64032 | 47452 | 16580 (413) | 4 | $-23343.61 | -5.8% |
| **+20¢** | 56961 | 39511 | 17450 (513) | 5 | $-21016.24 | -5.9% |
| **+10¢ (15¢ stop)** | 124608 | 124242 | 366 (219) | 0 | $-44203.18 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-27 18:13 | +5 | HYPE | DOWN | 0.71 | open |  |
| 12-27 18:13 | +15 | HYPE | DOWN | 0.63 | open |  |
| 12-27 18:12 | +20 | BTC | DOWN | 0.69 | open |  |
| 12-27 18:12 | +10 | HYPE | DOWN | 0.66 | open |  |
| 12-27 18:12 | +10 stop | HYPE | DOWN | 0.61 | 0.34 | -3.03 |
| 12-27 18:12 | +5 | HYPE | DOWN | 0.61 | 0.67 | 0.27 |
| 12-27 18:12 | +10 stop | BTC | DOWN | 0.65 | 0.50 | -1.84 |
| 12-27 18:12 | +15 | BTC | DOWN | 0.63 | open |  |
| 12-27 18:12 | +10 | BTC | DOWN | 0.63 | open |  |
| 12-27 18:12 | +5 | BTC | DOWN | 0.64 | open |  |
| 12-27 18:12 | +10 stop | HYPE | DOWN | 0.45 | 0.56 | 0.74 |
| 12-27 18:12 | +5 | HYPE | DOWN | 0.46 | 0.56 | 0.64 |
| 12-27 18:10 | +10 stop | BTC | DOWN | 0.46 | 0.62 | 1.25 |
| 12-27 18:10 | +20 | BTC | DOWN | 0.46 | 0.67 | 1.76 |
| 12-27 18:10 | +15 | BTC | DOWN | 0.46 | 0.62 | 1.25 |
| 12-27 18:10 | +10 | BTC | DOWN | 0.46 | 0.62 | 1.25 |
| 12-27 18:10 | +5 | BTC | DOWN | 0.45 | 0.62 | 1.35 |
| 12-27 18:10 | +10 stop | BNB | UP | 0.71 | 0.81 | 0.74 |
| 12-27 18:10 | +10 stop | HYPE | DOWN | 0.48 | 0.59 | 0.75 |
| 12-27 18:10 | +20 | HYPE | DOWN | 0.48 | open |  |
| 12-27 18:10 | +15 | HYPE | DOWN | 0.48 | 0.67 | 1.56 |
| 12-27 18:10 | +10 | HYPE | DOWN | 0.51 | 0.61 | 0.65 |
| 12-27 18:10 | +5 | HYPE | DOWN | 0.51 | 0.59 | 0.45 |
| 12-27 18:09 | +5 | BNB | DOWN | 0.54 | 0.63 | 0.55 |
| 12-27 18:09 | +5 | ZEC | UP | 0.52 | 0.68 | 1.26 |
| 12-27 18:09 | +10 stop | SOL | UP | 0.54 | 0.39 | -1.85 |
| 12-27 18:09 | +15 | SOL | UP | 0.54 | 0.69 | 1.17 |
| 12-27 18:09 | +10 | SOL | UP | 0.54 | 0.69 | 1.17 |
| 12-27 18:09 | +5 | SOL | UP | 0.54 | 0.61 | 0.35 |
| 12-27 18:08 | +10 | DOGE | UP | 0.51 | 0.83 | 2.92 |
| 12-27 18:08 | +10 stop | DOGE | UP | 0.61 | 0.44 | -2.05 |
| 12-27 18:07 | +10 stop | XRP | DOWN | 0.64 | 0.77 | 1.00 |
| 12-27 18:07 | +20 | XRP | DOWN | 0.64 | open |  |
| 12-27 18:07 | +15 | XRP | DOWN | 0.64 | open |  |
| 12-27 18:07 | +10 | XRP | DOWN | 0.64 | 0.77 | 1.00 |
| 12-27 18:07 | +5 | XRP | DOWN | 0.64 | 0.73 | 0.59 |
| 12-27 18:07 | +10 stop | ZEC | UP | 0.57 | 0.68 | 0.76 |
| 12-27 18:07 | +20 | ZEC | UP | 0.57 | 0.81 | 2.11 |
| 12-27 18:07 | +15 | ZEC | UP | 0.57 | 0.81 | 2.11 |
| 12-27 18:07 | +10 | ZEC | UP | 0.57 | 0.68 | 0.76 |

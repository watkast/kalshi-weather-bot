# Range-Scalp Bot

*Updated Sun Dec 27 18:03 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 103574 | 90413 | 13161 (270) | 5 | $-27447.82 | -4.2% |
| **+10¢** | 76549 | 61117 | 15432 (329) | 6 | $-26195.87 | -5.4% |
| **+15¢** | 64022 | 47442 | 16580 (413) | 6 | $-23359.54 | -5.8% |
| **+20¢** | 56954 | 39504 | 17450 (513) | 7 | $-21030.35 | -5.9% |
| **+10¢ (15¢ stop)** | 124588 | 124222 | 366 (219) | 5 | $-44197.69 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-27 18:03 | +10 stop | DOGE | UP | 0.49 | open |  |
| 12-27 18:03 | +10 | DOGE | UP | 0.49 | open |  |
| 12-27 18:03 | +5 | DOGE | UP | 0.48 | 0.57 | 0.54 |
| 12-27 18:03 | +10 stop | ETH | DOWN | 0.70 | open |  |
| 12-27 18:03 | +10 | ETH | DOWN | 0.70 | open |  |
| 12-27 18:03 | +10 stop | SOL | DOWN | 0.59 | open |  |
| 12-27 18:03 | +10 | SOL | DOWN | 0.59 | open |  |
| 12-27 18:03 | +10 stop | ZEC | DOWN | 0.64 | open |  |
| 12-27 18:03 | +10 | ZEC | DOWN | 0.64 | open |  |
| 12-27 18:03 | +5 | ZEC | DOWN | 0.64 | open |  |
| 12-27 18:03 | +5 | BTC | DOWN | 0.47 | 0.52 | 0.14 |
| 12-27 18:02 | +5 | ETH | DOWN | 0.70 | open |  |
| 12-27 18:02 | +5 | BNB | DOWN | 0.63 | open |  |
| 12-27 18:02 | +5 | SOL | DOWN | 0.69 | open |  |
| 12-27 18:02 | +10 stop | XRP | DOWN | 0.67 | 0.50 | -2.04 |
| 12-27 18:02 | +5 | XRP | DOWN | 0.67 | open |  |
| 12-27 18:02 | +10 stop | DOGE | UP | 0.48 | 0.59 | 0.75 |
| 12-27 18:02 | +20 | DOGE | UP | 0.48 | open |  |
| 12-27 18:02 | +15 | DOGE | UP | 0.48 | open |  |
| 12-27 18:02 | +10 | DOGE | UP | 0.48 | 0.59 | 0.75 |
| 12-27 18:02 | +5 | DOGE | UP | 0.48 | 0.55 | 0.34 |
| 12-27 18:02 | +10 stop | HYPE | UP | 0.40 | 0.60 | 1.66 |
| 12-27 18:02 | +20 | HYPE | UP | 0.40 | 0.60 | 1.66 |
| 12-27 18:02 | +15 | HYPE | UP | 0.40 | 0.60 | 1.66 |
| 12-27 18:02 | +10 | HYPE | UP | 0.40 | 0.60 | 1.66 |
| 12-27 18:02 | +5 | HYPE | UP | 0.40 | 0.60 | 1.66 |
| 12-27 18:02 | +10 stop | ZEC | DOWN | 0.60 | 0.73 | 0.99 |
| 12-27 18:02 | +20 | ZEC | DOWN | 0.60 | open |  |
| 12-27 18:02 | +15 | ZEC | DOWN | 0.61 | open |  |
| 12-27 18:02 | +10 | ZEC | DOWN | 0.61 | 0.73 | 0.89 |
| 12-27 18:02 | +5 | ZEC | DOWN | 0.61 | 0.67 | 0.27 |
| 12-27 18:01 | +10 stop | BNB | DOWN | 0.61 | 0.45 | -1.95 |
| 12-27 18:01 | +20 | BNB | DOWN | 0.60 | open |  |
| 12-27 18:01 | +15 | BNB | DOWN | 0.60 | open |  |
| 12-27 18:01 | +10 | BNB | DOWN | 0.60 | open |  |
| 12-27 18:01 | +5 | BNB | DOWN | 0.60 | 0.67 | 0.37 |
| 12-27 18:01 | +10 stop | BTC | DOWN | 0.60 | open |  |
| 12-27 18:01 | +20 | BTC | DOWN | 0.61 | open |  |
| 12-27 18:01 | +15 | BTC | DOWN | 0.61 | open |  |
| 12-27 18:01 | +10 | BTC | DOWN | 0.61 | open |  |

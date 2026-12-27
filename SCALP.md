# Range-Scalp Bot

*Updated Sun Dec 27 01:14 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 102306 | 89275 | 13031 (268) | 1 | $-27300.26 | -4.2% |
| **+10¢** | 75657 | 60389 | 15268 (327) | 0 | $-26007.08 | -5.5% |
| **+15¢** | 63286 | 46885 | 16401 (410) | 0 | $-23209.78 | -5.8% |
| **+20¢** | 56301 | 39035 | 17266 (509) | 0 | $-20929.07 | -5.9% |
| **+10¢ (15¢ stop)** | 123155 | 122789 | 366 (219) | 0 | $-43803.78 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-27 01:13 | +10 stop | NEAR | UP | 0.53 | 0.68 | 1.16 |
| 12-27 01:13 | +15 | NEAR | UP | 0.53 | 0.68 | 1.16 |
| 12-27 01:13 | +5 | NEAR | UP | 0.53 | 0.68 | 1.16 |
| 12-27 01:09 | +10 stop | HYPE | DOWN | 0.70 | 0.51 | -2.23 |
| 12-27 01:09 | +10 stop | ETH | DOWN | 0.65 | 0.82 | 1.44 |
| 12-27 01:09 | +10 | ETH | DOWN | 0.65 | 0.82 | 1.44 |
| 12-27 01:09 | +5 | ETH | DOWN | 0.65 | 0.82 | 1.44 |
| 12-27 01:08 | +5 | BNB | DOWN | 0.69 | 0.78 | 0.62 |
| 12-27 01:07 | +10 stop | BNB | DOWN | 0.59 | 0.71 | 0.88 |
| 12-27 01:07 | +20 | BNB | DOWN | 0.59 | 0.86 | 2.44 |
| 12-27 01:07 | +15 | BNB | DOWN | 0.59 | 0.78 | 1.60 |
| 12-27 01:07 | +10 | BNB | DOWN | 0.59 | 0.71 | 0.88 |
| 12-27 01:07 | +5 | BNB | DOWN | 0.59 | 0.64 | 0.16 |
| 12-27 01:07 | +10 stop | NEAR | UP | 0.64 | 0.79 | 1.21 |
| 12-27 01:07 | +15 | NEAR | UP | 0.63 | 0.79 | 1.31 |
| 12-27 01:07 | +5 | NEAR | UP | 0.63 | 0.79 | 1.31 |
| 12-27 01:07 | +5 | ETH | DOWN | 0.57 | 0.72 | 1.17 |
| 12-27 01:06 | +10 stop | ETH | DOWN | 0.61 | 0.72 | 0.78 |
| 12-27 01:06 | +15 | ETH | DOWN | 0.61 | 0.82 | 1.82 |
| 12-27 01:06 | +10 | ETH | DOWN | 0.61 | 0.72 | 0.78 |
| 12-27 01:06 | +5 | ETH | DOWN | 0.61 | 0.68 | 0.37 |
| 12-27 01:06 | +10 stop | HYPE | UP | 0.66 | 0.36 | -3.33 |
| 12-27 01:06 | +5 | HYPE | UP | 0.66 | open |  |
| 12-27 01:05 | +10 stop | NEAR | DOWN | 0.65 | 0.43 | -2.54 |
| 12-27 01:05 | +10 | NEAR | DOWN | 0.65 | 0.93 | 2.59 |
| 12-27 01:05 | +5 | NEAR | DOWN | 0.65 | 0.73 | 0.50 |
| 12-27 01:04 | +10 stop | BTC | DOWN | 0.59 | 0.76 | 1.40 |
| 12-27 01:04 | +5 | NEAR | DOWN | 0.64 | 0.69 | 0.18 |
| 12-27 01:04 | +10 stop | XRP | DOWN | 0.65 | 0.77 | 0.91 |
| 12-27 01:04 | +10 | XRP | DOWN | 0.65 | 0.77 | 0.91 |
| 12-27 01:04 | +5 | XRP | DOWN | 0.65 | 0.77 | 0.91 |
| 12-27 01:03 | +5 | BNB | DOWN | 0.52 | 0.68 | 1.26 |
| 12-27 01:03 | +10 stop | ETH | DOWN | 0.55 | 0.72 | 1.37 |
| 12-27 01:03 | +10 stop | HYPE | DOWN | 0.69 | 0.49 | -2.33 |
| 12-27 01:03 | +10 stop | BTC | DOWN | 0.68 | 0.53 | -1.84 |
| 12-27 01:02 | +10 stop | ZEC | DOWN | 0.68 | 0.81 | 1.03 |
| 12-27 01:02 | +20 | ZEC | DOWN | 0.68 | 0.89 | 1.87 |
| 12-27 01:02 | +15 | ZEC | DOWN | 0.68 | 0.83 | 1.24 |
| 12-27 01:02 | +10 | ZEC | DOWN | 0.68 | 0.81 | 1.03 |
| 12-27 01:02 | +5 | ZEC | DOWN | 0.68 | 0.76 | 0.51 |

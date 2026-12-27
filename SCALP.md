# Range-Scalp Bot

*Updated Sun Dec 27 07:11 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 102792 | 89715 | 13077 (269) | 1 | $-27334.18 | -4.2% |
| **+10¢** | 75985 | 60650 | 15335 (328) | 1 | $-26124.77 | -5.5% |
| **+15¢** | 63555 | 47081 | 16474 (411) | 1 | $-23320.78 | -5.9% |
| **+20¢** | 56541 | 39199 | 17342 (511) | 2 | $-21021.31 | -5.9% |
| **+10¢ (15¢ stop)** | 123702 | 123336 | 366 (219) | 0 | $-43990.32 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-27 07:10 | +10 stop | NEAR | UP | 0.64 | 0.44 | -2.33 |
| 12-27 07:09 | +10 stop | ZEC | UP | 0.66 | 0.78 | 0.91 |
| 12-27 07:09 | +20 | ZEC | UP | 0.66 | open |  |
| 12-27 07:09 | +15 | ZEC | UP | 0.66 | 0.81 | 1.23 |
| 12-27 07:09 | +10 | ZEC | UP | 0.67 | 0.78 | 0.81 |
| 12-27 07:09 | +5 | ZEC | UP | 0.67 | 0.78 | 0.81 |
| 12-27 07:09 | +10 stop | NEAR | UP | 0.69 | 0.54 | -1.83 |
| 12-27 07:09 | +20 | NEAR | UP | 0.70 | open |  |
| 12-27 07:09 | +15 | NEAR | UP | 0.70 | open |  |
| 12-27 07:09 | +10 | NEAR | UP | 0.70 | open |  |
| 12-27 07:09 | +5 | NEAR | UP | 0.70 | open |  |
| 12-27 07:06 | +10 stop | HYPE | UP | 0.71 | 0.86 | 1.26 |
| 12-27 07:06 | +15 | HYPE | UP | 0.71 | 0.86 | 1.26 |
| 12-27 07:03 | +10 stop | HYPE | UP | 0.70 | 0.86 | 1.36 |
| 12-27 07:03 | +20 | HYPE | UP | 0.70 | 0.91 | 1.93 |
| 12-27 07:03 | +15 | HYPE | UP | 0.70 | 0.86 | 1.36 |
| 12-27 07:03 | +10 | HYPE | UP | 0.70 | 0.86 | 1.36 |
| 12-27 07:01 | +10 stop | BNB | UP | 0.69 | 0.79 | 0.73 |
| 12-27 07:01 | +20 | BNB | UP | 0.69 | 0.89 | 1.78 |
| 12-27 07:01 | +15 | BNB | UP | 0.69 | 0.84 | 1.25 |
| 12-27 07:01 | +10 | BNB | UP | 0.69 | 0.79 | 0.73 |
| 12-27 07:01 | +5 | BNB | UP | 0.69 | 0.79 | 0.73 |
| 12-27 07:01 | +10 stop | HYPE | UP | 0.57 | 0.73 | 1.29 |
| 12-27 07:01 | +20 | HYPE | UP | 0.57 | 0.80 | 2.01 |
| 12-27 07:01 | +15 | HYPE | UP | 0.56 | 0.73 | 1.38 |
| 12-27 07:01 | +10 | HYPE | UP | 0.56 | 0.73 | 1.38 |
| 12-27 07:01 | +5 | HYPE | UP | 0.56 | 0.73 | 1.38 |
| 12-27 06:57 | +10 stop | BNB | UP | 0.71 | 0.87 | 1.37 |
| 12-27 06:57 | +10 stop | XRP | UP | 0.62 | 0.72 | 0.68 |
| 12-27 06:57 | +10 | BNB | UP | 0.70 | 0.87 | 1.47 |
| 12-27 06:57 | +5 | BNB | UP | 0.70 | 0.79 | 0.63 |
| 12-27 06:57 | +10 stop | SOL | DOWN | 0.67 | 0.85 | 1.55 |
| 12-27 06:57 | +10 | ETH | UP | 0.69 | 0.81 | 0.94 |
| 12-27 06:57 | +5 | ETH | UP | 0.70 | 0.77 | 0.42 |
| 12-27 06:57 | +5 | HYPE | DOWN | 0.61 | 0.81 | 1.72 |
| 12-27 06:57 | +10 stop | XRP | DOWN | 0.58 | 0.35 | -2.64 |
| 12-27 06:56 | +10 stop | HYPE | DOWN | 0.52 | 0.64 | 0.85 |
| 12-27 06:56 | +5 | HYPE | DOWN | 0.51 | 0.60 | 0.55 |
| 12-27 06:55 | +10 stop | BNB | DOWN | 0.61 | 0.71 | 0.68 |
| 12-27 06:55 | +10 | BNB | DOWN | 0.61 | 0.71 | 0.68 |

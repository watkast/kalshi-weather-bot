# Range-Scalp Bot

*Updated Sun Dec 20 01:42 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 92454 | 80644 | 11810 (241) | 2 | $-24855.65 | -4.3% |
| **+10¢** | 68545 | 54730 | 13815 (298) | 3 | $-23442.96 | -5.4% |
| **+15¢** | 57381 | 42516 | 14865 (381) | 4 | $-21008.04 | -5.8% |
| **+20¢** | 51045 | 35416 | 15629 (465) | 4 | $-18901.02 | -5.9% |
| **+10¢ (15¢ stop)** | 111792 | 111469 | 323 (194) | 0 | $-40546.63 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-20 01:41 | +10 stop | HYPE | UP | 0.45 | 0.56 | 0.74 |
| 12-20 01:39 | +10 stop | HYPE | UP | 0.54 | 0.74 | 1.68 |
| 12-20 01:37 | +10 stop | ZEC | DOWN | 0.61 | 0.75 | 1.09 |
| 12-20 01:37 | +5 | ZEC | DOWN | 0.61 | 0.69 | 0.48 |
| 12-20 01:36 | +5 | ZEC | UP | 0.45 | 0.56 | 0.74 |
| 12-20 01:34 | +10 stop | HYPE | UP | 0.59 | 0.41 | -2.14 |
| 12-20 01:34 | +10 stop | DOGE | UP | 0.65 | 0.75 | 0.70 |
| 12-20 01:33 | +10 stop | ZEC | UP | 0.67 | 0.47 | -2.34 |
| 12-20 01:33 | +20 | ZEC | UP | 0.67 | open |  |
| 12-20 01:33 | +15 | ZEC | UP | 0.67 | open |  |
| 12-20 01:33 | +10 | ZEC | UP | 0.67 | open |  |
| 12-20 01:33 | +5 | ZEC | UP | 0.67 | 0.74 | 0.40 |
| 12-20 01:32 | +10 stop | SOL | UP | 0.63 | 0.78 | 1.20 |
| 12-20 01:32 | +10 | SOL | UP | 0.63 | 0.78 | 1.20 |
| 12-20 01:32 | +5 | SOL | UP | 0.63 | 0.69 | 0.28 |
| 12-20 01:32 | +10 stop | BNB | UP | 0.71 | 0.83 | 0.95 |
| 12-20 01:32 | +20 | BNB | UP | 0.71 | 0.92 | 1.84 |
| 12-20 01:32 | +15 | BNB | UP | 0.71 | 0.92 | 1.84 |
| 12-20 01:32 | +10 | BNB | UP | 0.71 | 0.83 | 0.95 |
| 12-20 01:32 | +5 | BNB | UP | 0.71 | 0.77 | 0.32 |
| 12-20 01:32 | +5 | NEAR | UP | 0.69 | 0.79 | 0.76 |
| 12-20 01:31 | +10 stop | DOGE | DOWN | 0.50 | 0.33 | -2.04 |
| 12-20 01:31 | +20 | DOGE | DOWN | 0.50 | open |  |
| 12-20 01:31 | +15 | DOGE | DOWN | 0.50 | open |  |
| 12-20 01:31 | +10 | DOGE | DOWN | 0.50 | open |  |
| 12-20 01:31 | +5 | DOGE | DOWN | 0.50 | open |  |
| 12-20 01:31 | +10 stop | SOL | DOWN | 0.51 | 0.62 | 0.75 |
| 12-20 01:31 | +20 | SOL | DOWN | 0.51 | open |  |
| 12-20 01:31 | +15 | SOL | DOWN | 0.51 | open |  |
| 12-20 01:31 | +10 | SOL | DOWN | 0.51 | 0.62 | 0.75 |
| 12-20 01:31 | +5 | SOL | DOWN | 0.51 | 0.62 | 0.75 |
| 12-20 01:30 | +10 stop | HYPE | DOWN | 0.65 | 0.44 | -2.44 |
| 12-20 01:30 | +20 | HYPE | DOWN | 0.65 | open |  |
| 12-20 01:30 | +15 | HYPE | DOWN | 0.65 | open |  |
| 12-20 01:30 | +10 | HYPE | DOWN | 0.66 | open |  |
| 12-20 01:30 | +5 | HYPE | DOWN | 0.68 | open |  |
| 12-20 01:30 | +10 stop | ETH | UP | 0.48 | 0.60 | 0.85 |
| 12-20 01:30 | +20 | ETH | UP | 0.48 | 0.70 | 1.87 |
| 12-20 01:30 | +15 | ETH | UP | 0.48 | 0.70 | 1.87 |
| 12-20 01:30 | +10 | ETH | UP | 0.50 | 0.60 | 0.65 |

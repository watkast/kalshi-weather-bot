# Range-Scalp Bot

*Updated Sat Dec 05 22:45 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 79798 | 69583 | 10215 (183) | 1 | $-21797.20 | -4.3% |
| **+10¢** | 59342 | 47382 | 11960 (229) | 2 | $-20666.89 | -5.5% |
| **+15¢** | 49711 | 36842 | 12869 (290) | 2 | $-18589.01 | -6.0% |
| **+20¢** | 44258 | 30716 | 13542 (364) | 2 | $-16844.61 | -6.1% |
| **+10¢ (15¢ stop)** | 97008 | 96766 | 242 (145) | 0 | $-35936.70 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-05 22:42 | +10 stop | ZEC | DOWN | 0.59 | 0.13 | -4.85 |
| 12-05 22:42 | +20 | ZEC | DOWN | 0.60 | open |  |
| 12-05 22:42 | +15 | ZEC | DOWN | 0.60 | open |  |
| 12-05 22:42 | +10 | ZEC | DOWN | 0.60 | open |  |
| 12-05 22:42 | +5 | ZEC | DOWN | 0.60 | open |  |
| 12-05 22:40 | +10 stop | HYPE | DOWN | 0.55 | 0.30 | -2.83 |
| 12-05 22:40 | +15 | HYPE | DOWN | 0.54 | open |  |
| 12-05 22:40 | +10 | HYPE | DOWN | 0.54 | open |  |
| 12-05 22:38 | +10 stop | ZEC | UP | 0.54 | 0.38 | -1.95 |
| 12-05 22:37 | +10 stop | NEAR | DOWN | 0.59 | 0.76 | 1.35 |
| 12-05 22:37 | +20 | NEAR | DOWN | 0.60 | 0.83 | 2.06 |
| 12-05 22:37 | +15 | NEAR | DOWN | 0.60 | 0.76 | 1.33 |
| 12-05 22:37 | +10 | NEAR | DOWN | 0.60 | 0.76 | 1.33 |
| 12-05 22:37 | +5 | NEAR | DOWN | 0.60 | 0.76 | 1.30 |
| 12-05 22:37 | +5 | HYPE | UP | 0.51 | 0.68 | 1.36 |
| 12-05 22:37 | +5 | HYPE | DOWN | 0.43 | 0.56 | 0.99 |
| 12-05 22:36 | +10 stop | HYPE | DOWN | 0.53 | 0.65 | 0.86 |
| 12-05 22:36 | +15 | HYPE | DOWN | 0.53 | 0.71 | 1.47 |
| 12-05 22:36 | +10 | HYPE | DOWN | 0.53 | 0.65 | 0.88 |
| 12-05 22:36 | +5 | HYPE | DOWN | 0.52 | 0.61 | 0.53 |
| 12-05 22:34 | +5 | HYPE | DOWN | 0.70 | 0.77 | 0.42 |
| 12-05 22:32 | +10 stop | ZEC | DOWN | 0.50 | 0.60 | 0.65 |
| 12-05 22:32 | +10 | ZEC | DOWN | 0.51 | 0.74 | 2.03 |
| 12-05 22:32 | +5 | ZEC | DOWN | 0.59 | 0.74 | 1.19 |
| 12-05 22:32 | +5 | NEAR | DOWN | 0.59 | 0.74 | 1.19 |
| 12-05 22:31 | +5 | BTC | DOWN | 0.68 | 0.76 | 0.51 |
| 12-05 22:31 | +10 stop | HYPE | DOWN | 0.63 | 0.73 | 0.69 |
| 12-05 22:31 | +20 | HYPE | DOWN | 0.63 | open |  |
| 12-05 22:31 | +15 | HYPE | DOWN | 0.63 | 0.81 | 1.52 |
| 12-05 22:31 | +10 | HYPE | DOWN | 0.63 | 0.73 | 0.69 |
| 12-05 22:31 | +5 | HYPE | DOWN | 0.63 | 0.68 | 0.17 |
| 12-05 22:31 | +10 stop | NEAR | DOWN | 0.62 | 0.74 | 0.91 |
| 12-05 22:31 | +20 | NEAR | DOWN | 0.61 | 0.81 | 1.72 |
| 12-05 22:31 | +15 | NEAR | DOWN | 0.61 | 0.79 | 1.51 |
| 12-05 22:31 | +10 | NEAR | DOWN | 0.61 | 0.74 | 0.99 |
| 12-05 22:31 | +5 | NEAR | DOWN | 0.61 | 0.67 | 0.27 |
| 12-05 22:31 | +10 stop | DOGE | DOWN | 0.71 | 0.83 | 0.95 |
| 12-05 22:31 | +20 | DOGE | DOWN | 0.71 | 0.94 | 2.13 |
| 12-05 22:31 | +15 | DOGE | DOWN | 0.71 | 0.86 | 1.26 |
| 12-05 22:31 | +10 | DOGE | DOWN | 0.70 | 0.83 | 1.05 |

# Range-Scalp Bot

*Updated Sun Dec 06 09:09 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 80552 | 70254 | 10298 (183) | 4 | $-21900.69 | -4.3% |
| **+10¢** | 59888 | 47828 | 12060 (229) | 4 | $-20776.26 | -5.5% |
| **+15¢** | 50180 | 37202 | 12978 (290) | 5 | $-18704.95 | -5.9% |
| **+20¢** | 44663 | 31007 | 13656 (365) | 5 | $-16942.75 | -6.0% |
| **+10¢ (15¢ stop)** | 97869 | 97627 | 242 (145) | 3 | $-36191.05 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-06 09:08 | +10 stop | DOGE | UP | 0.65 | open |  |
| 12-06 09:07 | +5 | ZEC | DOWN | 0.66 | 0.74 | 0.50 |
| 12-06 09:07 | +5 | SOL | UP | 0.60 | open |  |
| 12-06 09:07 | +10 stop | HYPE | UP | 0.66 | 0.76 | 0.71 |
| 12-06 09:06 | +10 stop | ZEC | DOWN | 0.64 | 0.74 | 0.69 |
| 12-06 09:06 | +15 | ZEC | DOWN | 0.64 | open |  |
| 12-06 09:06 | +10 | ZEC | DOWN | 0.64 | 0.74 | 0.69 |
| 12-06 09:06 | +5 | ZEC | DOWN | 0.64 | 0.71 | 0.38 |
| 12-06 09:06 | +10 stop | NEAR | DOWN | 0.67 | open |  |
| 12-06 09:06 | +20 | NEAR | DOWN | 0.67 | open |  |
| 12-06 09:06 | +15 | NEAR | DOWN | 0.68 | open |  |
| 12-06 09:06 | +10 | NEAR | DOWN | 0.68 | open |  |
| 12-06 09:06 | +5 | NEAR | DOWN | 0.68 | open |  |
| 12-06 09:06 | +10 stop | SOL | DOWN | 0.52 | open |  |
| 12-06 09:06 | +20 | SOL | DOWN | 0.52 | open |  |
| 12-06 09:06 | +15 | SOL | DOWN | 0.52 | open |  |
| 12-06 09:06 | +10 | SOL | DOWN | 0.52 | open |  |
| 12-06 09:06 | +5 | SOL | DOWN | 0.52 | 0.61 | 0.55 |
| 12-06 09:06 | +10 stop | DOGE | DOWN | 0.56 | 0.35 | -2.44 |
| 12-06 09:06 | +20 | DOGE | DOWN | 0.56 | open |  |
| 12-06 09:06 | +15 | DOGE | DOWN | 0.56 | open |  |
| 12-06 09:06 | +10 | DOGE | DOWN | 0.56 | open |  |
| 12-06 09:06 | +5 | DOGE | DOWN | 0.56 | open |  |
| 12-06 09:05 | +10 stop | HYPE | DOWN | 0.68 | 0.40 | -3.13 |
| 12-06 09:05 | +15 | HYPE | DOWN | 0.68 | open |  |
| 12-06 09:05 | +10 | HYPE | DOWN | 0.68 | open |  |
| 12-06 09:05 | +5 | HYPE | DOWN | 0.68 | open |  |
| 12-06 09:02 | +5 | NEAR | DOWN | 0.67 | 0.79 | 0.92 |
| 12-06 09:02 | +5 | ZEC | DOWN | 0.64 | 0.69 | 0.18 |
| 12-06 09:02 | +5 | HYPE | DOWN | 0.61 | 0.77 | 1.30 |
| 12-06 09:02 | +5 | NEAR | DOWN | 0.59 | 0.68 | 0.57 |
| 12-06 09:01 | +5 | ZEC | DOWN | 0.57 | 0.67 | 0.66 |
| 12-06 09:01 | +10 stop | SOL | DOWN | 0.65 | 0.78 | 1.01 |
| 12-06 09:01 | +20 | SOL | DOWN | 0.65 | 0.85 | 1.75 |
| 12-06 09:01 | +15 | SOL | DOWN | 0.65 | 0.85 | 1.75 |
| 12-06 09:01 | +10 | SOL | DOWN | 0.65 | 0.78 | 1.01 |
| 12-06 09:01 | +5 | SOL | DOWN | 0.65 | 0.71 | 0.29 |
| 12-06 09:01 | +10 stop | XRP | DOWN | 0.63 | 0.75 | 0.89 |
| 12-06 09:01 | +20 | XRP | DOWN | 0.63 | 0.87 | 2.15 |
| 12-06 09:01 | +15 | XRP | DOWN | 0.63 | 0.78 | 1.20 |

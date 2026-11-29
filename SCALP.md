# Range-Scalp Bot

*Updated Sun Nov 29 17:34 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 75687 | 66019 | 9668 (172) | 1 | $-20456.57 | -4.3% |
| **+10¢** | 56376 | 45094 | 11282 (218) | 1 | $-19041.04 | -5.4% |
| **+15¢** | 47200 | 35053 | 12147 (277) | 2 | $-17055.39 | -5.8% |
| **+20¢** | 42001 | 29221 | 12780 (346) | 2 | $-15368.70 | -5.8% |
| **+10¢ (15¢ stop)** | 92132 | 91908 | 224 (136) | 1 | $-34092.36 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 11-29 17:33 | +5 | ETH | UP | 0.67 | open |  |
| 11-29 17:30 | +10 stop | ETH | UP | 0.69 | open |  |
| 11-29 17:30 | +20 | ETH | UP | 0.69 | open |  |
| 11-29 17:30 | +15 | ETH | UP | 0.69 | open |  |
| 11-29 17:30 | +10 | ETH | UP | 0.69 | open |  |
| 11-29 17:30 | +5 | ETH | UP | 0.69 | 0.77 | 0.52 |
| 11-29 17:30 | +10 stop | ZEC | UP | 0.66 | 0.76 | 0.71 |
| 11-29 17:30 | +20 | ZEC | UP | 0.66 | open |  |
| 11-29 17:30 | +15 | ZEC | UP | 0.66 | open |  |
| 11-29 17:30 | +10 | ZEC | UP | 0.66 | 0.76 | 0.71 |
| 11-29 17:30 | +5 | ZEC | UP | 0.64 | 0.73 | 0.59 |
| 11-29 17:30 | +10 stop | NEAR | UP | 0.67 | 0.79 | 0.92 |
| 11-29 17:30 | +20 | NEAR | UP | 0.68 | 0.88 | 1.81 |
| 11-29 17:30 | +15 | NEAR | UP | 0.67 | 0.82 | 1.23 |
| 11-29 17:30 | +10 | NEAR | UP | 0.67 | 0.79 | 0.92 |
| 11-29 17:30 | +5 | NEAR | UP | 0.67 | 0.72 | 0.19 |
| 11-29 17:30 | +10 stop | DOGE | UP | 0.61 | 0.72 | 0.78 |
| 11-29 17:30 | +20 | DOGE | UP | 0.61 | 0.81 | 1.72 |
| 11-29 17:30 | +15 | DOGE | UP | 0.61 | 0.80 | 1.61 |
| 11-29 17:30 | +10 | DOGE | UP | 0.61 | 0.72 | 0.78 |
| 11-29 17:30 | +5 | DOGE | UP | 0.61 | 0.72 | 0.78 |
| 11-29 17:18 | +15 | NEAR | DOWN | 0.65 | 0.82 | 1.43 |
| 11-29 17:18 | +10 stop | NEAR | DOWN | 0.62 | 0.76 | 1.10 |
| 11-29 17:18 | +10 | NEAR | DOWN | 0.63 | 0.76 | 1.00 |
| 11-29 17:18 | +5 | NEAR | DOWN | 0.68 | 0.76 | 0.51 |
| 11-29 17:17 | +10 stop | ZEC | DOWN | 0.62 | 0.72 | 0.68 |
| 11-29 17:17 | +20 | ZEC | DOWN | 0.62 | 0.82 | 1.72 |
| 11-29 17:17 | +15 | ZEC | DOWN | 0.62 | 0.80 | 1.51 |
| 11-29 17:17 | +10 | ZEC | DOWN | 0.62 | 0.72 | 0.68 |
| 11-29 17:17 | +5 | ZEC | DOWN | 0.62 | 0.72 | 0.68 |
| 11-29 17:16 | +10 stop | NEAR | DOWN | 0.52 | 0.62 | 0.65 |
| 11-29 17:16 | +20 | NEAR | DOWN | 0.52 | 0.76 | 2.09 |
| 11-29 17:16 | +15 | NEAR | DOWN | 0.52 | 0.67 | 1.16 |
| 11-29 17:16 | +10 | NEAR | DOWN | 0.52 | 0.62 | 0.65 |
| 11-29 17:16 | +5 | NEAR | DOWN | 0.53 | 0.59 | 0.25 |
| 11-29 17:16 | +10 stop | HYPE | DOWN | 0.60 | 0.72 | 0.92 |
| 11-29 17:16 | +20 | HYPE | DOWN | 0.61 | 0.82 | 1.82 |
| 11-29 17:16 | +15 | HYPE | DOWN | 0.66 | 0.82 | 1.33 |
| 11-29 17:16 | +10 | HYPE | DOWN | 0.66 | 0.82 | 1.33 |
| 11-29 17:16 | +5 | HYPE | DOWN | 0.66 | 0.72 | 0.29 |

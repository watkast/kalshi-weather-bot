# Range-Scalp Bot

*Updated Sun Dec 06 08:04 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 80461 | 70175 | 10286 (183) | 4 | $-21871.35 | -4.3% |
| **+10¢** | 59823 | 47776 | 12047 (229) | 5 | $-20749.89 | -5.5% |
| **+15¢** | 50125 | 37159 | 12966 (290) | 5 | $-18696.13 | -5.9% |
| **+20¢** | 44617 | 30976 | 13641 (365) | 5 | $-16916.20 | -6.0% |
| **+10¢ (15¢ stop)** | 97764 | 97522 | 242 (145) | 2 | $-36131.09 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-06 08:03 | +10 stop | DOGE | UP | 0.66 | open |  |
| 12-06 08:03 | +10 stop | ZEC | UP | 0.54 | open |  |
| 12-06 08:02 | +5 | ZEC | UP | 0.65 | open |  |
| 12-06 08:02 | +10 stop | HYPE | UP | 0.64 | 0.46 | -2.15 |
| 12-06 08:02 | +10 | HYPE | UP | 0.63 | open |  |
| 12-06 08:02 | +5 | HYPE | UP | 0.63 | open |  |
| 12-06 08:02 | +5 | HYPE | DOWN | 0.45 | 0.66 | 1.76 |
| 12-06 08:01 | +10 stop | NEAR | UP | 0.59 | 0.76 | 1.42 |
| 12-06 08:01 | +20 | NEAR | UP | 0.58 | 0.85 | 2.43 |
| 12-06 08:01 | +15 | NEAR | UP | 0.58 | 0.76 | 1.49 |
| 12-06 08:01 | +10 | NEAR | UP | 0.58 | 0.76 | 1.49 |
| 12-06 08:01 | +5 | NEAR | UP | 0.58 | 0.65 | 0.36 |
| 12-06 08:01 | +10 stop | ZEC | DOWN | 0.55 | 0.38 | -2.05 |
| 12-06 08:01 | +20 | ZEC | DOWN | 0.56 | open |  |
| 12-06 08:01 | +15 | ZEC | DOWN | 0.56 | open |  |
| 12-06 08:01 | +10 | ZEC | DOWN | 0.56 | open |  |
| 12-06 08:01 | +5 | ZEC | DOWN | 0.55 | 0.60 | 0.15 |
| 12-06 08:01 | +10 stop | BNB | DOWN | 0.48 | 0.21 | -3.00 |
| 12-06 08:01 | +20 | BNB | DOWN | 0.47 | open |  |
| 12-06 08:01 | +15 | BNB | DOWN | 0.47 | open |  |
| 12-06 08:01 | +10 | BNB | DOWN | 0.47 | open |  |
| 12-06 08:01 | +5 | BNB | DOWN | 0.46 | 0.54 | 0.44 |
| 12-06 08:01 | +10 stop | DOGE | DOWN | 0.64 | 0.48 | -1.95 |
| 12-06 08:01 | +20 | DOGE | DOWN | 0.64 | open |  |
| 12-06 08:01 | +15 | DOGE | DOWN | 0.64 | open |  |
| 12-06 08:01 | +10 | DOGE | DOWN | 0.64 | open |  |
| 12-06 08:01 | +5 | DOGE | DOWN | 0.64 | open |  |
| 12-06 08:01 | +10 stop | SOL | DOWN | 0.58 | 0.42 | -1.96 |
| 12-06 08:01 | +20 | SOL | DOWN | 0.58 | open |  |
| 12-06 08:01 | +15 | SOL | DOWN | 0.58 | open |  |
| 12-06 08:01 | +10 | SOL | DOWN | 0.57 | open |  |
| 12-06 08:01 | +5 | SOL | DOWN | 0.57 | open |  |
| 12-06 08:01 | +10 stop | HYPE | DOWN | 0.51 | 0.66 | 1.16 |
| 12-06 08:01 | +20 | HYPE | DOWN | 0.51 | open |  |
| 12-06 08:01 | +15 | HYPE | DOWN | 0.51 | open |  |
| 12-06 08:01 | +10 | HYPE | DOWN | 0.51 | 0.66 | 1.13 |
| 12-06 08:01 | +5 | HYPE | DOWN | 0.51 | 0.58 | 0.31 |
| 12-06 07:58 | +10 stop | XRP | DOWN | 0.52 | 0.62 | 0.65 |
| 12-06 07:58 | +20 | XRP | DOWN | 0.52 | 0.80 | 2.50 |
| 12-06 07:58 | +15 | XRP | DOWN | 0.52 | 0.80 | 2.50 |

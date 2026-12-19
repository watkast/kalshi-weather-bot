# Range-Scalp Bot

*Updated Sat Dec 19 10:12 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 91442 | 79772 | 11670 (235) | 5 | $-24543.48 | -4.3% |
| **+10¢** | 67795 | 54146 | 13649 (292) | 6 | $-23078.03 | -5.4% |
| **+15¢** | 56755 | 42062 | 14693 (373) | 6 | $-20736.26 | -5.8% |
| **+20¢** | 50496 | 35053 | 15443 (457) | 6 | $-18580.59 | -5.9% |
| **+10¢ (15¢ stop)** | 110574 | 110264 | 310 (188) | 3 | $-40112.39 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-19 10:12 | +10 stop | ZEC | UP | 0.71 | open |  |
| 12-19 10:12 | +10 stop | DOGE | DOWN | 0.54 | open |  |
| 12-19 10:12 | +20 | DOGE | DOWN | 0.54 | open |  |
| 12-19 10:12 | +15 | DOGE | DOWN | 0.54 | open |  |
| 12-19 10:12 | +10 | DOGE | DOWN | 0.54 | open |  |
| 12-19 10:12 | +5 | DOGE | DOWN | 0.54 | 0.63 | 0.55 |
| 12-19 10:12 | +10 stop | ETH | UP | 0.62 | open |  |
| 12-19 10:12 | +10 | ETH | UP | 0.62 | open |  |
| 12-19 10:12 | +5 | ETH | UP | 0.62 | open |  |
| 12-19 10:07 | +10 stop | XRP | UP | 0.53 | 0.64 | 0.75 |
| 12-19 10:06 | +10 stop | ZEC | UP | 0.65 | 0.75 | 0.70 |
| 12-19 10:05 | +10 stop | ZEC | DOWN | 0.60 | 0.45 | -1.85 |
| 12-19 10:05 | +10 stop | HYPE | UP | 0.69 | 0.79 | 0.76 |
| 12-19 10:04 | +5 | ETH | DOWN | 0.65 | 0.70 | 0.19 |
| 12-19 10:04 | +10 stop | ZEC | DOWN | 0.64 | 0.48 | -1.95 |
| 12-19 10:04 | +10 | ZEC | DOWN | 0.64 | open |  |
| 12-19 10:04 | +5 | ZEC | DOWN | 0.64 | open |  |
| 12-19 10:04 | +10 stop | HYPE | DOWN | 0.54 | 0.38 | -1.95 |
| 12-19 10:04 | +20 | HYPE | DOWN | 0.54 | open |  |
| 12-19 10:04 | +15 | HYPE | DOWN | 0.54 | open |  |
| 12-19 10:04 | +10 | HYPE | DOWN | 0.54 | open |  |
| 12-19 10:04 | +5 | HYPE | DOWN | 0.54 | open |  |
| 12-19 10:02 | +5 | XRP | DOWN | 0.66 | open |  |
| 12-19 10:01 | +10 stop | XRP | DOWN | 0.62 | 0.40 | -2.54 |
| 12-19 10:01 | +20 | XRP | DOWN | 0.62 | open |  |
| 12-19 10:01 | +15 | XRP | DOWN | 0.62 | open |  |
| 12-19 10:01 | +10 | XRP | DOWN | 0.63 | open |  |
| 12-19 10:01 | +5 | XRP | DOWN | 0.63 | 0.68 | 0.17 |
| 12-19 10:01 | +10 stop | NEAR | DOWN | 0.54 | 0.36 | -2.15 |
| 12-19 10:01 | +20 | NEAR | DOWN | 0.55 | open |  |
| 12-19 10:01 | +15 | NEAR | DOWN | 0.55 | open |  |
| 12-19 10:01 | +10 | NEAR | DOWN | 0.55 | open |  |
| 12-19 10:01 | +5 | NEAR | DOWN | 0.55 | open |  |
| 12-19 10:01 | +10 stop | ZEC | DOWN | 0.67 | 0.78 | 0.81 |
| 12-19 10:01 | +20 | ZEC | DOWN | 0.67 | open |  |
| 12-19 10:01 | +15 | ZEC | DOWN | 0.67 | open |  |
| 12-19 10:01 | +10 | ZEC | DOWN | 0.67 | 0.78 | 0.81 |
| 12-19 10:01 | +5 | ZEC | DOWN | 0.67 | 0.75 | 0.50 |
| 12-19 10:01 | +10 stop | SOL | DOWN | 0.69 | 0.82 | 1.04 |
| 12-19 10:01 | +20 | SOL | DOWN | 0.69 | 0.89 | 1.78 |

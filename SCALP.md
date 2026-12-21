# Range-Scalp Bot

*Updated Mon Dec 21 08:08 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 94526 | 82453 | 12073 (246) | 2 | $-25377.33 | -4.3% |
| **+10¢** | 70038 | 55914 | 14124 (303) | 3 | $-24009.82 | -5.5% |
| **+15¢** | 58605 | 43416 | 15189 (385) | 5 | $-21501.87 | -5.9% |
| **+20¢** | 52136 | 36165 | 15971 (471) | 5 | $-19350.51 | -5.9% |
| **+10¢ (15¢ stop)** | 114207 | 113879 | 328 (198) | 3 | $-41293.05 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-21 08:08 | +10 stop | DOGE | DOWN | 0.66 | open |  |
| 12-21 08:08 | +15 | DOGE | DOWN | 0.66 | open |  |
| 12-21 08:08 | +10 | DOGE | DOWN | 0.66 | open |  |
| 12-21 08:08 | +5 | DOGE | DOWN | 0.66 | open |  |
| 12-21 08:06 | +10 stop | DOGE | DOWN | 0.59 | 0.71 | 0.88 |
| 12-21 08:06 | +10 stop | ZEC | DOWN | 0.70 | 0.80 | 0.73 |
| 12-21 08:06 | +5 | ZEC | DOWN | 0.70 | 0.79 | 0.63 |
| 12-21 08:05 | +10 stop | NEAR | DOWN | 0.70 | 0.81 | 0.84 |
| 12-21 08:05 | +5 | NEAR | DOWN | 0.70 | 0.76 | 0.32 |
| 12-21 08:05 | +10 stop | HYPE | DOWN | 0.68 | 0.78 | 0.71 |
| 12-21 08:05 | +20 | HYPE | DOWN | 0.69 | open |  |
| 12-21 08:05 | +15 | HYPE | DOWN | 0.70 | open |  |
| 12-21 08:05 | +10 | HYPE | DOWN | 0.70 | 0.80 | 0.76 |
| 12-21 08:05 | +5 | HYPE | DOWN | 0.70 | 0.77 | 0.45 |
| 12-21 08:05 | +5 | ZEC | DOWN | 0.62 | 0.69 | 0.38 |
| 12-21 08:05 | +10 stop | BNB | DOWN | 0.62 | 0.77 | 1.20 |
| 12-21 08:05 | +10 | BNB | DOWN | 0.62 | 0.77 | 1.20 |
| 12-21 08:05 | +5 | BNB | DOWN | 0.62 | 0.69 | 0.38 |
| 12-21 08:04 | +10 | BTC | DOWN | 0.66 | 0.76 | 0.71 |
| 12-21 08:04 | +5 | BTC | DOWN | 0.66 | 0.75 | 0.60 |
| 12-21 08:04 | +10 stop | BTC | DOWN | 0.71 | open |  |
| 12-21 08:04 | +10 stop | NEAR | UP | 0.53 | 0.33 | -2.34 |
| 12-21 08:04 | +5 | SOL | DOWN | 0.66 | open |  |
| 12-21 08:04 | +10 stop | ZEC | UP | 0.47 | 0.30 | -2.03 |
| 12-21 08:04 | +20 | ZEC | UP | 0.47 | open |  |
| 12-21 08:04 | +15 | ZEC | UP | 0.47 | open |  |
| 12-21 08:04 | +10 | ZEC | UP | 0.47 | open |  |
| 12-21 08:04 | +5 | ZEC | UP | 0.47 | 0.54 | 0.34 |
| 12-21 08:03 | +10 stop | DOGE | UP | 0.64 | 0.48 | -1.95 |
| 12-21 08:02 | +10 stop | NEAR | DOWN | 0.61 | 0.44 | -2.05 |
| 12-21 08:02 | +20 | NEAR | DOWN | 0.61 | 0.81 | 1.72 |
| 12-21 08:02 | +15 | NEAR | DOWN | 0.61 | 0.76 | 1.20 |
| 12-21 08:02 | +10 | NEAR | DOWN | 0.61 | 0.74 | 0.99 |
| 12-21 08:02 | +5 | NEAR | DOWN | 0.61 | 0.66 | 0.17 |
| 12-21 08:01 | +10 stop | DOGE | DOWN | 0.56 | 0.41 | -1.85 |
| 12-21 08:01 | +20 | DOGE | DOWN | 0.56 | open |  |
| 12-21 08:01 | +15 | DOGE | DOWN | 0.56 | 0.71 | 1.17 |
| 12-21 08:01 | +10 | DOGE | DOWN | 0.56 | 0.67 | 0.76 |
| 12-21 08:01 | +5 | DOGE | DOWN | 0.56 | 0.67 | 0.76 |
| 12-21 08:01 | +10 stop | SOL | DOWN | 0.65 | open |  |

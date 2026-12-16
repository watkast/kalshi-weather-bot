# Range-Scalp Bot

*Updated Wed Dec 16 04:11 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 86874 | 75760 | 11114 (218) | 2 | $-23545.97 | -4.3% |
| **+10¢** | 64489 | 51487 | 13002 (272) | 3 | $-22206.96 | -5.5% |
| **+15¢** | 53985 | 39986 | 13999 (346) | 4 | $-20056.49 | -5.9% |
| **+20¢** | 48043 | 33318 | 14725 (426) | 4 | $-18116.81 | -6.0% |
| **+10¢ (15¢ stop)** | 105276 | 104984 | 292 (177) | 1 | $-38504.49 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-16 04:11 | +10 stop | DOGE | UP | 0.55 | open |  |
| 12-16 04:11 | +20 | DOGE | UP | 0.55 | open |  |
| 12-16 04:11 | +15 | DOGE | UP | 0.55 | open |  |
| 12-16 04:11 | +10 | DOGE | UP | 0.55 | open |  |
| 12-16 04:11 | +5 | DOGE | UP | 0.55 | open |  |
| 12-16 04:09 | +5 | ZEC | UP | 0.48 | 0.54 | 0.24 |
| 12-16 04:08 | +10 stop | NEAR | DOWN | 0.66 | 0.78 | 0.91 |
| 12-16 04:08 | +10 stop | ZEC | UP | 0.54 | 0.37 | -2.05 |
| 12-16 04:07 | +5 | ZEC | UP | 0.52 | 0.58 | 0.24 |
| 12-16 04:07 | +10 stop | NEAR | UP | 0.69 | 0.52 | -1.99 |
| 12-16 04:07 | +10 | NEAR | UP | 0.69 | open |  |
| 12-16 04:07 | +5 | NEAR | UP | 0.69 | open |  |
| 12-16 04:06 | +10 stop | ZEC | UP | 0.65 | 0.47 | -2.14 |
| 12-16 04:06 | +20 | ZEC | UP | 0.66 | open |  |
| 12-16 04:06 | +15 | ZEC | UP | 0.66 | open |  |
| 12-16 04:06 | +10 | ZEC | UP | 0.66 | open |  |
| 12-16 04:06 | +5 | ZEC | UP | 0.66 | 0.73 | 0.41 |
| 12-16 04:06 | +10 stop | HYPE | UP | 0.70 | 0.83 | 1.05 |
| 12-16 04:06 | +20 | HYPE | UP | 0.70 | open |  |
| 12-16 04:06 | +15 | HYPE | UP | 0.70 | open |  |
| 12-16 04:06 | +10 | HYPE | UP | 0.70 | 0.83 | 1.05 |
| 12-16 04:06 | +5 | HYPE | UP | 0.71 | 0.79 | 0.55 |
| 12-16 04:05 | +10 stop | NEAR | UP | 0.64 | 0.74 | 0.69 |
| 12-16 04:05 | +20 | NEAR | UP | 0.64 | open |  |
| 12-16 04:05 | +15 | NEAR | UP | 0.64 | open |  |
| 12-16 04:05 | +10 | NEAR | UP | 0.64 | 0.74 | 0.69 |
| 12-16 04:05 | +5 | NEAR | UP | 0.65 | 0.74 | 0.60 |
| 12-15 13:32 | +10 stop | NEAR | DOWN | 0.68 | yes | -6.96 |
| 12-15 13:32 | +20 | NEAR | DOWN | 0.68 | yes | -6.96 |
| 12-15 13:32 | +15 | NEAR | DOWN | 0.68 | yes | -6.96 |
| 12-15 13:32 | +10 | NEAR | DOWN | 0.68 | yes | -6.96 |
| 12-15 13:32 | +5 | NEAR | DOWN | 0.67 | yes | -6.86 |
| 12-15 13:32 | +10 stop | BTC | DOWN | 0.71 | yes | -7.25 |
| 12-15 13:32 | +20 | BTC | DOWN | 0.71 | yes | -7.25 |
| 12-15 13:32 | +15 | BTC | DOWN | 0.71 | yes | -7.25 |
| 12-15 13:32 | +10 | BTC | DOWN | 0.71 | yes | -7.25 |
| 12-15 13:32 | +5 | BTC | DOWN | 0.71 | yes | -7.25 |
| 12-15 13:32 | +10 stop | HYPE | DOWN | 0.71 | 0.82 | 0.84 |
| 12-15 13:32 | +20 | HYPE | DOWN | 0.71 | no | 2.75 |
| 12-15 13:32 | +15 | HYPE | DOWN | 0.71 | no | 2.75 |

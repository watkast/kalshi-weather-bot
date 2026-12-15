# Range-Scalp Bot

*Updated Tue Dec 15 11:28 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 86733 | 75648 | 11085 (217) | 4 | $-23440.01 | -4.3% |
| **+10¢** | 64388 | 51420 | 12968 (271) | 3 | $-22084.81 | -5.5% |
| **+15¢** | 53897 | 39931 | 13966 (343) | 4 | $-19974.07 | -5.9% |
| **+20¢** | 47961 | 33269 | 14692 (422) | 4 | $-18057.03 | -6.0% |
| **+10¢ (15¢ stop)** | 105112 | 104824 | 288 (175) | 0 | $-38413.50 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-15 11:28 | +5 | NEAR | DOWN | 0.70 | open |  |
| 12-15 11:28 | +10 stop | NEAR | DOWN | 0.71 | 0.51 | -2.32 |
| 12-15 11:28 | +10 | NEAR | DOWN | 0.70 | open |  |
| 12-15 11:27 | +10 stop | DOGE | DOWN | 0.71 | 0.45 | -2.93 |
| 12-15 11:25 | +10 stop | ZEC | UP | 0.61 | 0.81 | 1.72 |
| 12-15 11:25 | +10 stop | HYPE | DOWN | 0.65 | 0.78 | 1.01 |
| 12-15 11:25 | +20 | HYPE | DOWN | 0.65 | open |  |
| 12-15 11:25 | +15 | HYPE | DOWN | 0.64 | open |  |
| 12-15 11:25 | +10 | HYPE | DOWN | 0.64 | 0.78 | 1.08 |
| 12-15 11:25 | +5 | HYPE | DOWN | 0.65 | 0.73 | 0.50 |
| 12-15 11:24 | +10 stop | ZEC | DOWN | 0.66 | 0.50 | -1.94 |
| 12-15 11:24 | +5 | ZEC | DOWN | 0.66 | open |  |
| 12-15 11:23 | +5 | ZEC | UP | 0.54 | 0.64 | 0.65 |
| 12-15 11:22 | +5 | ZEC | UP | 0.50 | 0.60 | 0.65 |
| 12-15 11:22 | +10 stop | XRP | DOWN | 0.56 | 0.74 | 1.48 |
| 12-15 11:22 | +5 | ZEC | UP | 0.52 | 0.64 | 0.85 |
| 12-15 11:20 | +10 stop | BNB | DOWN | 0.54 | 0.69 | 1.17 |
| 12-15 11:20 | +10 stop | DOGE | DOWN | 0.63 | 0.74 | 0.81 |
| 12-15 11:20 | +10 stop | ZEC | UP | 0.66 | 0.46 | -2.34 |
| 12-15 11:20 | +10 stop | NEAR | UP | 0.51 | 0.25 | -2.92 |
| 12-15 11:20 | +10 stop | XRP | UP | 0.64 | 0.48 | -1.95 |
| 12-15 11:20 | +5 | ETH | DOWN | 0.54 | 0.61 | 0.35 |
| 12-15 11:19 | +10 stop | SOL | DOWN | 0.65 | 0.75 | 0.70 |
| 12-15 11:19 | +10 | SOL | DOWN | 0.65 | 0.75 | 0.70 |
| 12-15 11:19 | +10 stop | DOGE | DOWN | 0.70 | 0.50 | -2.33 |
| 12-15 11:19 | +10 stop | ZEC | DOWN | 0.55 | 0.30 | -2.83 |
| 12-15 11:19 | +5 | SOL | DOWN | 0.66 | 0.74 | 0.50 |
| 12-15 11:18 | +10 stop | XRP | DOWN | 0.59 | 0.34 | -2.83 |
| 12-15 11:18 | +20 | XRP | DOWN | 0.59 | 0.80 | 1.81 |
| 12-15 11:18 | +15 | XRP | DOWN | 0.59 | 0.74 | 1.19 |
| 12-15 11:18 | +10 | XRP | DOWN | 0.59 | 0.74 | 1.19 |
| 12-15 11:18 | +5 | XRP | DOWN | 0.59 | 0.74 | 1.19 |
| 12-15 11:18 | +10 stop | NEAR | DOWN | 0.62 | 0.43 | -2.25 |
| 12-15 11:18 | +5 | NEAR | DOWN | 0.65 | 0.74 | 0.60 |
| 12-15 11:18 | +10 stop | BNB | DOWN | 0.67 | 0.52 | -1.84 |
| 12-15 11:18 | +20 | BNB | DOWN | 0.67 | 0.92 | 2.27 |
| 12-15 11:18 | +15 | BNB | DOWN | 0.67 | 0.83 | 1.34 |
| 12-15 11:18 | +10 | BNB | DOWN | 0.67 | 0.83 | 1.34 |
| 12-15 11:18 | +5 | BNB | DOWN | 0.67 | 0.74 | 0.40 |
| 12-15 11:17 | +10 stop | ETH | DOWN | 0.68 | 0.81 | 1.03 |

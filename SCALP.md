# Range-Scalp Bot

*Updated Wed Dec 23 08:26 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 97193 | 84779 | 12414 (251) | 3 | $-26201.32 | -4.3% |
| **+10¢** | 71942 | 57416 | 14526 (307) | 5 | $-24847.91 | -5.5% |
| **+15¢** | 60223 | 44597 | 15626 (391) | 5 | $-22290.93 | -5.9% |
| **+20¢** | 53552 | 37116 | 16436 (483) | 5 | $-20115.11 | -6.0% |
| **+10¢ (15¢ stop)** | 117259 | 116917 | 342 (203) | 2 | $-42278.62 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-23 08:25 | +5 | BTC | DOWN | 0.62 | open |  |
| 12-23 08:24 | +5 | BTC | DOWN | 0.53 | 0.63 | 0.65 |
| 12-23 08:24 | +5 | NEAR | UP | 0.66 | 0.71 | 0.19 |
| 12-23 08:23 | +10 stop | BNB | UP | 0.70 | 0.83 | 1.05 |
| 12-23 08:23 | +10 stop | BTC | DOWN | 0.58 | open |  |
| 12-23 08:23 | +20 | BTC | DOWN | 0.58 | open |  |
| 12-23 08:23 | +15 | BTC | DOWN | 0.59 | open |  |
| 12-23 08:23 | +10 | BTC | DOWN | 0.59 | open |  |
| 12-23 08:23 | +5 | BTC | DOWN | 0.59 | 0.64 | 0.16 |
| 12-23 08:23 | +5 | BNB | UP | 0.68 | 0.75 | 0.40 |
| 12-23 08:23 | +10 stop | NEAR | DOWN | 0.51 | 0.29 | -2.53 |
| 12-23 08:23 | +20 | NEAR | DOWN | 0.51 | open |  |
| 12-23 08:23 | +15 | NEAR | DOWN | 0.52 | open |  |
| 12-23 08:23 | +10 | NEAR | DOWN | 0.52 | open |  |
| 12-23 08:23 | +5 | NEAR | DOWN | 0.52 | 0.58 | 0.25 |
| 12-23 08:23 | +10 stop | ZEC | UP | 0.68 | open |  |
| 12-23 08:22 | +10 | ZEC | DOWN | 0.59 | open |  |
| 12-23 08:22 | +10 stop | SOL | DOWN | 0.49 | 0.59 | 0.65 |
| 12-23 08:22 | +10 stop | ZEC | DOWN | 0.66 | 0.44 | -2.54 |
| 12-23 08:22 | +10 stop | DOGE | DOWN | 0.63 | 0.42 | -2.45 |
| 12-23 08:21 | +10 stop | BNB | DOWN | 0.63 | 0.43 | -2.35 |
| 12-23 08:21 | +15 | BNB | DOWN | 0.63 | open |  |
| 12-23 08:21 | +10 | BNB | DOWN | 0.63 | open |  |
| 12-23 08:21 | +5 | BNB | DOWN | 0.63 | 0.69 | 0.28 |
| 12-23 08:21 | +5 | HYPE | UP | 0.66 | 0.72 | 0.29 |
| 12-23 08:20 | +10 stop | BNB | DOWN | 0.54 | 0.69 | 1.19 |
| 12-23 08:20 | +5 | BNB | DOWN | 0.54 | 0.69 | 1.19 |
| 12-23 08:20 | +10 stop | ZEC | UP | 0.50 | 0.34 | -1.94 |
| 12-23 08:20 | +10 stop | HYPE | UP | 0.59 | 0.72 | 0.98 |
| 12-23 08:20 | +5 | HYPE | UP | 0.59 | 0.66 | 0.37 |
| 12-23 08:19 | +10 stop | DOGE | UP | 0.54 | 0.33 | -2.44 |
| 12-23 08:19 | +10 | DOGE | UP | 0.54 | 0.65 | 0.76 |
| 12-23 08:19 | +10 stop | BNB | UP | 0.56 | 0.37 | -2.25 |
| 12-23 08:19 | +5 | DOGE | UP | 0.57 | 0.65 | 0.46 |
| 12-23 08:19 | +10 stop | SOL | UP | 0.60 | 0.38 | -2.54 |
| 12-23 08:19 | +10 stop | XRP | DOWN | 0.67 | 0.78 | 0.81 |
| 12-23 08:19 | +20 | XRP | DOWN | 0.67 | 0.87 | 1.76 |
| 12-23 08:19 | +15 | XRP | DOWN | 0.68 | 0.83 | 1.24 |
| 12-23 08:19 | +10 | XRP | DOWN | 0.68 | 0.78 | 0.71 |
| 12-23 08:19 | +5 | XRP | DOWN | 0.68 | 0.73 | 0.21 |

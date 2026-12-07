# Range-Scalp Bot

*Updated Mon Dec 07 01:22 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 81145 | 70780 | 10365 (187) | 1 | $-21980.36 | -4.3% |
| **+10¢** | 60326 | 48189 | 12137 (233) | 1 | $-20841.21 | -5.5% |
| **+15¢** | 50549 | 37483 | 13066 (295) | 1 | $-18772.16 | -5.9% |
| **+20¢** | 44992 | 31247 | 13745 (369) | 1 | $-16965.93 | -6.0% |
| **+10¢ (15¢ stop)** | 98544 | 98295 | 249 (149) | 1 | $-36311.40 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-07 01:22 | +10 stop | ZEC | DOWN | 0.62 | open |  |
| 12-07 01:16 | +10 stop | ZEC | UP | 0.71 | 0.53 | -2.13 |
| 12-07 01:16 | +20 | ZEC | UP | 0.71 | open |  |
| 12-07 01:16 | +15 | ZEC | UP | 0.71 | open |  |
| 12-07 01:16 | +10 | ZEC | UP | 0.71 | open |  |
| 12-07 01:16 | +5 | ZEC | UP | 0.70 | open |  |
| 12-07 01:12 | +10 stop | ZEC | UP | 0.57 | 0.68 | 0.76 |
| 12-07 01:12 | +15 | ZEC | UP | 0.57 | no | -5.88 |
| 12-07 01:12 | +10 | ZEC | UP | 0.58 | 0.68 | 0.66 |
| 12-07 01:12 | +5 | ZEC | UP | 0.58 | 0.68 | 0.66 |
| 12-07 01:06 | +10 stop | ZEC | DOWN | 0.62 | 0.80 | 1.51 |
| 12-07 01:06 | +10 | ZEC | DOWN | 0.62 | 0.80 | 1.51 |
| 12-07 01:06 | +5 | ZEC | DOWN | 0.63 | 0.70 | 0.38 |
| 12-07 01:02 | +10 stop | DOGE | DOWN | 0.64 | 0.74 | 0.69 |
| 12-07 01:02 | +20 | DOGE | DOWN | 0.64 | 0.87 | 2.05 |
| 12-07 01:02 | +15 | DOGE | DOWN | 0.64 | 0.80 | 1.31 |
| 12-07 01:02 | +10 | DOGE | DOWN | 0.64 | 0.74 | 0.69 |
| 12-07 01:02 | +5 | DOGE | DOWN | 0.64 | 0.69 | 0.18 |
| 12-07 01:02 | +5 | XRP | DOWN | 0.67 | 0.72 | 0.19 |
| 12-07 01:01 | +10 stop | BTC | DOWN | 0.65 | 0.77 | 0.91 |
| 12-07 01:01 | +20 | BTC | DOWN | 0.65 | 0.85 | 1.75 |
| 12-07 01:01 | +15 | BTC | DOWN | 0.66 | 0.83 | 1.44 |
| 12-07 01:01 | +10 | BTC | DOWN | 0.66 | 0.77 | 0.81 |
| 12-07 01:01 | +5 | BTC | DOWN | 0.64 | 0.69 | 0.18 |
| 12-07 01:01 | +10 stop | ETH | DOWN | 0.66 | 0.79 | 1.02 |
| 12-07 01:01 | +20 | ETH | DOWN | 0.66 | 0.86 | 1.75 |
| 12-07 01:01 | +15 | ETH | DOWN | 0.66 | 0.86 | 1.75 |
| 12-07 01:01 | +10 | ETH | DOWN | 0.66 | 0.79 | 1.02 |
| 12-07 01:01 | +5 | ETH | DOWN | 0.66 | 0.74 | 0.50 |
| 12-07 01:01 | +10 stop | SOL | DOWN | 0.70 | 0.83 | 1.05 |
| 12-07 01:01 | +20 | SOL | DOWN | 0.70 | 0.91 | 1.88 |
| 12-07 01:01 | +15 | SOL | DOWN | 0.71 | 0.89 | 1.58 |
| 12-07 01:01 | +10 | SOL | DOWN | 0.70 | 0.83 | 1.05 |
| 12-07 01:01 | +5 | SOL | DOWN | 0.70 | 0.75 | 0.21 |
| 12-07 01:01 | +10 stop | ZEC | DOWN | 0.67 | 0.77 | 0.71 |
| 12-07 01:01 | +20 | ZEC | DOWN | 0.67 | 0.92 | 2.29 |
| 12-07 01:01 | +15 | ZEC | DOWN | 0.67 | 0.82 | 1.23 |
| 12-07 01:01 | +10 | ZEC | DOWN | 0.67 | 0.77 | 0.71 |
| 12-07 01:01 | +5 | ZEC | DOWN | 0.66 | 0.72 | 0.29 |
| 12-07 01:01 | +10 stop | XRP | DOWN | 0.69 | 0.81 | 0.94 |

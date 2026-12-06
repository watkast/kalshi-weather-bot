# Range-Scalp Bot

*Updated Sun Dec 06 08:44 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 80518 | 70226 | 10292 (183) | 2 | $-21875.56 | -4.3% |
| **+10¢** | 59862 | 47809 | 12053 (229) | 3 | $-20751.59 | -5.5% |
| **+15¢** | 50159 | 37188 | 12971 (290) | 3 | $-18683.55 | -5.9% |
| **+20¢** | 44644 | 30997 | 13647 (365) | 5 | $-16909.06 | -6.0% |
| **+10¢ (15¢ stop)** | 97837 | 97595 | 242 (145) | 0 | $-36180.28 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-06 08:43 | +10 stop | BTC | DOWN | 0.71 | 0.21 | -5.27 |
| 12-06 08:41 | +5 | SOL | DOWN | 0.71 | 0.79 | 0.53 |
| 12-06 08:41 | +10 stop | XRP | DOWN | 0.64 | 0.76 | 0.90 |
| 12-06 08:41 | +15 | XRP | DOWN | 0.65 | 0.84 | 1.64 |
| 12-06 08:41 | +10 | XRP | DOWN | 0.65 | 0.76 | 0.81 |
| 12-06 08:41 | +5 | XRP | DOWN | 0.65 | 0.71 | 0.29 |
| 12-06 08:41 | +5 | ZEC | DOWN | 0.64 | 0.73 | 0.59 |
| 12-06 08:40 | +10 stop | ETH | UP | 0.59 | 0.42 | -2.05 |
| 12-06 08:40 | +10 | ETH | UP | 0.59 | 0.93 | 3.18 |
| 12-06 08:40 | +5 | ETH | UP | 0.59 | 0.93 | 3.18 |
| 12-06 08:40 | +10 stop | HYPE | UP | 0.71 | 0.81 | 0.74 |
| 12-06 08:40 | +10 stop | BTC | UP | 0.46 | 0.57 | 0.74 |
| 12-06 08:40 | +5 | BTC | UP | 0.64 | 0.78 | 1.10 |
| 12-06 08:40 | +10 stop | SOL | UP | 0.57 | 0.33 | -2.74 |
| 12-06 08:40 | +20 | SOL | UP | 0.57 | open |  |
| 12-06 08:40 | +15 | SOL | UP | 0.57 | open |  |
| 12-06 08:40 | +10 | SOL | UP | 0.57 | open |  |
| 12-06 08:40 | +5 | SOL | UP | 0.57 | 0.65 | 0.46 |
| 12-06 08:39 | +10 stop | XRP | DOWN | 0.40 | 0.57 | 1.35 |
| 12-06 08:39 | +15 | XRP | DOWN | 0.38 | 0.57 | 1.55 |
| 12-06 08:39 | +10 | XRP | DOWN | 0.39 | 0.57 | 1.45 |
| 12-06 08:39 | +5 | XRP | DOWN | 0.40 | 0.57 | 1.35 |
| 12-06 08:39 | +10 stop | NEAR | UP | 0.62 | 0.82 | 1.72 |
| 12-06 08:39 | +15 | NEAR | UP | 0.62 | 0.82 | 1.72 |
| 12-06 08:39 | +10 | NEAR | UP | 0.62 | 0.82 | 1.72 |
| 12-06 08:39 | +5 | NEAR | UP | 0.62 | 0.82 | 1.72 |
| 12-06 08:39 | +10 stop | ZEC | DOWN | 0.54 | 0.73 | 1.58 |
| 12-06 08:39 | +10 | ZEC | DOWN | 0.54 | 0.73 | 1.58 |
| 12-06 08:39 | +5 | ZEC | DOWN | 0.54 | 0.59 | 0.15 |
| 12-06 08:39 | +10 stop | BTC | DOWN | 0.55 | 0.31 | -2.73 |
| 12-06 08:39 | +20 | BTC | DOWN | 0.55 | open |  |
| 12-06 08:39 | +15 | BTC | DOWN | 0.55 | 0.72 | 1.37 |
| 12-06 08:39 | +10 | BTC | DOWN | 0.55 | 0.67 | 0.86 |
| 12-06 08:39 | +5 | BTC | DOWN | 0.55 | 0.60 | 0.15 |
| 12-06 08:39 | +10 stop | ETH | DOWN | 0.57 | 0.29 | -3.13 |
| 12-06 08:38 | +5 | DOGE | UP | 0.55 | 0.71 | 1.27 |
| 12-06 08:37 | +5 | DOGE | DOWN | 0.47 | 0.61 | 1.05 |
| 12-06 08:37 | +5 | ZEC | DOWN | 0.64 | 0.74 | 0.69 |
| 12-06 08:37 | +10 stop | HYPE | DOWN | 0.65 | 0.50 | -1.88 |
| 12-06 08:37 | +5 | HYPE | DOWN | 0.65 | open |  |

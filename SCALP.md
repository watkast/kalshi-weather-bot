# Range-Scalp Bot

*Updated Sun Dec 20 07:38 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 92880 | 81021 | 11859 (241) | 6 | $-24935.44 | -4.3% |
| **+10¢** | 68858 | 54984 | 13874 (298) | 7 | $-23533.61 | -5.4% |
| **+15¢** | 57633 | 42701 | 14932 (381) | 7 | $-21110.83 | -5.8% |
| **+20¢** | 51264 | 35565 | 15699 (465) | 7 | $-19016.40 | -5.9% |
| **+10¢ (15¢ stop)** | 112300 | 111977 | 323 (194) | 5 | $-40659.46 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-20 07:38 | +5 | BTC | DOWN | 0.44 | 0.58 | 1.04 |
| 12-20 07:37 | +10 stop | NEAR | DOWN | 0.59 | open |  |
| 12-20 07:37 | +10 stop | XRP | DOWN | 0.54 | open |  |
| 12-20 07:36 | +10 stop | HYPE | DOWN | 0.66 | 0.83 | 1.44 |
| 12-20 07:36 | +10 | HYPE | DOWN | 0.66 | 0.83 | 1.44 |
| 12-20 07:36 | +5 | HYPE | DOWN | 0.66 | 0.83 | 1.44 |
| 12-20 07:35 | +5 | DOGE | UP | 0.59 | open |  |
| 12-20 07:35 | +10 stop | BNB | DOWN | 0.61 | 0.79 | 1.51 |
| 12-20 07:35 | +10 | BNB | DOWN | 0.61 | 0.79 | 1.51 |
| 12-20 07:34 | +10 stop | ZEC | DOWN | 0.60 | open |  |
| 12-20 07:34 | +10 stop | SOL | UP | 0.64 | 0.74 | 0.69 |
| 12-20 07:34 | +10 stop | DOGE | UP | 0.56 | open |  |
| 12-20 07:34 | +5 | DOGE | UP | 0.56 | 0.63 | 0.36 |
| 12-20 07:34 | +5 | BNB | DOWN | 0.68 | 0.79 | 0.82 |
| 12-20 07:33 | +10 stop | NEAR | UP | 0.63 | 0.48 | -1.85 |
| 12-20 07:33 | +5 | ZEC | UP | 0.59 | open |  |
| 12-20 07:33 | +5 | BNB | DOWN | 0.61 | 0.67 | 0.27 |
| 12-20 07:33 | +10 stop | ETH | UP | 0.70 | 0.55 | -1.83 |
| 12-20 07:33 | +5 | ETH | UP | 0.70 | open |  |
| 12-20 07:33 | +5 | XRP | UP | 0.62 | open |  |
| 12-20 07:33 | +5 | ZEC | UP | 0.54 | 0.60 | 0.25 |
| 12-20 07:33 | +5 | XRP | UP | 0.53 | 0.60 | 0.35 |
| 12-20 07:33 | +10 stop | DOGE | UP | 0.57 | 0.67 | 0.66 |
| 12-20 07:33 | +5 | DOGE | UP | 0.57 | 0.67 | 0.66 |
| 12-20 07:33 | +10 stop | SOL | UP | 0.53 | 0.65 | 0.86 |
| 12-20 07:32 | +5 | ZEC | UP | 0.64 | 0.69 | 0.18 |
| 12-20 07:32 | +10 stop | HYPE | UP | 0.53 | 0.28 | -2.83 |
| 12-20 07:32 | +5 | BNB | DOWN | 0.50 | 0.66 | 1.26 |
| 12-20 07:31 | +5 | ETH | UP | 0.59 | 0.67 | 0.47 |
| 12-20 07:31 | +5 | XRP | UP | 0.55 | 0.61 | 0.25 |
| 12-20 07:31 | +5 | DOGE | UP | 0.54 | 0.60 | 0.25 |
| 12-20 07:31 | +10 stop | ZEC | UP | 0.61 | 0.45 | -1.95 |
| 12-20 07:31 | +20 | ZEC | UP | 0.61 | open |  |
| 12-20 07:31 | +15 | ZEC | UP | 0.61 | open |  |
| 12-20 07:31 | +10 | ZEC | UP | 0.61 | open |  |
| 12-20 07:31 | +5 | ZEC | UP | 0.61 | 0.67 | 0.27 |
| 12-20 07:31 | +5 | BNB | DOWN | 0.53 | 0.58 | 0.14 |
| 12-20 07:31 | +5 | SOL | DOWN | 0.58 | open |  |
| 12-20 07:30 | +10 stop | ETH | DOWN | 0.52 | 0.32 | -2.34 |
| 12-20 07:30 | +20 | ETH | DOWN | 0.52 | open |  |

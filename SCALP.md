# Range-Scalp Bot

*Updated Sun Dec 20 08:29 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 92936 | 81069 | 11867 (241) | 2 | $-24957.72 | -4.3% |
| **+10¢** | 68905 | 55020 | 13885 (298) | 2 | $-23556.58 | -5.4% |
| **+15¢** | 57671 | 42726 | 14945 (381) | 2 | $-21148.05 | -5.8% |
| **+20¢** | 51298 | 35585 | 15713 (465) | 2 | $-19057.93 | -5.9% |
| **+10¢ (15¢ stop)** | 112362 | 112039 | 323 (194) | 0 | $-40656.51 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-20 08:26 | +10 stop | ZEC | DOWN | 0.71 | 0.43 | -3.13 |
| 12-20 08:26 | +20 | ZEC | DOWN | 0.71 | open |  |
| 12-20 08:26 | +15 | ZEC | DOWN | 0.71 | open |  |
| 12-20 08:26 | +10 | ZEC | DOWN | 0.71 | open |  |
| 12-20 08:26 | +5 | ZEC | DOWN | 0.71 | open |  |
| 12-20 08:25 | +10 stop | HYPE | UP | 0.59 | 0.71 | 0.88 |
| 12-20 08:24 | +10 stop | HYPE | DOWN | 0.61 | 0.45 | -1.95 |
| 12-20 08:24 | +10 | HYPE | DOWN | 0.61 | open |  |
| 12-20 08:24 | +5 | HYPE | DOWN | 0.61 | open |  |
| 12-20 08:18 | +5 | HYPE | DOWN | 0.68 | 0.75 | 0.43 |
| 12-20 08:17 | +10 stop | NEAR | DOWN | 0.66 | 0.77 | 0.81 |
| 12-20 08:17 | +10 stop | HYPE | DOWN | 0.64 | 0.75 | 0.79 |
| 12-20 08:17 | +20 | HYPE | DOWN | 0.64 | open |  |
| 12-20 08:17 | +15 | HYPE | DOWN | 0.64 | open |  |
| 12-20 08:17 | +10 | HYPE | DOWN | 0.64 | 0.75 | 0.79 |
| 12-20 08:17 | +5 | HYPE | DOWN | 0.64 | 0.69 | 0.18 |
| 12-20 08:16 | +10 stop | ZEC | DOWN | 0.56 | 0.70 | 1.07 |
| 12-20 08:16 | +20 | ZEC | DOWN | 0.56 | 0.76 | 1.69 |
| 12-20 08:16 | +15 | ZEC | DOWN | 0.56 | 0.73 | 1.38 |
| 12-20 08:16 | +10 | ZEC | DOWN | 0.56 | 0.70 | 1.07 |
| 12-20 08:16 | +5 | ZEC | DOWN | 0.56 | 0.70 | 1.07 |
| 12-20 08:16 | +10 stop | BNB | DOWN | 0.60 | 0.73 | 0.99 |
| 12-20 08:16 | +20 | BNB | DOWN | 0.60 | 0.81 | 1.85 |
| 12-20 08:16 | +15 | BNB | DOWN | 0.60 | 0.78 | 1.53 |
| 12-20 08:16 | +10 | BNB | DOWN | 0.60 | 0.73 | 1.02 |
| 12-20 08:16 | +5 | BNB | DOWN | 0.60 | 0.66 | 0.30 |
| 12-20 08:16 | +10 stop | ETH | DOWN | 0.67 | 0.79 | 0.92 |
| 12-20 08:16 | +20 | ETH | DOWN | 0.67 | 0.87 | 1.76 |
| 12-20 08:16 | +15 | ETH | DOWN | 0.67 | 0.84 | 1.44 |
| 12-20 08:16 | +10 | ETH | DOWN | 0.67 | 0.79 | 0.92 |
| 12-20 08:16 | +5 | ETH | DOWN | 0.67 | 0.74 | 0.40 |
| 12-20 08:16 | +10 stop | DOGE | DOWN | 0.67 | 0.77 | 0.71 |
| 12-20 08:16 | +20 | DOGE | DOWN | 0.67 | 0.87 | 1.76 |
| 12-20 08:16 | +15 | DOGE | DOWN | 0.67 | 0.84 | 1.44 |
| 12-20 08:16 | +10 | DOGE | DOWN | 0.67 | 0.77 | 0.71 |
| 12-20 08:16 | +5 | DOGE | DOWN | 0.67 | 0.73 | 0.30 |
| 12-20 08:16 | +10 stop | BTC | DOWN | 0.64 | 0.74 | 0.69 |
| 12-20 08:16 | +20 | BTC | DOWN | 0.64 | 0.86 | 1.94 |
| 12-20 08:16 | +15 | BTC | DOWN | 0.64 | 0.82 | 1.52 |
| 12-20 08:16 | +10 | BTC | DOWN | 0.64 | 0.74 | 0.69 |

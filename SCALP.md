# Range-Scalp Bot

*Updated Sun Dec 20 07:28 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 92856 | 80998 | 11858 (241) | 1 | $-24939.50 | -4.3% |
| **+10¢** | 68851 | 54978 | 13873 (298) | 2 | $-23532.78 | -5.4% |
| **+15¢** | 57628 | 42698 | 14930 (381) | 2 | $-21105.47 | -5.8% |
| **+20¢** | 51258 | 35561 | 15697 (465) | 4 | $-19012.75 | -5.9% |
| **+10¢ (15¢ stop)** | 112282 | 111959 | 323 (194) | 1 | $-40642.41 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-20 07:27 | +10 stop | ETH | UP | 0.51 | open |  |
| 12-20 07:27 | +15 | ETH | UP | 0.51 | open |  |
| 12-20 07:27 | +10 | ETH | UP | 0.51 | open |  |
| 12-20 07:27 | +5 | ETH | UP | 0.51 | 0.58 | 0.34 |
| 12-20 07:25 | +10 stop | BTC | DOWN | 0.64 | 0.82 | 1.52 |
| 12-20 07:25 | +20 | BTC | DOWN | 0.64 | open |  |
| 12-20 07:25 | +15 | BTC | DOWN | 0.64 | 0.82 | 1.52 |
| 12-20 07:25 | +10 | BTC | DOWN | 0.64 | 0.82 | 1.52 |
| 12-20 07:25 | +5 | BTC | DOWN | 0.64 | 0.82 | 1.52 |
| 12-20 07:25 | +10 stop | ETH | DOWN | 0.67 | 0.46 | -2.44 |
| 12-20 07:24 | +10 stop | DOGE | UP | 0.69 | 0.86 | 1.48 |
| 12-20 07:24 | +20 | DOGE | UP | 0.69 | 0.91 | 1.99 |
| 12-20 07:24 | +10 | DOGE | UP | 0.68 | 0.78 | 0.71 |
| 12-20 07:24 | +5 | DOGE | UP | 0.68 | 0.73 | 0.20 |
| 12-20 07:24 | +10 stop | BNB | DOWN | 0.59 | 0.31 | -3.17 |
| 12-20 07:22 | +10 stop | XRP | UP | 0.62 | 0.74 | 0.89 |
| 12-20 07:22 | +10 stop | ETH | DOWN | 0.53 | 0.72 | 1.57 |
| 12-20 07:22 | +10 stop | ZEC | DOWN | 0.55 | 0.40 | -1.85 |
| 12-20 07:20 | +10 stop | BTC | UP | 0.53 | 0.38 | -1.85 |
| 12-20 07:20 | +5 | BNB | UP | 0.60 | 0.68 | 0.47 |
| 12-20 07:20 | +5 | XRP | UP | 0.58 | 0.64 | 0.25 |
| 12-20 07:19 | +10 stop | XRP | UP | 0.61 | 0.46 | -1.85 |
| 12-20 07:19 | +10 stop | ZEC | UP | 0.68 | 0.48 | -2.34 |
| 12-20 07:19 | +10 stop | BNB | UP | 0.59 | 0.44 | -1.85 |
| 12-20 07:19 | +10 stop | SOL | UP | 0.65 | 0.81 | 1.33 |
| 12-20 07:18 | +10 stop | NEAR | DOWN | 0.54 | 0.66 | 0.86 |
| 12-20 07:18 | +10 stop | XRP | DOWN | 0.49 | 0.59 | 0.66 |
| 12-20 07:18 | +10 stop | DOGE | UP | 0.71 | 0.82 | 0.84 |
| 12-20 07:18 | +15 | DOGE | UP | 0.70 | 0.86 | 1.36 |
| 12-20 07:18 | +10 | DOGE | UP | 0.70 | 0.82 | 0.94 |
| 12-20 07:18 | +5 | DOGE | UP | 0.70 | 0.75 | 0.21 |
| 12-20 07:17 | +10 stop | SOL | UP | 0.69 | 0.44 | -2.83 |
| 12-20 07:17 | +5 | SOL | UP | 0.69 | 0.74 | 0.21 |
| 12-20 07:17 | +5 | ETH | UP | 0.59 | 0.72 | 0.98 |
| 12-20 07:17 | +5 | BTC | DOWN | 0.59 | 0.75 | 1.29 |
| 12-20 07:17 | +10 stop | HYPE | DOWN | 0.50 | 0.64 | 1.05 |
| 12-20 07:17 | +20 | HYPE | DOWN | 0.50 | 0.72 | 1.87 |
| 12-20 07:17 | +15 | HYPE | DOWN | 0.50 | 0.72 | 1.87 |
| 12-20 07:17 | +10 | HYPE | DOWN | 0.50 | 0.64 | 1.05 |
| 12-20 07:17 | +5 | HYPE | DOWN | 0.50 | 0.56 | 0.24 |

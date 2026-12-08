# Range-Scalp Bot

*Updated Tue Dec 08 06:12 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 82204 | 71682 | 10522 (195) | 2 | $-22401.24 | -4.3% |
| **+10¢** | 61096 | 48784 | 12312 (243) | 3 | $-21190.25 | -5.5% |
| **+15¢** | 51166 | 37919 | 13247 (307) | 3 | $-19090.36 | -5.9% |
| **+20¢** | 45537 | 31598 | 13939 (382) | 3 | $-17306.02 | -6.1% |
| **+10¢ (15¢ stop)** | 99842 | 99580 | 262 (156) | 0 | $-36873.54 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-08 06:10 | +10 stop | XRP | DOWN | 0.69 | 0.83 | 1.16 |
| 12-08 06:10 | +5 | XRP | DOWN | 0.69 | 0.83 | 1.15 |
| 12-08 06:10 | +10 stop | DOGE | UP | 0.61 | 0.42 | -2.25 |
| 12-08 06:10 | +10 stop | HYPE | DOWN | 0.66 | 0.91 | 2.30 |
| 12-08 06:10 | +20 | HYPE | DOWN | 0.67 | 0.91 | 2.22 |
| 12-08 06:10 | +15 | HYPE | DOWN | 0.66 | 0.91 | 2.32 |
| 12-08 06:10 | +10 | HYPE | DOWN | 0.68 | 0.91 | 2.13 |
| 12-08 06:10 | +5 | HYPE | DOWN | 0.66 | 0.91 | 2.30 |
| 12-08 06:09 | +10 stop | SOL | DOWN | 0.68 | 0.82 | 1.13 |
| 12-08 06:09 | +10 stop | BTC | DOWN | 0.61 | 0.86 | 2.24 |
| 12-08 06:09 | +10 stop | ZEC | DOWN | 0.43 | 0.59 | 1.25 |
| 12-08 06:08 | +10 stop | SOL | DOWN | 0.55 | 0.67 | 0.86 |
| 12-08 06:07 | +5 | SOL | DOWN | 0.69 | 0.82 | 1.04 |
| 12-08 06:07 | +10 stop | DOGE | UP | 0.64 | 0.79 | 1.21 |
| 12-08 06:07 | +10 stop | ZEC | UP | 0.59 | 0.42 | -2.05 |
| 12-08 06:07 | +10 stop | BTC | UP | 0.53 | 0.38 | -1.85 |
| 12-08 06:06 | +5 | BTC | UP | 0.60 | open |  |
| 12-08 06:06 | +15 | HYPE | DOWN | 0.68 | 0.83 | 1.24 |
| 12-08 06:06 | +5 | HYPE | DOWN | 0.68 | 0.74 | 0.30 |
| 12-08 06:05 | +10 stop | XRP | UP | 0.65 | 0.76 | 0.81 |
| 12-08 06:05 | +10 stop | BNB | DOWN | 0.63 | 0.76 | 1.00 |
| 12-08 06:05 | +10 | BNB | DOWN | 0.63 | 0.76 | 1.00 |
| 12-08 06:05 | +5 | BNB | DOWN | 0.63 | 0.71 | 0.48 |
| 12-08 06:05 | +5 | NEAR | DOWN | 0.62 | 0.75 | 0.99 |
| 12-08 06:05 | +5 | SOL | DOWN | 0.62 | 0.73 | 0.79 |
| 12-08 06:04 | +10 stop | SOL | DOWN | 0.67 | 0.46 | -2.44 |
| 12-08 06:04 | +10 stop | ETH | DOWN | 0.60 | 0.42 | -2.15 |
| 12-08 06:04 | +5 | SOL | DOWN | 0.59 | 0.67 | 0.47 |
| 12-08 06:04 | +10 stop | NEAR | DOWN | 0.68 | 0.50 | -2.09 |
| 12-08 06:03 | +5 | BNB | DOWN | 0.61 | 0.70 | 0.58 |
| 12-08 06:03 | +5 | NEAR | DOWN | 0.61 | 0.68 | 0.37 |
| 12-08 06:03 | +10 stop | HYPE | DOWN | 0.65 | 0.75 | 0.70 |
| 12-08 06:03 | +10 | HYPE | DOWN | 0.65 | 0.75 | 0.70 |
| 12-08 06:03 | +10 stop | XRP | UP | 0.62 | 0.46 | -1.95 |
| 12-08 06:03 | +10 stop | ZEC | DOWN | 0.64 | 0.44 | -2.35 |
| 12-08 06:03 | +5 | HYPE | DOWN | 0.62 | 0.69 | 0.38 |
| 12-08 06:03 | +10 stop | DOGE | UP | 0.62 | 0.72 | 0.69 |
| 12-08 06:02 | +5 | NEAR | UP | 0.47 | 0.57 | 0.64 |
| 12-08 06:02 | +10 stop | SOL | UP | 0.50 | 0.32 | -2.14 |
| 12-08 06:02 | +20 | SOL | UP | 0.51 | open |  |

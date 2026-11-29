# Range-Scalp Bot

*Updated Sun Nov 29 18:45 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 75722 | 66047 | 9675 (172) | 0 | $-20483.43 | -4.3% |
| **+10¢** | 56405 | 45116 | 11289 (218) | 0 | $-19059.12 | -5.4% |
| **+15¢** | 47224 | 35069 | 12155 (277) | 0 | $-17076.90 | -5.8% |
| **+20¢** | 42023 | 29235 | 12788 (346) | 0 | $-15387.56 | -5.8% |
| **+10¢ (15¢ stop)** | 92179 | 91955 | 224 (136) | 0 | $-34110.65 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 11-29 18:23 | +10 stop | HYPE | DOWN | 0.67 | 0.82 | 1.23 |
| 11-29 18:21 | +10 stop | HYPE | DOWN | 0.67 | 0.47 | -2.34 |
| 11-29 18:18 | +10 stop | HYPE | DOWN | 0.61 | 0.74 | 0.94 |
| 11-29 18:18 | +10 stop | ZEC | UP | 0.61 | 0.37 | -2.74 |
| 11-29 18:18 | +20 | ZEC | UP | 0.61 | 0.96 | 3.28 |
| 11-29 18:18 | +15 | ZEC | UP | 0.60 | 0.96 | 3.38 |
| 11-29 18:18 | +10 | ZEC | UP | 0.61 | 0.96 | 3.28 |
| 11-29 18:18 | +5 | ZEC | UP | 0.61 | 0.96 | 3.28 |
| 11-29 18:17 | +5 | HYPE | UP | 0.69 | 0.91 | 2.01 |
| 11-29 18:16 | +10 stop | HYPE | UP | 0.65 | 0.48 | -2.04 |
| 11-29 18:16 | +20 | HYPE | UP | 0.65 | 0.91 | 2.41 |
| 11-29 18:16 | +15 | HYPE | UP | 0.65 | 0.91 | 2.41 |
| 11-29 18:16 | +10 | HYPE | UP | 0.62 | 0.91 | 2.69 |
| 11-29 18:16 | +5 | HYPE | UP | 0.62 | 0.71 | 0.58 |
| 11-29 18:12 | +10 stop | ETH | DOWN | 0.42 | 0.58 | 1.23 |
| 11-29 18:12 | +10 | ETH | DOWN | 0.43 | 0.58 | 1.14 |
| 11-29 18:12 | +5 | ETH | DOWN | 0.42 | 0.58 | 1.28 |
| 11-29 18:09 | +10 stop | BTC | DOWN | 0.71 | 0.51 | -2.33 |
| 11-29 18:09 | +10 | BTC | DOWN | 0.70 | yes | -7.15 |
| 11-29 18:08 | +10 stop | NEAR | DOWN | 0.57 | 0.42 | -1.86 |
| 11-29 18:08 | +10 stop | HYPE | UP | 0.68 | 0.48 | -2.34 |
| 11-29 18:08 | +20 | HYPE | UP | 0.68 | 0.88 | 1.76 |
| 11-29 18:08 | +15 | HYPE | UP | 0.68 | 0.87 | 1.63 |
| 11-29 18:08 | +10 | HYPE | UP | 0.68 | 0.81 | 1.00 |
| 11-29 18:08 | +5 | HYPE | UP | 0.69 | 0.74 | 0.22 |
| 11-29 18:08 | +5 | BTC | DOWN | 0.71 | yes | -7.25 |
| 11-29 18:08 | +10 stop | ZEC | DOWN | 0.69 | 0.54 | -1.83 |
| 11-29 18:07 | +10 stop | NEAR | UP | 0.59 | 0.44 | -1.85 |
| 11-29 18:07 | +10 | NEAR | UP | 0.59 | 0.77 | 1.50 |
| 11-29 18:07 | +5 | NEAR | UP | 0.59 | 0.77 | 1.50 |
| 11-29 18:07 | +5 | BTC | DOWN | 0.56 | 0.61 | 0.15 |
| 11-29 18:07 | +10 stop | ETH | DOWN | 0.70 | 0.82 | 0.98 |
| 11-29 18:07 | +5 | ETH | DOWN | 0.69 | 0.79 | 0.68 |
| 11-29 18:07 | +10 stop | BTC | DOWN | 0.59 | 0.70 | 0.78 |
| 11-29 18:07 | +15 | BTC | DOWN | 0.59 | yes | -6.07 |
| 11-29 18:07 | +10 | BTC | DOWN | 0.59 | 0.70 | 0.78 |
| 11-29 18:07 | +5 | BTC | DOWN | 0.59 | 0.65 | 0.27 |
| 11-29 18:07 | +10 stop | DOGE | DOWN | 0.67 | 0.82 | 1.23 |
| 11-29 18:07 | +10 | DOGE | DOWN | 0.67 | 0.82 | 1.23 |
| 11-29 18:07 | +5 | DOGE | DOWN | 0.67 | 0.73 | 0.30 |

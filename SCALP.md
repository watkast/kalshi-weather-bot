# Range-Scalp Bot

*Updated Wed Dec 16 20:11 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 87633 | 76410 | 11223 (224) | 1 | $-23779.74 | -4.3% |
| **+10¢** | 65047 | 51930 | 13117 (279) | 3 | $-22351.07 | -5.5% |
| **+15¢** | 54443 | 40322 | 14121 (353) | 5 | $-20184.42 | -5.9% |
| **+20¢** | 48457 | 33602 | 14855 (433) | 5 | $-18230.54 | -6.0% |
| **+10¢ (15¢ stop)** | 106137 | 105837 | 300 (182) | 0 | $-38780.40 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-16 20:09 | +5 | BTC | UP | 0.61 | 0.79 | 1.51 |
| 12-16 20:09 | +10 stop | BTC | UP | 0.61 | 0.79 | 1.51 |
| 12-16 20:08 | +10 stop | ETH | DOWN | 0.51 | 0.32 | -2.24 |
| 12-16 20:08 | +10 stop | SOL | UP | 0.65 | 0.80 | 1.22 |
| 12-16 20:08 | +5 | BTC | UP | 0.55 | 0.61 | 0.25 |
| 12-16 20:07 | +10 stop | XRP | UP | 0.66 | 0.80 | 1.12 |
| 12-16 20:07 | +20 | XRP | UP | 0.66 | open |  |
| 12-16 20:07 | +15 | XRP | UP | 0.67 | open |  |
| 12-16 20:07 | +10 | XRP | UP | 0.67 | 0.80 | 1.02 |
| 12-16 20:07 | +5 | XRP | UP | 0.67 | 0.80 | 1.02 |
| 12-16 20:07 | +10 stop | ETH | UP | 0.67 | 0.50 | -2.04 |
| 12-16 20:07 | +15 | ETH | UP | 0.67 | 0.82 | 1.23 |
| 12-16 20:07 | +10 | ETH | UP | 0.67 | 0.82 | 1.23 |
| 12-16 20:07 | +10 stop | BNB | UP | 0.57 | 0.73 | 1.28 |
| 12-16 20:07 | +10 stop | HYPE | DOWN | 0.70 | 0.87 | 1.47 |
| 12-16 20:07 | +20 | HYPE | DOWN | 0.70 | 0.92 | 1.95 |
| 12-16 20:07 | +10 | HYPE | DOWN | 0.70 | 0.87 | 1.47 |
| 12-16 20:07 | +5 | HYPE | DOWN | 0.70 | 0.75 | 0.21 |
| 12-16 20:06 | +5 | ETH | UP | 0.69 | 0.82 | 1.04 |
| 12-16 20:06 | +10 stop | BTC | UP | 0.71 | 0.56 | -1.83 |
| 12-16 20:06 | +5 | BTC | UP | 0.71 | 0.76 | 0.22 |
| 12-16 20:05 | +10 stop | ETH | UP | 0.53 | 0.69 | 1.27 |
| 12-16 20:05 | +20 | ETH | UP | 0.54 | 0.82 | 2.51 |
| 12-16 20:05 | +15 | ETH | UP | 0.54 | 0.69 | 1.17 |
| 12-16 20:05 | +10 | ETH | UP | 0.54 | 0.69 | 1.17 |
| 12-16 20:05 | +5 | ETH | UP | 0.54 | 0.59 | 0.15 |
| 12-16 20:05 | +5 | BTC | UP | 0.55 | 0.64 | 0.55 |
| 12-16 20:05 | +15 | HYPE | DOWN | 0.68 | 0.87 | 1.66 |
| 12-16 20:05 | +5 | BNB | UP | 0.65 | 0.73 | 0.50 |
| 12-16 20:04 | +10 stop | DOGE | UP | 0.68 | 0.86 | 1.51 |
| 12-16 20:04 | +10 | DOGE | UP | 0.69 | 0.86 | 1.49 |
| 12-16 20:04 | +5 | DOGE | UP | 0.68 | 0.74 | 0.26 |
| 12-16 20:04 | +10 stop | HYPE | DOWN | 0.61 | 0.76 | 1.20 |
| 12-16 20:04 | +5 | HYPE | DOWN | 0.60 | 0.66 | 0.29 |
| 12-16 20:04 | +10 stop | HYPE | UP | 0.53 | 0.69 | 1.27 |
| 12-16 20:04 | +10 stop | SOL | UP | 0.58 | 0.75 | 1.38 |
| 12-16 20:04 | +5 | HYPE | UP | 0.58 | 0.69 | 0.77 |
| 12-16 20:03 | +10 stop | BNB | UP | 0.70 | 0.51 | -2.21 |
| 12-16 20:03 | +20 | BNB | UP | 0.70 | open |  |
| 12-16 20:03 | +15 | BNB | UP | 0.70 | open |  |

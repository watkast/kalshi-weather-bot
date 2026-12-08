# Range-Scalp Bot

*Updated Tue Dec 08 08:55 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 82386 | 71845 | 10541 (195) | 0 | $-22423.09 | -4.3% |
| **+10¢** | 61224 | 48892 | 12332 (243) | 1 | $-21192.08 | -5.5% |
| **+15¢** | 51270 | 38001 | 13269 (307) | 1 | $-19090.64 | -5.9% |
| **+20¢** | 45636 | 31673 | 13963 (382) | 1 | $-17301.68 | -6.0% |
| **+10¢ (15¢ stop)** | 100067 | 99805 | 262 (156) | 0 | $-36978.02 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-08 08:47 | +10 | HYPE | UP | 0.70 | 0.84 | 1.18 |
| 12-08 08:47 | +5 | HYPE | UP | 0.69 | 0.84 | 1.21 |
| 12-08 08:47 | +10 stop | NEAR | DOWN | 0.49 | 0.30 | -2.23 |
| 12-08 08:47 | +10 stop | ZEC | DOWN | 0.62 | 0.46 | -1.95 |
| 12-08 08:47 | +20 | ZEC | DOWN | 0.61 | open |  |
| 12-08 08:47 | +15 | ZEC | DOWN | 0.61 | open |  |
| 12-08 08:47 | +10 | ZEC | DOWN | 0.62 | open |  |
| 12-08 08:47 | +5 | ZEC | DOWN | 0.61 | 0.66 | 0.17 |
| 12-08 08:45 | +10 stop | NEAR | UP | 0.64 | 0.35 | -3.23 |
| 12-08 08:45 | +20 | NEAR | UP | 0.64 | 0.86 | 1.94 |
| 12-08 08:45 | +15 | NEAR | UP | 0.64 | 0.79 | 1.21 |
| 12-08 08:45 | +10 | NEAR | UP | 0.64 | 0.76 | 0.90 |
| 12-08 08:45 | +5 | NEAR | UP | 0.66 | 0.76 | 0.71 |
| 12-08 08:43 | +10 | ETH | UP | 0.66 | 0.79 | 1.02 |
| 12-08 08:43 | +10 stop | ETH | UP | 0.63 | 0.79 | 1.31 |
| 12-08 08:43 | +5 | ETH | UP | 0.64 | 0.79 | 1.21 |
| 12-08 08:42 | +10 stop | BNB | UP | 0.68 | 0.89 | 1.92 |
| 12-08 08:42 | +10 | BNB | UP | 0.68 | 0.89 | 1.92 |
| 12-08 08:42 | +5 | BNB | UP | 0.68 | 0.89 | 1.92 |
| 12-08 08:41 | +5 | BTC | DOWN | 0.70 | 0.76 | 0.32 |
| 12-08 08:41 | +10 stop | XRP | UP | 0.54 | 0.68 | 1.06 |
| 12-08 08:40 | +10 stop | BNB | DOWN | 0.62 | 0.77 | 1.15 |
| 12-08 08:40 | +20 | BNB | DOWN | 0.62 | yes | -6.42 |
| 12-08 08:40 | +15 | BNB | DOWN | 0.62 | yes | -6.42 |
| 12-08 08:40 | +10 | BNB | DOWN | 0.63 | 0.77 | 1.11 |
| 12-08 08:40 | +5 | BNB | DOWN | 0.63 | 0.70 | 0.39 |
| 12-08 08:40 | +10 stop | BTC | DOWN | 0.62 | 0.73 | 0.79 |
| 12-08 08:39 | +5 | BTC | DOWN | 0.59 | 0.69 | 0.68 |
| 12-08 08:39 | +10 stop | XRP | UP | 0.59 | 0.42 | -2.05 |
| 12-08 08:39 | +10 stop | ETH | UP | 0.55 | 0.23 | -3.51 |
| 12-08 08:39 | +20 | ETH | UP | 0.56 | 0.79 | 2.00 |
| 12-08 08:39 | +15 | ETH | UP | 0.56 | 0.79 | 2.00 |
| 12-08 08:39 | +10 | ETH | UP | 0.56 | 0.68 | 0.86 |
| 12-08 08:39 | +5 | ETH | UP | 0.56 | 0.61 | 0.15 |
| 12-08 08:39 | +5 | BTC | UP | 0.58 | 0.67 | 0.56 |
| 12-08 08:39 | +10 stop | DOGE | UP | 0.67 | 0.85 | 1.55 |
| 12-08 08:38 | +10 stop | SOL | UP | 0.53 | 0.38 | -1.85 |
| 12-08 08:37 | +10 stop | BTC | UP | 0.67 | 0.45 | -2.54 |
| 12-08 08:37 | +20 | BTC | UP | 0.66 | 1.00 | 3.20 |
| 12-08 08:37 | +15 | BTC | UP | 0.66 | 1.00 | 3.20 |

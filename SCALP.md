# Range-Scalp Bot

*Updated Sun Nov 29 02:29 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 75301 | 65709 | 9592 (172) | 1 | $-20151.88 | -4.3% |
| **+10¢** | 56088 | 44898 | 11190 (218) | 1 | $-18667.89 | -5.3% |
| **+15¢** | 46962 | 34910 | 12052 (276) | 1 | $-16694.97 | -5.7% |
| **+20¢** | 41779 | 29096 | 12683 (344) | 2 | $-15037.85 | -5.7% |
| **+10¢ (15¢ stop)** | 91626 | 91406 | 220 (136) | 1 | $-33850.92 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 11-29 02:28 | +10 stop | BTC | DOWN | 0.71 | open |  |
| 11-29 02:27 | +10 stop | BTC | UP | 0.56 | 0.38 | -2.15 |
| 11-29 02:27 | +20 | BTC | UP | 0.58 | open |  |
| 11-29 02:26 | +10 stop | BTC | UP | 0.63 | 0.81 | 1.52 |
| 11-29 02:26 | +20 | BTC | UP | 0.62 | 0.83 | 1.83 |
| 11-29 02:25 | +10 stop | ETH | UP | 0.55 | 0.75 | 1.72 |
| 11-29 02:25 | +10 stop | HYPE | UP | 0.29 | 0.53 | 2.07 |
| 11-29 02:24 | +10 | NEAR | DOWN | 0.63 | 0.86 | 2.04 |
| 11-29 02:24 | +5 | NEAR | DOWN | 0.53 | 0.65 | 0.86 |
| 11-29 02:23 | +10 stop | HYPE | UP | 0.66 | 0.51 | -1.84 |
| 11-29 02:23 | +10 stop | NEAR | DOWN | 0.55 | 0.86 | 2.79 |
| 11-29 02:23 | +15 | NEAR | DOWN | 0.54 | 0.86 | 2.93 |
| 11-29 02:23 | +10 | NEAR | DOWN | 0.54 | 0.65 | 0.76 |
| 11-29 02:23 | +5 | NEAR | DOWN | 0.54 | 0.59 | 0.15 |
| 11-29 02:23 | +10 stop | ETH | UP | 0.69 | 0.84 | 1.25 |
| 11-29 02:22 | +10 stop | BTC | UP | 0.62 | 0.75 | 0.99 |
| 11-29 02:22 | +10 stop | HYPE | DOWN | 0.63 | 0.43 | -2.39 |
| 11-29 02:22 | +15 | HYPE | DOWN | 0.63 | 0.83 | 1.69 |
| 11-29 02:22 | +10 | HYPE | DOWN | 0.63 | 0.83 | 1.69 |
| 11-29 02:22 | +5 | HYPE | DOWN | 0.63 | 0.71 | 0.44 |
| 11-29 02:22 | +5 | ETH | DOWN | 0.59 | open |  |
| 11-29 02:21 | +5 | BNB | UP | 0.71 | 0.76 | 0.24 |
| 11-29 02:21 | +15 | ETH | DOWN | 0.56 | open |  |
| 11-29 02:21 | +10 | ETH | DOWN | 0.56 | open |  |
| 11-29 02:21 | +5 | ETH | DOWN | 0.56 | 0.61 | 0.15 |
| 11-29 02:20 | +5 | BTC | DOWN | 0.64 | 0.72 | 0.48 |
| 11-29 02:20 | +10 stop | BNB | DOWN | 0.50 | 0.30 | -2.33 |
| 11-29 02:20 | +20 | BNB | DOWN | 0.50 | 0.90 | 3.76 |
| 11-29 02:20 | +15 | BNB | DOWN | 0.50 | 0.90 | 3.76 |
| 11-29 02:20 | +10 | BNB | DOWN | 0.50 | 0.90 | 3.76 |
| 11-29 02:20 | +5 | BNB | DOWN | 0.49 | 0.55 | 0.24 |
| 11-29 02:20 | +10 stop | BTC | DOWN | 0.57 | 0.42 | -1.86 |
| 11-29 02:20 | +15 | BTC | DOWN | 0.57 | 0.72 | 1.17 |
| 11-29 02:20 | +10 | BTC | DOWN | 0.57 | 0.67 | 0.66 |
| 11-29 02:20 | +5 | BTC | DOWN | 0.57 | 0.63 | 0.25 |
| 11-29 02:20 | +10 stop | ETH | DOWN | 0.68 | 0.51 | -2.00 |
| 11-29 02:19 | +10 stop | NEAR | DOWN | 0.49 | 0.72 | 1.93 |
| 11-29 02:18 | +10 stop | HYPE | UP | 0.71 | 0.39 | -3.48 |
| 11-29 02:18 | +10 stop | SOL | UP | 0.69 | 0.28 | -4.40 |
| 11-29 02:18 | +10 stop | XRP | DOWN | 0.56 | 0.40 | -1.95 |

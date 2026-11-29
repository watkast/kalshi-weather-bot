# Range-Scalp Bot

*Updated Sun Nov 29 10:44 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 75518 | 65885 | 9633 (172) | 3 | $-20312.21 | -4.3% |
| **+10¢** | 56242 | 45003 | 11239 (218) | 4 | $-18870.81 | -5.3% |
| **+15¢** | 47084 | 34981 | 12103 (277) | 5 | $-16894.13 | -5.7% |
| **+20¢** | 41895 | 29160 | 12735 (346) | 5 | $-15216.54 | -5.8% |
| **+10¢ (15¢ stop)** | 91912 | 91692 | 220 (136) | 0 | $-33969.57 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 11-29 10:43 | +10 stop | ETH | UP | 0.36 | 0.62 | 2.24 |
| 11-29 10:41 | +10 stop | ZEC | DOWN | 0.63 | 0.80 | 1.41 |
| 11-29 10:41 | +10 stop | SOL | DOWN | 0.59 | 0.72 | 0.98 |
| 11-29 10:41 | +5 | SOL | DOWN | 0.57 | 0.68 | 0.76 |
| 11-29 10:41 | +10 stop | BTC | DOWN | 0.71 | 0.55 | -1.93 |
| 11-29 10:40 | +10 stop | ETH | UP | 0.71 | 0.56 | -1.83 |
| 11-29 10:40 | +10 stop | DOGE | DOWN | 0.64 | 0.75 | 0.79 |
| 11-29 10:40 | +10 stop | ZEC | DOWN | 0.66 | 0.51 | -1.84 |
| 11-29 10:40 | +10 stop | HYPE | UP | 0.55 | 0.37 | -2.15 |
| 11-29 10:40 | +5 | BNB | DOWN | 0.71 | 0.76 | 0.22 |
| 11-29 10:39 | +10 stop | BTC | UP | 0.71 | 0.48 | -2.63 |
| 11-29 10:39 | +10 stop | BNB | DOWN | 0.58 | 0.73 | 1.18 |
| 11-29 10:39 | +5 | BNB | DOWN | 0.58 | 0.65 | 0.36 |
| 11-29 10:38 | +10 stop | ETH | UP | 0.67 | 0.78 | 0.77 |
| 11-29 10:38 | +10 stop | HYPE | DOWN | 0.52 | 0.37 | -1.85 |
| 11-29 10:37 | +10 stop | SOL | UP | 0.58 | 0.75 | 1.38 |
| 11-29 10:36 | +10 stop | HYPE | DOWN | 0.44 | 0.57 | 0.94 |
| 11-29 10:36 | +10 stop | BNB | DOWN | 0.58 | 0.72 | 1.07 |
| 11-29 10:35 | +10 stop | ETH | UP | 0.54 | 0.66 | 0.86 |
| 11-29 10:35 | +10 stop | NEAR | UP | 0.63 | 0.35 | -3.13 |
| 11-29 10:35 | +10 stop | DOGE | UP | 0.60 | 0.42 | -2.15 |
| 11-29 10:35 | +10 stop | XRP | DOWN | 0.61 | 0.74 | 0.99 |
| 11-29 10:35 | +10 stop | BTC | DOWN | 0.49 | 0.32 | -2.04 |
| 11-29 10:34 | +10 stop | SOL | DOWN | 0.60 | 0.45 | -1.85 |
| 11-29 10:34 | +10 stop | BNB | DOWN | 0.69 | 0.49 | -2.33 |
| 11-29 10:34 | +10 stop | NEAR | UP | 0.50 | 0.60 | 0.65 |
| 11-29 10:33 | +10 stop | XRP | DOWN | 0.55 | 0.65 | 0.66 |
| 11-29 10:33 | +10 stop | DOGE | UP | 0.65 | 0.45 | -2.34 |
| 11-29 10:32 | +10 stop | ZEC | DOWN | 0.66 | 0.78 | 0.91 |
| 11-29 10:32 | +10 stop | ETH | DOWN | 0.60 | 0.39 | -2.40 |
| 11-29 10:32 | +20 | ETH | DOWN | 0.60 | 0.85 | 2.28 |
| 11-29 10:32 | +15 | ETH | DOWN | 0.60 | 0.77 | 1.44 |
| 11-29 10:32 | +10 | ETH | DOWN | 0.60 | 0.72 | 0.92 |
| 11-29 10:32 | +5 | ETH | DOWN | 0.60 | 0.72 | 0.92 |
| 11-29 10:32 | +10 stop | HYPE | DOWN | 0.66 | 0.50 | -1.94 |
| 11-29 10:32 | +10 | HYPE | DOWN | 0.66 | 0.88 | 1.96 |
| 11-29 10:32 | +5 | HYPE | DOWN | 0.66 | 0.88 | 1.96 |
| 11-29 10:32 | +10 stop | NEAR | DOWN | 0.59 | 0.44 | -1.85 |
| 11-29 10:32 | +20 | NEAR | DOWN | 0.59 | 0.80 | 1.81 |
| 11-29 10:32 | +15 | NEAR | DOWN | 0.59 | 0.80 | 1.81 |

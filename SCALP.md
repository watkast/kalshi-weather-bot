# Range-Scalp Bot

*Updated Mon Dec 07 02:44 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 81237 | 70859 | 10378 (187) | 0 | $-22020.07 | -4.3% |
| **+10¢** | 60396 | 48244 | 12152 (233) | 0 | $-20873.81 | -5.5% |
| **+15¢** | 50604 | 37524 | 13080 (295) | 0 | $-18794.74 | -5.9% |
| **+20¢** | 45041 | 31282 | 13759 (369) | 1 | $-16977.72 | -6.0% |
| **+10¢ (15¢ stop)** | 98676 | 98427 | 249 (149) | 0 | $-36368.70 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-07 02:43 | +10 stop | ETH | DOWN | 0.48 | 0.59 | 0.75 |
| 12-07 02:43 | +15 | ETH | DOWN | 0.48 | 0.72 | 2.07 |
| 12-07 02:43 | +10 | ETH | DOWN | 0.53 | 0.72 | 1.57 |
| 12-07 02:43 | +5 | ETH | DOWN | 0.53 | 0.59 | 0.25 |
| 12-07 02:41 | +10 stop | ETH | DOWN | 0.63 | 0.81 | 1.52 |
| 12-07 02:41 | +10 stop | BTC | DOWN | 0.61 | 0.76 | 1.20 |
| 12-07 02:40 | +10 stop | DOGE | DOWN | 0.71 | 0.85 | 1.16 |
| 12-07 02:39 | +10 stop | NEAR | DOWN | 0.56 | 0.66 | 0.66 |
| 12-07 02:39 | +10 | NEAR | DOWN | 0.56 | 0.66 | 0.66 |
| 12-07 02:39 | +5 | NEAR | DOWN | 0.56 | 0.61 | 0.15 |
| 12-07 02:38 | +10 stop | BTC | UP | 0.63 | 0.77 | 1.10 |
| 12-07 02:38 | +10 stop | ETH | UP | 0.60 | 0.40 | -2.34 |
| 12-07 02:37 | +10 stop | ETH | DOWN | 0.62 | 0.42 | -2.35 |
| 12-07 02:37 | +10 stop | DOGE | DOWN | 0.68 | 0.53 | -1.84 |
| 12-07 02:37 | +10 stop | BTC | DOWN | 0.58 | 0.41 | -2.05 |
| 12-07 02:36 | +10 stop | ETH | UP | 0.36 | 0.57 | 1.75 |
| 12-07 02:36 | +10 stop | BTC | UP | 0.44 | 0.56 | 0.84 |
| 12-07 02:36 | +10 stop | HYPE | DOWN | 0.66 | 0.79 | 1.02 |
| 12-07 02:36 | +15 | HYPE | DOWN | 0.66 | 0.83 | 1.44 |
| 12-07 02:36 | +10 | HYPE | DOWN | 0.66 | 0.79 | 1.02 |
| 12-07 02:36 | +5 | HYPE | DOWN | 0.66 | 0.74 | 0.50 |
| 12-07 02:36 | +10 stop | XRP | DOWN | 0.61 | 0.76 | 1.20 |
| 12-07 02:36 | +15 | XRP | DOWN | 0.61 | 0.76 | 1.20 |
| 12-07 02:36 | +10 | XRP | DOWN | 0.61 | 0.76 | 1.20 |
| 12-07 02:36 | +5 | XRP | DOWN | 0.62 | 0.76 | 1.10 |
| 12-07 02:36 | +10 stop | NEAR | UP | 0.60 | 0.44 | -1.95 |
| 12-07 02:34 | +5 | ETH | DOWN | 0.69 | 0.81 | 0.94 |
| 12-07 02:34 | +10 stop | DOGE | DOWN | 0.66 | 0.46 | -2.34 |
| 12-07 02:34 | +10 | DOGE | DOWN | 0.66 | 0.85 | 1.65 |
| 12-07 02:34 | +5 | DOGE | DOWN | 0.66 | 0.85 | 1.65 |
| 12-07 02:34 | +10 stop | BTC | DOWN | 0.66 | 0.49 | -2.04 |
| 12-07 02:34 | +15 | BTC | DOWN | 0.66 | 0.83 | 1.44 |
| 12-07 02:34 | +10 | BTC | DOWN | 0.66 | 0.76 | 0.71 |
| 12-07 02:34 | +5 | BTC | DOWN | 0.66 | 0.76 | 0.71 |
| 12-07 02:33 | +5 | BTC | DOWN | 0.68 | 0.75 | 0.40 |
| 12-07 02:33 | +5 | NEAR | DOWN | 0.67 | 0.72 | 0.19 |
| 12-07 02:32 | +10 stop | ETH | DOWN | 0.64 | 0.43 | -2.45 |
| 12-07 02:32 | +20 | ETH | DOWN | 0.64 | open |  |
| 12-07 02:32 | +15 | ETH | DOWN | 0.64 | 0.81 | 1.42 |
| 12-07 02:32 | +10 | ETH | DOWN | 0.64 | 0.81 | 1.42 |

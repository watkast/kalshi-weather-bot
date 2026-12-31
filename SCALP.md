# Range-Scalp Bot

*Updated Thu Dec 31 22:44 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 108746 | 94876 | 13870 (285) | 4 | $-29181.42 | -4.3% |
| **+10¢** | 80376 | 64114 | 16262 (356) | 6 | $-27835.12 | -5.5% |
| **+15¢** | 67205 | 49725 | 17480 (448) | 7 | $-24991.78 | -5.9% |
| **+20¢** | 59792 | 41415 | 18377 (551) | 7 | $-22423.59 | -6.0% |
| **+10¢ (15¢ stop)** | 130730 | 130340 | 390 (235) | 0 | $-46266.22 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-31 22:43 | +10 stop | HYPE | DOWN | 0.70 | 0.05 | -6.72 |
| 12-31 22:42 | +10 stop | BTC | UP | 0.60 | 0.71 | 0.78 |
| 12-31 22:42 | +5 | BTC | UP | 0.61 | 0.71 | 0.68 |
| 12-31 22:41 | +10 stop | DOGE | DOWN | 0.66 | 0.80 | 1.12 |
| 12-31 22:41 | +10 stop | HYPE | DOWN | 0.60 | 0.44 | -1.95 |
| 12-31 22:40 | +10 | HYPE | UP | 0.58 | 0.94 | 3.41 |
| 12-31 22:40 | +10 stop | HYPE | UP | 0.68 | 0.52 | -1.94 |
| 12-31 22:40 | +10 stop | SOL | DOWN | 0.53 | 0.68 | 1.16 |
| 12-31 22:40 | +10 stop | DOGE | UP | 0.69 | 0.88 | 1.67 |
| 12-31 22:40 | +10 stop | XRP | DOWN | 0.52 | 0.22 | -3.31 |
| 12-31 22:38 | +10 stop | HYPE | DOWN | 0.64 | 0.47 | -2.05 |
| 12-31 22:38 | +10 stop | SOL | DOWN | 0.53 | 0.63 | 0.65 |
| 12-31 22:37 | +5 | BTC | DOWN | 0.61 | 0.68 | 0.37 |
| 12-31 22:37 | +10 stop | BNB | DOWN | 0.47 | 0.23 | -2.71 |
| 12-31 22:37 | +10 stop | XRP | DOWN | 0.53 | 0.37 | -1.95 |
| 12-31 22:37 | +10 stop | DOGE | DOWN | 0.61 | 0.43 | -2.15 |
| 12-31 22:36 | +10 stop | BTC | DOWN | 0.63 | 0.48 | -1.85 |
| 12-31 22:36 | +15 | BTC | DOWN | 0.63 | open |  |
| 12-31 22:36 | +10 | BTC | DOWN | 0.63 | open |  |
| 12-31 22:36 | +5 | BTC | DOWN | 0.63 | 0.68 | 0.17 |
| 12-31 22:36 | +5 | BNB | DOWN | 0.62 | open |  |
| 12-31 22:36 | +10 stop | DOGE | DOWN | 0.59 | 0.42 | -2.05 |
| 12-31 22:36 | +15 | DOGE | DOWN | 0.59 | 0.80 | 1.81 |
| 12-31 22:36 | +10 | DOGE | DOWN | 0.64 | 0.80 | 1.31 |
| 12-31 22:36 | +5 | DOGE | DOWN | 0.65 | 0.80 | 1.22 |
| 12-31 22:36 | +10 stop | BNB | DOWN | 0.71 | 0.54 | -2.03 |
| 12-31 22:36 | +10 stop | HYPE | DOWN | 0.68 | 0.53 | -1.84 |
| 12-31 22:36 | +10 stop | NEAR | DOWN | 0.65 | 0.83 | 1.54 |
| 12-31 22:35 | +10 stop | SOL | DOWN | 0.65 | 0.49 | -1.94 |
| 12-31 22:35 | +10 stop | ETH | UP | 0.57 | 0.75 | 1.48 |
| 12-31 22:35 | +10 stop | XRP | DOWN | 0.66 | 0.50 | -1.94 |
| 12-31 22:35 | +5 | XRP | DOWN | 0.66 | 0.73 | 0.40 |
| 12-31 22:35 | +10 stop | ZEC | DOWN | 0.66 | 0.77 | 0.81 |
| 12-31 22:34 | +10 stop | DOGE | DOWN | 0.63 | 0.73 | 0.69 |
| 12-31 22:34 | +5 | DOGE | DOWN | 0.63 | 0.73 | 0.69 |
| 12-31 22:34 | +5 | NEAR | UP | 0.52 | 0.59 | 0.35 |
| 12-31 22:34 | +5 | BTC | DOWN | 0.53 | 0.62 | 0.55 |
| 12-31 22:34 | +10 stop | NEAR | UP | 0.58 | 0.40 | -2.15 |
| 12-31 22:34 | +20 | NEAR | UP | 0.57 | open |  |
| 12-31 22:34 | +15 | NEAR | UP | 0.57 | open |  |

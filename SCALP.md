# Range-Scalp Bot

*Updated Tue Dec 29 07:45 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 105478 | 92026 | 13452 (277) | 0 | $-28295.10 | -4.3% |
| **+10¢** | 77967 | 62197 | 15770 (343) | 0 | $-27022.70 | -5.5% |
| **+15¢** | 65212 | 48265 | 16947 (427) | 0 | $-24208.88 | -5.9% |
| **+20¢** | 58045 | 40218 | 17827 (528) | 0 | $-21772.26 | -6.0% |
| **+10¢ (15¢ stop)** | 126936 | 126562 | 374 (222) | 0 | $-44958.55 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-29 07:41 | +5 | HYPE | DOWN | 0.69 | 0.92 | 2.13 |
| 12-29 07:41 | +10 stop | HYPE | DOWN | 0.52 | 0.64 | 0.85 |
| 12-29 07:41 | +5 | HYPE | DOWN | 0.53 | 0.59 | 0.25 |
| 12-29 07:40 | +10 stop | HYPE | UP | 0.56 | 0.27 | -3.22 |
| 12-29 07:40 | +20 | HYPE | UP | 0.55 | no | -5.68 |
| 12-29 07:40 | +15 | HYPE | UP | 0.55 | no | -5.68 |
| 12-29 07:40 | +10 | HYPE | UP | 0.55 | no | -5.68 |
| 12-29 07:40 | +5 | HYPE | UP | 0.55 | 0.60 | 0.15 |
| 12-29 07:40 | +10 stop | SOL | DOWN | 0.61 | 0.72 | 0.78 |
| 12-29 07:40 | +20 | SOL | DOWN | 0.62 | 0.89 | 2.48 |
| 12-29 07:40 | +15 | SOL | DOWN | 0.62 | 0.89 | 2.48 |
| 12-29 07:40 | +10 | SOL | DOWN | 0.62 | 0.72 | 0.70 |
| 12-29 07:40 | +10 stop | ZEC | UP | 0.71 | 0.53 | -2.13 |
| 12-29 07:40 | +20 | ZEC | UP | 0.71 | no | -7.25 |
| 12-29 07:40 | +15 | ZEC | UP | 0.71 | no | -7.25 |
| 12-29 07:40 | +10 | ZEC | UP | 0.71 | no | -7.25 |
| 12-29 07:40 | +5 | ZEC | UP | 0.71 | no | -7.25 |
| 12-29 07:40 | +10 stop | BNB | UP | 0.62 | 0.44 | -2.15 |
| 12-29 07:40 | +20 | BNB | UP | 0.62 | no | -6.37 |
| 12-29 07:40 | +15 | BNB | UP | 0.62 | no | -6.37 |
| 12-29 07:40 | +10 | BNB | UP | 0.62 | no | -6.37 |
| 12-29 07:40 | +5 | BNB | UP | 0.62 | no | -6.37 |
| 12-29 07:40 | +10 stop | NEAR | UP | 0.49 | 0.26 | -2.62 |
| 12-29 07:40 | +15 | NEAR | UP | 0.49 | no | -5.08 |
| 12-29 07:40 | +10 | NEAR | UP | 0.49 | no | -5.08 |
| 12-29 07:40 | +5 | NEAR | UP | 0.49 | 0.55 | 0.24 |
| 12-29 07:38 | +10 stop | DOGE | DOWN | 0.38 | 0.55 | 1.35 |
| 12-29 07:38 | +20 | DOGE | DOWN | 0.38 | 0.61 | 1.96 |
| 12-29 07:38 | +15 | DOGE | DOWN | 0.38 | 0.55 | 1.35 |
| 12-29 07:38 | +10 | DOGE | DOWN | 0.38 | 0.55 | 1.35 |
| 12-29 07:38 | +5 | DOGE | DOWN | 0.38 | 0.55 | 1.35 |
| 12-29 07:38 | +10 stop | SOL | UP | 0.68 | 0.79 | 0.82 |
| 12-29 07:38 | +10 stop | XRP | DOWN | 0.64 | 0.44 | -2.35 |
| 12-29 07:37 | +10 | SOL | UP | 0.51 | 0.62 | 0.75 |
| 12-29 07:37 | +10 stop | SOL | UP | 0.50 | 0.60 | 0.65 |
| 12-29 07:36 | +10 stop | NEAR | UP | 0.60 | 0.71 | 0.78 |
| 12-29 07:36 | +10 stop | NEAR | DOWN | 0.49 | 0.61 | 0.85 |
| 12-29 07:35 | +10 stop | SOL | DOWN | 0.70 | 0.47 | -2.63 |
| 12-29 07:35 | +10 stop | ZEC | DOWN | 0.67 | 0.48 | -2.26 |
| 12-29 07:35 | +10 stop | BNB | DOWN | 0.69 | 0.44 | -2.83 |

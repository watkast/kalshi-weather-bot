# Range-Scalp Bot

*Updated Mon Dec 14 03:38 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 86104 | 75088 | 11016 (215) | 2 | $-23372.20 | -4.3% |
| **+10¢** | 63942 | 51054 | 12888 (269) | 2 | $-22032.73 | -5.5% |
| **+15¢** | 53511 | 39631 | 13880 (338) | 3 | $-19982.15 | -6.0% |
| **+20¢** | 47620 | 33017 | 14603 (415) | 4 | $-18104.53 | -6.1% |
| **+10¢ (15¢ stop)** | 104435 | 104148 | 287 (174) | 0 | $-38300.20 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-14 03:37 | +10 stop | HYPE | UP | 0.65 | 0.82 | 1.43 |
| 12-14 03:37 | +10 | HYPE | UP | 0.65 | 0.82 | 1.43 |
| 12-14 03:37 | +5 | HYPE | UP | 0.65 | 0.70 | 0.19 |
| 12-14 03:36 | +10 stop | XRP | UP | 0.51 | 0.67 | 1.26 |
| 12-14 03:36 | +5 | DOGE | UP | 0.60 | 0.68 | 0.47 |
| 12-14 03:35 | +10 stop | DOGE | UP | 0.52 | 0.68 | 1.26 |
| 12-14 03:35 | +10 | DOGE | UP | 0.53 | 0.68 | 1.16 |
| 12-14 03:35 | +5 | DOGE | UP | 0.53 | 0.59 | 0.25 |
| 12-14 03:35 | +5 | NEAR | UP | 0.63 | open |  |
| 12-14 03:35 | +10 stop | HYPE | UP | 0.56 | 0.67 | 0.76 |
| 12-14 03:35 | +10 | HYPE | UP | 0.56 | 0.67 | 0.76 |
| 12-14 03:35 | +5 | HYPE | UP | 0.56 | 0.67 | 0.76 |
| 12-14 03:34 | +5 | NEAR | UP | 0.60 | 0.66 | 0.27 |
| 12-14 03:33 | +5 | NEAR | UP | 0.62 | 0.68 | 0.27 |
| 12-14 03:32 | +5 | NEAR | UP | 0.58 | 0.67 | 0.54 |
| 12-14 03:32 | +10 stop | BTC | UP | 0.71 | 0.81 | 0.74 |
| 12-14 03:32 | +20 | BTC | UP | 0.71 | open |  |
| 12-14 03:32 | +15 | BTC | UP | 0.71 | 0.89 | 1.58 |
| 12-14 03:32 | +10 | BTC | UP | 0.71 | 0.81 | 0.74 |
| 12-14 03:32 | +5 | BTC | UP | 0.70 | 0.80 | 0.73 |
| 12-14 03:31 | +10 stop | HYPE | UP | 0.61 | 0.71 | 0.68 |
| 12-14 03:31 | +20 | HYPE | UP | 0.61 | 0.82 | 1.82 |
| 12-14 03:31 | +15 | HYPE | UP | 0.61 | 0.82 | 1.80 |
| 12-14 03:31 | +10 | HYPE | UP | 0.60 | 0.71 | 0.78 |
| 12-14 03:31 | +5 | HYPE | UP | 0.61 | 0.71 | 0.68 |
| 12-14 03:31 | +10 stop | DOGE | UP | 0.68 | 0.78 | 0.71 |
| 12-14 03:31 | +20 | DOGE | UP | 0.68 | open |  |
| 12-14 03:31 | +15 | DOGE | UP | 0.68 | open |  |
| 12-14 03:31 | +10 | DOGE | UP | 0.68 | 0.78 | 0.71 |
| 12-14 03:31 | +5 | DOGE | UP | 0.68 | 0.74 | 0.30 |
| 12-14 03:31 | +10 stop | XRP | UP | 0.68 | 0.51 | -2.04 |
| 12-14 03:31 | +20 | XRP | UP | 0.68 | open |  |
| 12-14 03:31 | +15 | XRP | UP | 0.68 | open |  |
| 12-14 03:31 | +10 | XRP | UP | 0.68 | open |  |
| 12-14 03:31 | +5 | XRP | UP | 0.68 | open |  |
| 12-14 03:31 | +10 stop | NEAR | UP | 0.62 | 0.46 | -1.95 |
| 12-14 03:31 | +20 | NEAR | UP | 0.63 | open |  |
| 12-14 03:31 | +15 | NEAR | UP | 0.63 | open |  |
| 12-14 03:31 | +10 | NEAR | UP | 0.63 | open |  |
| 12-14 03:31 | +5 | NEAR | UP | 0.63 | 0.69 | 0.28 |

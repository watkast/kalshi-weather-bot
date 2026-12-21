# Range-Scalp Bot

*Updated Mon Dec 21 04:14 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 94276 | 82237 | 12039 (246) | 3 | $-25295.16 | -4.3% |
| **+10¢** | 69857 | 55770 | 14087 (303) | 4 | $-23939.98 | -5.5% |
| **+15¢** | 58457 | 43306 | 15151 (385) | 4 | $-21447.40 | -5.9% |
| **+20¢** | 51995 | 36068 | 15927 (470) | 6 | $-19296.55 | -5.9% |
| **+10¢ (15¢ stop)** | 113922 | 113594 | 328 (198) | 0 | $-41292.46 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-21 04:13 | +5 | SOL | UP | 0.60 | 0.85 | 2.24 |
| 12-21 04:12 | +10 stop | XRP | UP | 0.54 | 0.16 | -4.08 |
| 12-21 04:12 | +5 | SOL | UP | 0.62 | 0.69 | 0.38 |
| 12-21 04:12 | +10 stop | DOGE | DOWN | 0.67 | 0.91 | 2.15 |
| 12-21 04:12 | +10 stop | SOL | UP | 0.64 | 0.38 | -2.94 |
| 12-21 04:12 | +10 | SOL | UP | 0.64 | 0.85 | 1.84 |
| 12-21 04:12 | +5 | SOL | UP | 0.64 | 0.72 | 0.48 |
| 12-21 04:11 | +10 stop | XRP | DOWN | 0.65 | 0.50 | -1.84 |
| 12-21 04:11 | +5 | DOGE | UP | 0.57 | open |  |
| 12-21 04:11 | +10 stop | ETH | UP | 0.53 | 0.65 | 0.86 |
| 12-21 04:11 | +15 | ETH | UP | 0.51 | 0.77 | 2.29 |
| 12-21 04:11 | +10 | ETH | UP | 0.51 | 0.65 | 1.06 |
| 12-21 04:11 | +5 | ETH | UP | 0.51 | 0.65 | 1.06 |
| 12-21 04:11 | +10 stop | DOGE | UP | 0.59 | 0.38 | -2.44 |
| 12-21 04:11 | +20 | DOGE | UP | 0.58 | open |  |
| 12-21 04:11 | +10 | DOGE | UP | 0.58 | open |  |
| 12-21 04:11 | +5 | DOGE | UP | 0.58 | 0.67 | 0.56 |
| 12-21 04:10 | +10 stop | HYPE | UP | 0.63 | 0.21 | -4.49 |
| 12-21 04:10 | +20 | HYPE | UP | 0.63 | open |  |
| 12-21 04:10 | +15 | HYPE | UP | 0.63 | open |  |
| 12-21 04:10 | +10 | HYPE | UP | 0.63 | open |  |
| 12-21 04:10 | +5 | HYPE | UP | 0.64 | 0.71 | 0.39 |
| 12-21 04:10 | +10 stop | BTC | UP | 0.49 | 0.33 | -1.94 |
| 12-21 04:10 | +10 | BTC | UP | 0.49 | open |  |
| 12-21 04:10 | +10 stop | BTC | UP | 0.57 | 0.69 | 0.87 |
| 12-21 04:10 | +10 | BTC | UP | 0.58 | 0.69 | 0.77 |
| 12-21 04:10 | +10 stop | XRP | UP | 0.59 | 0.38 | -2.44 |
| 12-21 04:09 | +10 stop | NEAR | DOWN | 0.67 | 0.78 | 0.81 |
| 12-21 04:09 | +10 | NEAR | DOWN | 0.67 | 0.78 | 0.81 |
| 12-21 04:09 | +10 stop | BNB | DOWN | 0.51 | 0.68 | 1.36 |
| 12-21 04:09 | +10 stop | XRP | DOWN | 0.60 | 0.45 | -1.85 |
| 12-21 04:09 | +10 stop | SOL | UP | 0.68 | 0.83 | 1.24 |
| 12-21 04:07 | +10 stop | XRP | DOWN | 0.64 | 0.49 | -1.85 |
| 12-21 04:07 | +15 | DOGE | UP | 0.71 | open |  |
| 12-21 04:07 | +5 | ETH | UP | 0.65 | 0.72 | 0.39 |
| 12-21 04:07 | +10 stop | NEAR | UP | 0.60 | 0.32 | -3.13 |
| 12-21 04:07 | +10 stop | SOL | UP | 0.57 | 0.67 | 0.66 |
| 12-21 04:07 | +10 stop | DOGE | UP | 0.64 | 0.77 | 1.01 |
| 12-21 04:07 | +5 | NEAR | UP | 0.65 | 0.84 | 1.64 |
| 12-21 04:07 | +10 stop | BNB | UP | 0.58 | 0.38 | -2.35 |

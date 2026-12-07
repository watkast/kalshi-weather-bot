# Range-Scalp Bot

*Updated Mon Dec 07 21:41 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 82133 | 71620 | 10513 (195) | 1 | $-22383.04 | -4.3% |
| **+10¢** | 61050 | 48748 | 12302 (243) | 2 | $-21171.56 | -5.5% |
| **+15¢** | 51123 | 37887 | 13236 (307) | 2 | $-19075.81 | -5.9% |
| **+20¢** | 45498 | 31571 | 13927 (382) | 2 | $-17293.69 | -6.1% |
| **+10¢ (15¢ stop)** | 99768 | 99506 | 262 (156) | 1 | $-36859.25 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-07 21:40 | +10 stop | BTC | DOWN | 0.64 | open |  |
| 12-07 21:40 | +10 | BTC | DOWN | 0.66 | open |  |
| 12-07 21:40 | +5 | BTC | DOWN | 0.66 | 0.73 | 0.40 |
| 12-07 21:39 | +10 stop | BTC | DOWN | 0.50 | 0.63 | 0.95 |
| 12-07 21:39 | +20 | BTC | DOWN | 0.50 | 0.70 | 1.67 |
| 12-07 21:39 | +15 | BTC | DOWN | 0.50 | 0.69 | 1.57 |
| 12-07 21:39 | +10 | BTC | DOWN | 0.48 | 0.58 | 0.64 |
| 12-07 21:39 | +5 | BTC | DOWN | 0.49 | 0.58 | 0.54 |
| 12-07 21:39 | +10 stop | NEAR | DOWN | 0.66 | 0.49 | -2.04 |
| 12-07 21:39 | +20 | NEAR | DOWN | 0.66 | open |  |
| 12-07 21:39 | +15 | NEAR | DOWN | 0.67 | open |  |
| 12-07 21:39 | +10 | NEAR | DOWN | 0.67 | open |  |
| 12-07 21:39 | +5 | NEAR | DOWN | 0.67 | open |  |
| 12-07 21:37 | +10 stop | BTC | DOWN | 0.67 | 0.78 | 0.81 |
| 12-07 21:37 | +10 | BTC | DOWN | 0.69 | 0.79 | 0.73 |
| 12-07 21:36 | +5 | BTC | DOWN | 0.63 | 0.72 | 0.58 |
| 12-07 21:35 | +10 stop | HYPE | DOWN | 0.62 | 0.77 | 1.15 |
| 12-07 21:35 | +10 | HYPE | DOWN | 0.55 | 0.68 | 0.96 |
| 12-07 21:35 | +5 | HYPE | DOWN | 0.55 | 0.68 | 0.96 |
| 12-07 21:33 | +10 stop | BNB | DOWN | 0.63 | 0.75 | 0.89 |
| 12-07 21:33 | +10 | BNB | DOWN | 0.63 | 0.75 | 0.89 |
| 12-07 21:33 | +5 | BNB | DOWN | 0.63 | 0.72 | 0.58 |
| 12-07 21:33 | +5 | XRP | DOWN | 0.62 | 0.70 | 0.48 |
| 12-07 21:32 | +10 stop | NEAR | DOWN | 0.67 | 0.77 | 0.71 |
| 12-07 21:32 | +10 | NEAR | DOWN | 0.65 | 0.77 | 0.91 |
| 12-07 21:32 | +5 | NEAR | DOWN | 0.65 | 0.70 | 0.19 |
| 12-07 21:32 | +5 | BNB | DOWN | 0.59 | 0.66 | 0.37 |
| 12-07 21:32 | +10 stop | HYPE | DOWN | 0.69 | 0.54 | -1.83 |
| 12-07 21:32 | +20 | HYPE | DOWN | 0.70 | 0.91 | 1.91 |
| 12-07 21:32 | +15 | HYPE | DOWN | 0.69 | 0.84 | 1.25 |
| 12-07 21:32 | +10 | HYPE | DOWN | 0.67 | 0.77 | 0.75 |
| 12-07 21:32 | +5 | HYPE | DOWN | 0.67 | 0.74 | 0.44 |
| 12-07 21:31 | +10 stop | BTC | DOWN | 0.54 | 0.64 | 0.65 |
| 12-07 21:31 | +20 | BTC | DOWN | 0.54 | 0.78 | 2.09 |
| 12-07 21:31 | +15 | BTC | DOWN | 0.54 | 0.72 | 1.47 |
| 12-07 21:31 | +10 | BTC | DOWN | 0.54 | 0.64 | 0.65 |
| 12-07 21:31 | +5 | BTC | DOWN | 0.55 | 0.63 | 0.45 |
| 12-07 21:31 | +10 stop | NEAR | DOWN | 0.55 | 0.65 | 0.66 |
| 12-07 21:31 | +20 | NEAR | DOWN | 0.55 | 0.77 | 1.89 |
| 12-07 21:31 | +15 | NEAR | DOWN | 0.55 | 0.70 | 1.17 |

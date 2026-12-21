# Range-Scalp Bot

*Updated Mon Dec 21 00:24 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 93993 | 81986 | 12007 (246) | 4 | $-25245.26 | -4.3% |
| **+10¢** | 69649 | 55594 | 14055 (303) | 6 | $-23931.86 | -5.5% |
| **+15¢** | 58286 | 43175 | 15111 (385) | 6 | $-21419.37 | -5.9% |
| **+20¢** | 51837 | 35951 | 15886 (470) | 7 | $-19297.82 | -5.9% |
| **+10¢ (15¢ stop)** | 113576 | 113248 | 328 (198) | 4 | $-41146.84 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-21 00:24 | +10 stop | BTC | UP | 0.51 | open |  |
| 12-21 00:24 | +10 stop | XRP | UP | 0.59 | open |  |
| 12-21 00:24 | +10 stop | SOL | UP | 0.61 | open |  |
| 12-21 00:23 | +10 stop | HYPE | UP | 0.65 | 0.83 | 1.54 |
| 12-21 00:23 | +5 | HYPE | UP | 0.65 | 0.73 | 0.50 |
| 12-21 00:23 | +10 stop | BTC | UP | 0.56 | 0.66 | 0.66 |
| 12-21 00:22 | +10 stop | XRP | DOWN | 0.60 | 0.34 | -2.93 |
| 12-21 00:22 | +10 stop | SOL | DOWN | 0.64 | 0.45 | -2.25 |
| 12-21 00:21 | +5 | XRP | UP | 0.62 | open |  |
| 12-21 00:20 | +10 stop | BTC | UP | 0.69 | 0.51 | -2.13 |
| 12-21 00:20 | +20 | BTC | UP | 0.69 | open |  |
| 12-21 00:20 | +15 | BTC | UP | 0.70 | open |  |
| 12-21 00:20 | +10 | BTC | UP | 0.70 | open |  |
| 12-21 00:20 | +5 | BTC | UP | 0.70 | open |  |
| 12-21 00:20 | +5 | XRP | UP | 0.59 | 0.65 | 0.27 |
| 12-21 00:20 | +10 stop | SOL | UP | 0.53 | 0.32 | -2.44 |
| 12-21 00:19 | +5 | ETH | DOWN | 0.61 | 0.68 | 0.37 |
| 12-21 00:19 | +10 stop | HYPE | UP | 0.67 | 0.80 | 1.02 |
| 12-21 00:19 | +5 | HYPE | UP | 0.67 | 0.73 | 0.30 |
| 12-21 00:19 | +5 | XRP | UP | 0.55 | 0.65 | 0.66 |
| 12-21 00:19 | +5 | ETH | DOWN | 0.54 | 0.60 | 0.25 |
| 12-21 00:18 | +10 stop | BNB | UP | 0.60 | 0.71 | 0.79 |
| 12-21 00:18 | +5 | DOGE | DOWN | 0.70 | 0.76 | 0.32 |
| 12-21 00:18 | +10 stop | BTC | UP | 0.47 | 0.60 | 0.95 |
| 12-21 00:18 | +20 | BTC | UP | 0.47 | 0.73 | 2.28 |
| 12-21 00:18 | +15 | BTC | UP | 0.47 | 0.73 | 2.28 |
| 12-21 00:18 | +10 | BTC | UP | 0.47 | 0.60 | 0.95 |
| 12-21 00:18 | +5 | BTC | UP | 0.48 | 0.60 | 0.85 |
| 12-21 00:18 | +10 stop | XRP | UP | 0.56 | 0.38 | -2.15 |
| 12-21 00:18 | +20 | XRP | UP | 0.56 | open |  |
| 12-21 00:18 | +15 | XRP | UP | 0.56 | open |  |
| 12-21 00:18 | +10 | XRP | UP | 0.56 | open |  |
| 12-21 00:18 | +5 | XRP | UP | 0.55 | 0.65 | 0.66 |
| 12-21 00:18 | +5 | DOGE | DOWN | 0.57 | 0.63 | 0.25 |
| 12-21 00:18 | +10 stop | SOL | UP | 0.65 | 0.48 | -2.04 |
| 12-21 00:18 | +20 | SOL | UP | 0.65 | open |  |
| 12-21 00:18 | +15 | SOL | UP | 0.65 | open |  |
| 12-21 00:18 | +10 | SOL | UP | 0.65 | open |  |
| 12-21 00:18 | +5 | SOL | UP | 0.65 | open |  |
| 12-21 00:17 | +5 | HYPE | DOWN | 0.50 | 0.65 | 1.16 |

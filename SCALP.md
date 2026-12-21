# Range-Scalp Bot

*Updated Mon Dec 21 00:12 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 93971 | 81968 | 12003 (246) | 4 | $-25228.33 | -4.3% |
| **+10¢** | 69640 | 55590 | 14050 (303) | 5 | $-23905.15 | -5.5% |
| **+15¢** | 58277 | 43171 | 15106 (385) | 5 | $-21394.82 | -5.9% |
| **+20¢** | 51829 | 35948 | 15881 (470) | 5 | $-19273.03 | -5.9% |
| **+10¢ (15¢ stop)** | 113560 | 113232 | 328 (198) | 0 | $-41135.40 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-21 00:08 | +10 stop | BTC | DOWN | 0.58 | 0.71 | 0.97 |
| 12-21 00:07 | +10 stop | DOGE | DOWN | 0.69 | 0.87 | 1.57 |
| 12-21 00:07 | +15 | DOGE | DOWN | 0.69 | 0.87 | 1.57 |
| 12-21 00:07 | +10 | DOGE | DOWN | 0.69 | 0.87 | 1.57 |
| 12-21 00:07 | +10 stop | ZEC | DOWN | 0.54 | 0.64 | 0.65 |
| 12-21 00:07 | +10 stop | BTC | DOWN | 0.71 | 0.55 | -1.93 |
| 12-21 00:07 | +10 stop | BNB | DOWN | 0.70 | 0.92 | 2.01 |
| 12-21 00:07 | +10 stop | ETH | DOWN | 0.63 | 0.76 | 1.00 |
| 12-21 00:06 | +5 | DOGE | DOWN | 0.68 | 0.87 | 1.66 |
| 12-21 00:06 | +5 | BTC | DOWN | 0.66 | 0.71 | 0.19 |
| 12-21 00:06 | +5 | SOL | DOWN | 0.70 | 0.79 | 0.63 |
| 12-21 00:05 | +5 | ZEC | UP | 0.62 | open |  |
| 12-21 00:05 | +10 stop | NEAR | DOWN | 0.69 | 0.84 | 1.25 |
| 12-21 00:05 | +10 | NEAR | DOWN | 0.69 | 0.84 | 1.25 |
| 12-21 00:05 | +5 | NEAR | DOWN | 0.69 | 0.84 | 1.25 |
| 12-21 00:05 | +10 stop | ETH | UP | 0.64 | 0.49 | -1.85 |
| 12-21 00:05 | +5 | BTC | DOWN | 0.53 | 0.58 | 0.14 |
| 12-21 00:04 | +10 stop | DOGE | DOWN | 0.53 | 0.65 | 0.86 |
| 12-21 00:04 | +10 stop | BTC | UP | 0.53 | 0.32 | -2.44 |
| 12-21 00:04 | +20 | BTC | UP | 0.53 | open |  |
| 12-21 00:04 | +15 | BTC | UP | 0.53 | open |  |
| 12-21 00:04 | +10 | BTC | UP | 0.53 | open |  |
| 12-21 00:04 | +5 | BTC | UP | 0.53 | 0.62 | 0.55 |
| 12-21 00:03 | +10 stop | HYPE | DOWN | 0.63 | 0.77 | 1.11 |
| 12-21 00:03 | +10 stop | BNB | UP | 0.61 | 0.46 | -1.85 |
| 12-21 00:03 | +20 | BNB | UP | 0.61 | open |  |
| 12-21 00:03 | +15 | BNB | UP | 0.60 | open |  |
| 12-21 00:03 | +10 | BNB | UP | 0.59 | open |  |
| 12-21 00:03 | +5 | BNB | UP | 0.59 | open |  |
| 12-21 00:03 | +10 stop | ETH | UP | 0.63 | 0.48 | -1.85 |
| 12-21 00:03 | +20 | ETH | UP | 0.63 | open |  |
| 12-21 00:03 | +15 | ETH | UP | 0.63 | open |  |
| 12-21 00:03 | +10 | ETH | UP | 0.63 | open |  |
| 12-21 00:03 | +5 | ETH | UP | 0.63 | open |  |
| 12-21 00:02 | +10 stop | XRP | DOWN | 0.60 | 0.71 | 0.78 |
| 12-21 00:02 | +20 | XRP | DOWN | 0.60 | 0.82 | 1.92 |
| 12-21 00:02 | +15 | XRP | DOWN | 0.60 | 0.75 | 1.19 |
| 12-21 00:02 | +10 | XRP | DOWN | 0.60 | 0.71 | 0.78 |
| 12-21 00:02 | +5 | XRP | DOWN | 0.60 | 0.71 | 0.78 |
| 12-21 00:01 | +10 stop | NEAR | DOWN | 0.58 | 0.68 | 0.66 |

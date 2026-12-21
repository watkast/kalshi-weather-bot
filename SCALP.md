# Range-Scalp Bot

*Updated Mon Dec 21 08:39 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 94557 | 82477 | 12080 (246) | 1 | $-25405.54 | -4.3% |
| **+10¢** | 70064 | 55933 | 14131 (303) | 1 | $-24034.59 | -5.5% |
| **+15¢** | 58628 | 43432 | 15196 (385) | 3 | $-21522.41 | -5.9% |
| **+20¢** | 52158 | 36180 | 15978 (471) | 3 | $-19364.91 | -5.9% |
| **+10¢ (15¢ stop)** | 114245 | 113917 | 328 (198) | 0 | $-41301.40 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-21 08:38 | +10 stop | SOL | DOWN | 0.55 | 0.40 | -1.85 |
| 12-21 08:36 | +10 stop | XRP | UP | 0.70 | 0.80 | 0.73 |
| 12-21 08:36 | +10 | XRP | UP | 0.70 | 0.80 | 0.73 |
| 12-21 08:36 | +5 | XRP | UP | 0.70 | 0.77 | 0.42 |
| 12-21 08:36 | +10 stop | BNB | UP | 0.57 | 0.68 | 0.76 |
| 12-21 08:35 | +10 stop | BTC | UP | 0.71 | 0.83 | 0.95 |
| 12-21 08:35 | +15 | BTC | UP | 0.71 | open |  |
| 12-21 08:35 | +10 | BTC | UP | 0.71 | 0.83 | 0.95 |
| 12-21 08:35 | +5 | BTC | UP | 0.70 | 0.78 | 0.52 |
| 12-21 08:35 | +10 stop | ZEC | DOWN | 0.62 | 0.42 | -2.35 |
| 12-21 08:35 | +5 | HYPE | UP | 0.62 | 0.75 | 1.01 |
| 12-21 08:34 | +10 stop | BNB | UP | 0.66 | 0.50 | -1.94 |
| 12-21 08:34 | +10 | BNB | UP | 0.66 | 0.79 | 1.02 |
| 12-21 08:34 | +5 | BNB | UP | 0.66 | 0.72 | 0.29 |
| 12-21 08:34 | +5 | SOL | UP | 0.63 | open |  |
| 12-21 08:34 | +10 stop | HYPE | UP | 0.71 | 0.81 | 0.74 |
| 12-21 08:33 | +10 stop | ZEC | UP | 0.60 | 0.43 | -2.04 |
| 12-21 08:32 | +5 | HYPE | UP | 0.58 | 0.65 | 0.36 |
| 12-21 08:31 | +5 | HYPE | UP | 0.60 | 0.66 | 0.29 |
| 12-21 08:31 | +5 | BTC | UP | 0.62 | 0.75 | 0.99 |
| 12-21 08:31 | +10 stop | BNB | UP | 0.63 | 0.73 | 0.69 |
| 12-21 08:31 | +20 | BNB | UP | 0.63 | open |  |
| 12-21 08:31 | +15 | BNB | UP | 0.63 | 0.79 | 1.31 |
| 12-21 08:31 | +10 | BNB | UP | 0.63 | 0.73 | 0.69 |
| 12-21 08:31 | +5 | BNB | UP | 0.63 | 0.73 | 0.69 |
| 12-21 08:31 | +10 stop | SOL | UP | 0.60 | 0.42 | -2.15 |
| 12-21 08:31 | +20 | SOL | UP | 0.60 | open |  |
| 12-21 08:31 | +15 | SOL | UP | 0.60 | open |  |
| 12-21 08:31 | +10 | SOL | UP | 0.60 | open |  |
| 12-21 08:31 | +5 | SOL | UP | 0.60 | 0.65 | 0.17 |
| 12-21 08:31 | +10 stop | BTC | UP | 0.60 | 0.75 | 1.19 |
| 12-21 08:31 | +20 | BTC | UP | 0.60 | 0.83 | 2.03 |
| 12-21 08:31 | +15 | BTC | UP | 0.60 | 0.75 | 1.19 |
| 12-21 08:31 | +10 | BTC | UP | 0.60 | 0.75 | 1.19 |
| 12-21 08:31 | +5 | BTC | UP | 0.60 | 0.65 | 0.17 |
| 12-21 08:31 | +10 stop | ZEC | UP | 0.69 | 0.49 | -2.33 |
| 12-21 08:31 | +20 | ZEC | UP | 0.69 | open |  |
| 12-21 08:31 | +15 | ZEC | UP | 0.71 | open |  |
| 12-21 08:31 | +10 | ZEC | UP | 0.71 | 0.82 | 0.84 |
| 12-21 08:31 | +5 | ZEC | UP | 0.71 | 0.77 | 0.32 |

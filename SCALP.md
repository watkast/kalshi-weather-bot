# Range-Scalp Bot

*Updated Fri Dec 25 19:58 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 100426 | 87623 | 12803 (263) | 1 | $-26870.63 | -4.3% |
| **+10¢** | 74295 | 59303 | 14992 (321) | 1 | $-25534.50 | -5.5% |
| **+15¢** | 62167 | 46058 | 16109 (404) | 2 | $-22781.28 | -5.8% |
| **+20¢** | 55287 | 38330 | 16957 (503) | 5 | $-20547.45 | -5.9% |
| **+10¢ (15¢ stop)** | 120963 | 120603 | 360 (214) | 1 | $-43251.60 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-25 19:58 | +10 stop | DOGE | DOWN | 0.68 | open |  |
| 12-25 19:57 | +10 stop | BTC | DOWN | 0.43 | 0.57 | 1.04 |
| 12-25 19:56 | +10 stop | DOGE | DOWN | 0.68 | 0.53 | -1.84 |
| 12-25 19:56 | +5 | HYPE | DOWN | 0.60 | open |  |
| 12-25 19:56 | +10 stop | XRP | DOWN | 0.59 | 0.69 | 0.68 |
| 12-25 19:56 | +15 | XRP | DOWN | 0.59 | 0.76 | 1.40 |
| 12-25 19:56 | +10 | XRP | DOWN | 0.59 | 0.69 | 0.68 |
| 12-25 19:56 | +5 | XRP | DOWN | 0.59 | 0.64 | 0.16 |
| 12-25 19:56 | +10 stop | HYPE | DOWN | 0.54 | 0.25 | -3.22 |
| 12-25 19:56 | +15 | HYPE | DOWN | 0.53 | open |  |
| 12-25 19:56 | +10 | HYPE | DOWN | 0.53 | open |  |
| 12-25 19:56 | +5 | HYPE | DOWN | 0.54 | 0.62 | 0.45 |
| 12-25 19:55 | +10 stop | DOGE | UP | 0.59 | 0.78 | 1.60 |
| 12-25 19:54 | +10 stop | NEAR | DOWN | 0.66 | 0.76 | 0.71 |
| 12-25 19:53 | +10 stop | BTC | UP | 0.62 | 0.72 | 0.68 |
| 12-25 19:53 | +10 stop | BNB | DOWN | 0.66 | 0.80 | 1.12 |
| 12-25 19:52 | +5 | SOL | DOWN | 0.62 | 0.69 | 0.38 |
| 12-25 19:52 | +10 stop | BNB | DOWN | 0.48 | 0.58 | 0.64 |
| 12-25 19:52 | +10 stop | HYPE | DOWN | 0.63 | 0.74 | 0.79 |
| 12-25 19:52 | +10 | HYPE | DOWN | 0.63 | 0.74 | 0.79 |
| 12-25 19:52 | +5 | HYPE | DOWN | 0.63 | 0.69 | 0.28 |
| 12-25 19:52 | +5 | SOL | DOWN | 0.62 | 0.68 | 0.27 |
| 12-25 19:51 | +5 | SOL | DOWN | 0.64 | 0.71 | 0.38 |
| 12-25 19:51 | +10 stop | XRP | DOWN | 0.63 | 0.75 | 0.89 |
| 12-25 19:51 | +5 | XRP | DOWN | 0.63 | 0.68 | 0.17 |
| 12-25 19:50 | +5 | ZEC | DOWN | 0.70 | 0.86 | 1.36 |
| 12-25 19:50 | +10 stop | NEAR | DOWN | 0.70 | 0.54 | -1.93 |
| 12-25 19:50 | +10 stop | DOGE | UP | 0.67 | 0.50 | -2.04 |
| 12-25 19:50 | +10 stop | XRP | DOWN | 0.60 | 0.74 | 1.09 |
| 12-25 19:50 | +10 stop | HYPE | UP | 0.48 | 0.60 | 0.85 |
| 12-25 19:50 | +10 stop | ETH | DOWN | 0.56 | 0.66 | 0.66 |
| 12-25 19:49 | +10 stop | BNB | UP | 0.63 | 0.47 | -1.95 |
| 12-25 19:49 | +10 stop | ZEC | DOWN | 0.62 | 0.86 | 2.14 |
| 12-25 19:49 | +10 | ZEC | DOWN | 0.62 | 0.86 | 2.14 |
| 12-25 19:49 | +5 | ZEC | DOWN | 0.62 | 0.68 | 0.27 |
| 12-25 19:49 | +10 stop | SOL | DOWN | 0.66 | 0.77 | 0.81 |
| 12-25 19:49 | +10 | SOL | DOWN | 0.67 | 0.77 | 0.71 |
| 12-25 19:49 | +5 | SOL | DOWN | 0.66 | 0.71 | 0.24 |
| 12-25 19:49 | +10 stop | DOGE | UP | 0.63 | 0.75 | 0.89 |
| 12-25 19:49 | +10 stop | BTC | UP | 0.67 | 0.77 | 0.71 |

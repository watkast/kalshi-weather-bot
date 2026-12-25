# Range-Scalp Bot

*Updated Fri Dec 25 17:15 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 100213 | 87424 | 12789 (263) | 1 | $-26900.42 | -4.3% |
| **+10¢** | 74148 | 59173 | 14975 (321) | 1 | $-25576.94 | -5.5% |
| **+15¢** | 62048 | 45954 | 16094 (404) | 1 | $-22857.62 | -5.9% |
| **+20¢** | 55187 | 38250 | 16937 (503) | 1 | $-20601.15 | -6.0% |
| **+10¢ (15¢ stop)** | 120697 | 120337 | 360 (214) | 0 | $-43162.28 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-25 17:10 | +5 | BNB | DOWN | 0.65 | 0.71 | 0.29 |
| 12-25 17:10 | +10 stop | BTC | DOWN | 0.66 | 0.80 | 1.12 |
| 12-25 17:10 | +10 | BTC | DOWN | 0.67 | 0.80 | 1.02 |
| 12-25 17:10 | +5 | BTC | DOWN | 0.67 | 0.72 | 0.19 |
| 12-25 17:09 | +5 | BNB | DOWN | 0.52 | 0.63 | 0.75 |
| 12-25 17:09 | +10 stop | HYPE | DOWN | 0.71 | 0.87 | 1.37 |
| 12-25 17:08 | +10 stop | NEAR | DOWN | 0.61 | 0.82 | 1.83 |
| 12-25 17:08 | +5 | NEAR | DOWN | 0.61 | 0.70 | 0.59 |
| 12-25 17:07 | +10 stop | NEAR | UP | 0.53 | 0.36 | -2.05 |
| 12-25 17:06 | +5 | NEAR | DOWN | 0.57 | 0.63 | 0.25 |
| 12-25 17:06 | +10 stop | HYPE | DOWN | 0.57 | 0.73 | 1.28 |
| 12-25 17:06 | +20 | NEAR | DOWN | 0.54 | 0.82 | 2.51 |
| 12-25 17:06 | +15 | NEAR | DOWN | 0.54 | 0.70 | 1.27 |
| 12-25 17:06 | +5 | NEAR | DOWN | 0.54 | 0.63 | 0.55 |
| 12-25 17:05 | +5 | ZEC | DOWN | 0.67 | 0.72 | 0.19 |
| 12-25 17:04 | +10 stop | ZEC | DOWN | 0.61 | 0.72 | 0.78 |
| 12-25 17:04 | +20 | ZEC | DOWN | 0.61 | 0.83 | 1.93 |
| 12-25 17:04 | +15 | ZEC | DOWN | 0.61 | 0.76 | 1.20 |
| 12-25 17:04 | +10 | ZEC | DOWN | 0.61 | 0.72 | 0.78 |
| 12-25 17:04 | +5 | ZEC | DOWN | 0.61 | 0.66 | 0.17 |
| 12-25 17:03 | +10 stop | HYPE | DOWN | 0.58 | 0.70 | 0.87 |
| 12-25 17:03 | +10 stop | BNB | DOWN | 0.60 | 0.71 | 0.78 |
| 12-25 17:03 | +10 | BNB | DOWN | 0.60 | 0.71 | 0.78 |
| 12-25 17:03 | +10 stop | NEAR | DOWN | 0.68 | 0.44 | -2.74 |
| 12-25 17:03 | +10 | NEAR | DOWN | 0.68 | 0.82 | 1.13 |
| 12-25 17:03 | +5 | NEAR | DOWN | 0.68 | 0.77 | 0.61 |
| 12-25 17:02 | +5 | DOGE | DOWN | 0.66 | 0.75 | 0.60 |
| 12-25 17:02 | +5 | SOL | DOWN | 0.71 | 0.77 | 0.32 |
| 12-25 17:02 | +5 | BNB | DOWN | 0.63 | 0.68 | 0.17 |
| 12-25 17:01 | +10 stop | HYPE | UP | 0.55 | 0.40 | -1.85 |
| 12-25 17:01 | +20 | HYPE | UP | 0.55 | open |  |
| 12-25 17:01 | +15 | HYPE | UP | 0.54 | open |  |
| 12-25 17:01 | +10 | HYPE | UP | 0.54 | open |  |
| 12-25 17:01 | +5 | HYPE | UP | 0.54 | open |  |
| 12-25 17:01 | +10 stop | DOGE | DOWN | 0.54 | 0.68 | 1.06 |
| 12-25 17:01 | +20 | DOGE | DOWN | 0.54 | 0.75 | 1.78 |
| 12-25 17:01 | +15 | DOGE | DOWN | 0.54 | 0.75 | 1.78 |
| 12-25 17:01 | +10 | DOGE | DOWN | 0.54 | 0.68 | 1.06 |
| 12-25 17:01 | +5 | DOGE | DOWN | 0.54 | 0.59 | 0.15 |
| 12-25 17:01 | +10 stop | ETH | DOWN | 0.66 | 0.77 | 0.81 |

# Range-Scalp Bot

*Updated Fri Dec 25 20:59 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 100526 | 87713 | 12813 (263) | 2 | $-26874.32 | -4.3% |
| **+10¢** | 74364 | 59356 | 15008 (321) | 2 | $-25569.69 | -5.5% |
| **+15¢** | 62221 | 46093 | 16128 (405) | 2 | $-22829.30 | -5.9% |
| **+20¢** | 55336 | 38356 | 16980 (504) | 3 | $-20618.84 | -5.9% |
| **+10¢ (15¢ stop)** | 121066 | 120706 | 360 (214) | 0 | $-43281.52 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-25 20:59 | +10 stop | ZEC | DOWN | 0.37 | 0.55 | 1.45 |
| 12-25 20:59 | +15 | ZEC | DOWN | 0.37 | 0.55 | 1.45 |
| 12-25 20:59 | +10 | ZEC | DOWN | 0.37 | 0.55 | 1.45 |
| 12-25 20:58 | +10 stop | BNB | UP | 0.44 | 0.59 | 1.15 |
| 12-25 20:58 | +20 | BNB | UP | 0.44 | 0.69 | 2.17 |
| 12-25 20:58 | +15 | BNB | UP | 0.43 | 0.59 | 1.23 |
| 12-25 20:58 | +10 | BNB | UP | 0.41 | 0.59 | 1.44 |
| 12-25 20:58 | +5 | BNB | UP | 0.41 | 0.59 | 1.44 |
| 12-25 20:58 | +10 stop | BTC | DOWN | 0.62 | 0.80 | 1.51 |
| 12-25 20:58 | +20 | BTC | DOWN | 0.62 | 0.91 | 2.63 |
| 12-25 20:58 | +15 | BTC | DOWN | 0.62 | 0.80 | 1.51 |
| 12-25 20:58 | +10 | BTC | DOWN | 0.62 | 0.80 | 1.51 |
| 12-25 20:58 | +5 | BTC | DOWN | 0.62 | 0.80 | 1.51 |
| 12-25 20:57 | +10 stop | ZEC | DOWN | 0.52 | 0.68 | 1.26 |
| 12-25 20:57 | +20 | ZEC | DOWN | 0.52 | open |  |
| 12-25 20:57 | +15 | ZEC | DOWN | 0.52 | 0.68 | 1.26 |
| 12-25 20:57 | +10 | ZEC | DOWN | 0.52 | 0.68 | 1.26 |
| 12-25 20:55 | +5 | HYPE | DOWN | 0.56 | 0.82 | 2.31 |
| 12-25 20:55 | +10 stop | HYPE | DOWN | 0.57 | 0.82 | 2.21 |
| 12-25 20:55 | +10 stop | HYPE | UP | 0.39 | 0.53 | 1.05 |
| 12-25 20:54 | +10 stop | BNB | DOWN | 0.57 | 0.69 | 0.87 |
| 12-25 20:54 | +10 | BNB | DOWN | 0.57 | 0.69 | 0.87 |
| 12-25 20:54 | +5 | BNB | DOWN | 0.57 | 0.69 | 0.87 |
| 12-25 20:54 | +10 stop | ZEC | UP | 0.67 | 0.44 | -2.64 |
| 12-25 20:54 | +5 | ZEC | UP | 0.67 | 0.78 | 0.81 |
| 12-25 20:53 | +10 stop | BTC | UP | 0.62 | 0.47 | -1.85 |
| 12-25 20:53 | +10 stop | DOGE | DOWN | 0.60 | 0.75 | 1.19 |
| 12-25 20:53 | +10 stop | XRP | DOWN | 0.64 | 0.80 | 1.31 |
| 12-25 20:53 | +10 stop | HYPE | DOWN | 0.57 | 0.39 | -2.15 |
| 12-25 20:53 | +15 | HYPE | DOWN | 0.57 | 0.82 | 2.21 |
| 12-25 20:53 | +10 | HYPE | DOWN | 0.57 | 0.82 | 2.21 |
| 12-25 20:53 | +5 | HYPE | DOWN | 0.57 | 0.65 | 0.46 |
| 12-25 20:52 | +10 stop | BNB | DOWN | 0.67 | 0.78 | 0.81 |
| 12-25 20:52 | +20 | BNB | DOWN | 0.67 | 0.90 | 2.08 |
| 12-25 20:52 | +15 | BNB | DOWN | 0.67 | 0.86 | 1.65 |
| 12-25 20:52 | +10 | BNB | DOWN | 0.67 | 0.78 | 0.81 |
| 12-25 20:52 | +5 | BNB | DOWN | 0.67 | 0.78 | 0.81 |
| 12-25 20:51 | +10 stop | HYPE | DOWN | 0.63 | 0.78 | 1.20 |
| 12-25 20:51 | +15 | HYPE | DOWN | 0.63 | 0.78 | 1.20 |
| 12-25 20:51 | +10 | HYPE | DOWN | 0.63 | 0.78 | 1.20 |

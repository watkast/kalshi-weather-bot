# Range-Scalp Bot

*Updated Sat Dec 26 03:37 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 101001 | 88144 | 12857 (263) | 4 | $-26889.63 | -4.2% |
| **+10¢** | 74686 | 59617 | 15069 (321) | 4 | $-25661.13 | -5.5% |
| **+15¢** | 62486 | 46292 | 16194 (405) | 4 | $-22916.14 | -5.8% |
| **+20¢** | 55576 | 38526 | 17050 (504) | 4 | $-20699.30 | -5.9% |
| **+10¢ (15¢ stop)** | 121595 | 121235 | 360 (214) | 3 | $-43399.56 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-26 03:36 | +10 stop | BNB | UP | 0.61 | open |  |
| 12-26 03:35 | +10 stop | HYPE | DOWN | 0.69 | 0.48 | -2.43 |
| 12-26 03:35 | +5 | HYPE | DOWN | 0.69 | open |  |
| 12-26 03:35 | +10 stop | ETH | UP | 0.70 | 0.80 | 0.73 |
| 12-26 03:35 | +10 | ETH | UP | 0.70 | 0.80 | 0.73 |
| 12-26 03:35 | +5 | ETH | UP | 0.70 | 0.75 | 0.21 |
| 12-26 03:35 | +10 stop | SOL | UP | 0.68 | open |  |
| 12-26 03:35 | +10 stop | XRP | UP | 0.62 | open |  |
| 12-26 03:34 | +10 stop | BNB | UP | 0.69 | 0.51 | -2.13 |
| 12-26 03:33 | +5 | XRP | DOWN | 0.61 | open |  |
| 12-26 03:33 | +10 stop | BNB | DOWN | 0.67 | 0.40 | -3.03 |
| 12-26 03:33 | +20 | BNB | DOWN | 0.67 | open |  |
| 12-26 03:33 | +15 | BNB | DOWN | 0.67 | open |  |
| 12-26 03:33 | +10 | BNB | DOWN | 0.67 | open |  |
| 12-26 03:33 | +5 | BNB | DOWN | 0.67 | open |  |
| 12-26 03:32 | +10 stop | HYPE | DOWN | 0.54 | 0.72 | 1.47 |
| 12-26 03:32 | +5 | HYPE | DOWN | 0.59 | 0.65 | 0.27 |
| 12-26 03:32 | +10 stop | SOL | DOWN | 0.60 | 0.40 | -2.34 |
| 12-26 03:32 | +20 | SOL | DOWN | 0.60 | open |  |
| 12-26 03:32 | +15 | SOL | DOWN | 0.60 | open |  |
| 12-26 03:32 | +10 | SOL | DOWN | 0.60 | open |  |
| 12-26 03:32 | +5 | SOL | DOWN | 0.60 | open |  |
| 12-26 03:32 | +10 stop | ZEC | UP | 0.61 | 0.82 | 1.82 |
| 12-26 03:32 | +10 | ZEC | UP | 0.61 | 0.82 | 1.82 |
| 12-26 03:32 | +5 | ZEC | UP | 0.61 | 0.66 | 0.17 |
| 12-26 03:31 | +5 | ZEC | UP | 0.62 | 0.69 | 0.38 |
| 12-26 03:31 | +10 stop | XRP | DOWN | 0.56 | 0.39 | -2.05 |
| 12-26 03:31 | +20 | XRP | DOWN | 0.56 | open |  |
| 12-26 03:31 | +15 | XRP | DOWN | 0.56 | open |  |
| 12-26 03:31 | +10 | XRP | DOWN | 0.56 | open |  |
| 12-26 03:31 | +5 | XRP | DOWN | 0.56 | 0.62 | 0.25 |
| 12-26 03:31 | +10 stop | BTC | UP | 0.53 | 0.77 | 2.09 |
| 12-26 03:31 | +10 | BTC | UP | 0.53 | 0.77 | 2.09 |
| 12-26 03:31 | +5 | BTC | UP | 0.53 | 0.62 | 0.55 |
| 12-26 03:31 | +10 stop | BTC | UP | 0.50 | 0.61 | 0.75 |
| 12-26 03:31 | +20 | BTC | UP | 0.49 | 0.77 | 2.49 |
| 12-26 03:31 | +15 | BTC | UP | 0.49 | 0.77 | 2.49 |
| 12-26 03:31 | +10 | BTC | UP | 0.49 | 0.61 | 0.85 |
| 12-26 03:31 | +5 | BTC | UP | 0.50 | 0.61 | 0.75 |
| 12-26 03:31 | +10 stop | DOGE | UP | 0.50 | 0.61 | 0.75 |

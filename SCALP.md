# Range-Scalp Bot

*Updated Sat Dec 12 00:41 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 84616 | 73803 | 10813 (212) | 2 | $-22867.61 | -4.3% |
| **+10¢** | 62830 | 50172 | 12658 (265) | 2 | $-21603.06 | -5.5% |
| **+15¢** | 52594 | 38959 | 13635 (331) | 3 | $-19597.38 | -5.9% |
| **+20¢** | 46812 | 32474 | 14338 (408) | 4 | $-17669.02 | -6.0% |
| **+10¢ (15¢ stop)** | 102639 | 102356 | 283 (172) | 0 | $-37759.25 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-12 00:40 | +5 | BNB | DOWN | 0.61 | open |  |
| 12-12 00:40 | +10 stop | BNB | DOWN | 0.62 | 0.17 | -4.79 |
| 12-12 00:39 | +5 | ZEC | DOWN | 0.68 | 0.81 | 1.00 |
| 12-12 00:38 | +10 stop | NEAR | UP | 0.62 | 0.83 | 1.83 |
| 12-12 00:38 | +10 stop | HYPE | DOWN | 0.68 | 0.79 | 0.82 |
| 12-12 00:38 | +10 stop | ZEC | DOWN | 0.69 | 0.81 | 0.94 |
| 12-12 00:38 | +20 | ZEC | DOWN | 0.70 | open |  |
| 12-12 00:38 | +10 | ZEC | DOWN | 0.70 | 0.81 | 0.84 |
| 12-12 00:38 | +5 | ZEC | DOWN | 0.70 | 0.75 | 0.21 |
| 12-12 00:38 | +5 | BTC | DOWN | 0.68 | 0.73 | 0.20 |
| 12-12 00:37 | +10 stop | BTC | DOWN | 0.68 | 0.84 | 1.34 |
| 12-12 00:36 | +10 stop | BNB | UP | 0.69 | 0.52 | -2.03 |
| 12-12 00:36 | +10 stop | HYPE | UP | 0.50 | 0.35 | -1.84 |
| 12-12 00:35 | +10 stop | ZEC | DOWN | 0.69 | 0.79 | 0.73 |
| 12-12 00:35 | +15 | ZEC | DOWN | 0.69 | open |  |
| 12-12 00:35 | +10 | ZEC | DOWN | 0.69 | 0.79 | 0.73 |
| 12-12 00:35 | +5 | ZEC | DOWN | 0.69 | 0.79 | 0.73 |
| 12-12 00:35 | +5 | XRP | DOWN | 0.66 | 0.77 | 0.81 |
| 12-12 00:34 | +10 stop | ETH | DOWN | 0.59 | 0.76 | 1.40 |
| 12-12 00:34 | +5 | HYPE | DOWN | 0.63 | 0.74 | 0.79 |
| 12-12 00:34 | +10 stop | DOGE | DOWN | 0.68 | 0.80 | 0.88 |
| 12-12 00:34 | +5 | DOGE | DOWN | 0.68 | 0.74 | 0.26 |
| 12-12 00:34 | +5 | ETH | DOWN | 0.69 | 0.76 | 0.42 |
| 12-12 00:34 | +10 stop | NEAR | UP | 0.65 | 0.75 | 0.71 |
| 12-12 00:33 | +10 stop | HYPE | DOWN | 0.60 | 0.44 | -1.95 |
| 12-12 00:33 | +10 | HYPE | DOWN | 0.60 | 0.74 | 1.09 |
| 12-12 00:33 | +5 | HYPE | DOWN | 0.60 | 0.69 | 0.58 |
| 12-12 00:33 | +5 | ETH | DOWN | 0.59 | 0.64 | 0.16 |
| 12-12 00:32 | +5 | DOGE | DOWN | 0.64 | 0.71 | 0.37 |
| 12-12 00:32 | +10 stop | HYPE | DOWN | 0.59 | 0.70 | 0.78 |
| 12-12 00:32 | +20 | HYPE | DOWN | 0.59 | 0.79 | 1.71 |
| 12-12 00:32 | +15 | HYPE | DOWN | 0.59 | 0.74 | 1.19 |
| 12-12 00:32 | +10 | HYPE | DOWN | 0.59 | 0.70 | 0.78 |
| 12-12 00:32 | +5 | HYPE | DOWN | 0.59 | 0.66 | 0.37 |
| 12-12 00:31 | +10 stop | BNB | DOWN | 0.57 | 0.34 | -2.64 |
| 12-12 00:31 | +20 | BNB | DOWN | 0.57 | open |  |
| 12-12 00:31 | +15 | BNB | DOWN | 0.57 | open |  |
| 12-12 00:31 | +10 | BNB | DOWN | 0.57 | open |  |
| 12-12 00:31 | +5 | BNB | DOWN | 0.57 | 0.64 | 0.35 |
| 12-12 00:31 | +10 stop | ETH | DOWN | 0.56 | 0.67 | 0.76 |

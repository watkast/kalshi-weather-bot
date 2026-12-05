# Range-Scalp Bot

*Updated Sat Dec 05 02:13 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 79264 | 69146 | 10118 (177) | 4 | $-21478.70 | -4.3% |
| **+10¢** | 58933 | 47090 | 11843 (223) | 5 | $-20312.48 | -5.5% |
| **+15¢** | 49361 | 36612 | 12749 (284) | 4 | $-18267.63 | -5.9% |
| **+20¢** | 43927 | 30508 | 13419 (357) | 4 | $-16571.32 | -6.0% |
| **+10¢ (15¢ stop)** | 96373 | 96137 | 236 (139) | 0 | $-35731.66 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-05 02:06 | +10 stop | HYPE | UP | 0.68 | 0.80 | 0.92 |
| 12-05 02:05 | +10 stop | DOGE | UP | 0.70 | 0.82 | 0.94 |
| 12-05 02:05 | +10 | DOGE | UP | 0.70 | 0.82 | 0.94 |
| 12-05 02:05 | +5 | DOGE | UP | 0.70 | 0.82 | 0.94 |
| 12-05 02:05 | +10 stop | BTC | UP | 0.66 | 0.77 | 0.81 |
| 12-05 02:05 | +5 | BTC | UP | 0.66 | 0.72 | 0.29 |
| 12-05 02:04 | +10 stop | ETH | UP | 0.71 | 0.84 | 1.05 |
| 12-05 02:04 | +10 stop | BNB | UP | 0.54 | 0.72 | 1.47 |
| 12-05 02:04 | +5 | BNB | UP | 0.53 | 0.58 | 0.14 |
| 12-05 02:04 | +10 stop | NEAR | UP | 0.56 | 0.70 | 1.09 |
| 12-05 02:04 | +20 | NEAR | UP | 0.55 | 0.86 | 2.86 |
| 12-05 02:04 | +15 | NEAR | UP | 0.55 | 0.70 | 1.20 |
| 12-05 02:04 | +5 | ZEC | DOWN | 0.70 | open |  |
| 12-05 02:04 | +5 | DOGE | UP | 0.57 | 0.63 | 0.25 |
| 12-05 02:04 | +5 | ZEC | DOWN | 0.62 | 0.68 | 0.27 |
| 12-05 02:03 | +10 stop | BTC | DOWN | 0.63 | 0.39 | -2.74 |
| 12-05 02:03 | +15 | BTC | DOWN | 0.63 | open |  |
| 12-05 02:03 | +10 | BTC | DOWN | 0.63 | open |  |
| 12-05 02:03 | +5 | BTC | DOWN | 0.63 | 0.68 | 0.17 |
| 12-05 02:03 | +5 | XRP | DOWN | 0.53 | open |  |
| 12-05 02:03 | +10 stop | BNB | DOWN | 0.55 | 0.38 | -2.05 |
| 12-05 02:03 | +10 | NEAR | DOWN | 0.60 | open |  |
| 12-05 02:03 | +5 | NEAR | DOWN | 0.60 | open |  |
| 12-05 02:03 | +10 stop | ETH | DOWN | 0.52 | 0.35 | -2.04 |
| 12-05 02:03 | +20 | ETH | DOWN | 0.51 | open |  |
| 12-05 02:03 | +15 | ETH | DOWN | 0.51 | open |  |
| 12-05 02:03 | +10 | ETH | DOWN | 0.52 | open |  |
| 12-05 02:03 | +5 | ETH | DOWN | 0.52 | open |  |
| 12-05 02:02 | +5 | BTC | DOWN | 0.59 | 0.69 | 0.68 |
| 12-05 02:02 | +10 | NEAR | DOWN | 0.59 | 0.69 | 0.68 |
| 12-05 02:02 | +5 | NEAR | DOWN | 0.59 | 0.69 | 0.68 |
| 12-05 02:02 | +10 stop | ZEC | DOWN | 0.67 | 0.52 | -1.84 |
| 12-05 02:02 | +20 | ZEC | DOWN | 0.68 | open |  |
| 12-05 02:02 | +15 | ZEC | DOWN | 0.67 | open |  |
| 12-05 02:02 | +10 | ZEC | DOWN | 0.67 | open |  |
| 12-05 02:02 | +5 | ZEC | DOWN | 0.67 | 0.73 | 0.30 |
| 12-05 02:02 | +10 stop | XRP | DOWN | 0.56 | 0.33 | -2.64 |
| 12-05 02:02 | +20 | XRP | DOWN | 0.56 | open |  |
| 12-05 02:02 | +15 | XRP | DOWN | 0.56 | open |  |
| 12-05 02:02 | +10 | XRP | DOWN | 0.55 | open |  |

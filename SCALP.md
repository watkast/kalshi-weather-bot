# Range-Scalp Bot

*Updated Sat Dec 26 07:43 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 101306 | 88412 | 12894 (263) | 1 | $-26977.79 | -4.2% |
| **+10¢** | 74892 | 59781 | 15111 (321) | 3 | $-25739.13 | -5.5% |
| **+15¢** | 62646 | 46404 | 16242 (405) | 3 | $-23020.14 | -5.9% |
| **+20¢** | 55725 | 38626 | 17099 (504) | 3 | $-20777.69 | -5.9% |
| **+10¢ (15¢ stop)** | 121942 | 121582 | 360 (214) | 0 | $-43495.75 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-26 07:42 | +5 | BNB | UP | 0.44 | 0.58 | 1.04 |
| 12-26 07:41 | +5 | BNB | UP | 0.50 | 0.56 | 0.24 |
| 12-26 07:40 | +10 | SOL | UP | 0.65 | open |  |
| 12-26 07:40 | +5 | SOL | UP | 0.64 | open |  |
| 12-26 07:40 | +10 stop | BNB | UP | 0.61 | 0.37 | -2.74 |
| 12-26 07:39 | +10 stop | SOL | UP | 0.70 | 0.29 | -4.40 |
| 12-26 07:39 | +10 stop | DOGE | DOWN | 0.56 | 0.66 | 0.66 |
| 12-26 07:39 | +20 | DOGE | DOWN | 0.56 | 0.82 | 2.31 |
| 12-26 07:39 | +15 | DOGE | DOWN | 0.56 | 0.82 | 2.31 |
| 12-26 07:39 | +10 | DOGE | DOWN | 0.56 | 0.66 | 0.66 |
| 12-26 07:39 | +5 | DOGE | DOWN | 0.56 | 0.66 | 0.66 |
| 12-26 07:38 | +10 stop | ETH | UP | 0.71 | 0.83 | 0.95 |
| 12-26 07:38 | +10 stop | SOL | DOWN | 0.64 | 0.43 | -2.45 |
| 12-26 07:38 | +10 stop | XRP | DOWN | 0.51 | 0.64 | 0.95 |
| 12-26 07:38 | +10 stop | ZEC | UP | 0.61 | 0.78 | 1.40 |
| 12-26 07:37 | +10 stop | XRP | DOWN | 0.54 | 0.66 | 0.86 |
| 12-26 07:36 | +10 stop | ZEC | DOWN | 0.67 | 0.48 | -2.24 |
| 12-26 07:36 | +10 stop | BTC | DOWN | 0.64 | 0.47 | -2.05 |
| 12-26 07:35 | +10 stop | ETH | DOWN | 0.70 | 0.43 | -3.03 |
| 12-26 07:35 | +10 stop | ZEC | UP | 0.58 | 0.36 | -2.55 |
| 12-26 07:35 | +10 stop | SOL | DOWN | 0.65 | 0.75 | 0.70 |
| 12-26 07:34 | +10 stop | ZEC | DOWN | 0.52 | 0.63 | 0.75 |
| 12-26 07:34 | +5 | ETH | UP | 0.53 | 0.67 | 1.06 |
| 12-26 07:33 | +5 | BTC | UP | 0.69 | 0.76 | 0.42 |
| 12-26 07:33 | +10 stop | HYPE | DOWN | 0.70 | 0.80 | 0.73 |
| 12-26 07:33 | +20 | HYPE | DOWN | 0.70 | 0.94 | 2.15 |
| 12-26 07:33 | +15 | HYPE | DOWN | 0.70 | 0.86 | 1.36 |
| 12-26 07:33 | +10 | HYPE | DOWN | 0.70 | 0.80 | 0.73 |
| 12-26 07:33 | +5 | HYPE | DOWN | 0.70 | 0.77 | 0.42 |
| 12-26 07:33 | +10 stop | BNB | DOWN | 0.58 | 0.73 | 1.18 |
| 12-26 07:32 | +10 stop | ZEC | UP | 0.58 | 0.38 | -2.31 |
| 12-26 07:32 | +20 | ZEC | UP | 0.58 | 0.78 | 1.73 |
| 12-26 07:32 | +15 | ZEC | UP | 0.58 | 0.78 | 1.73 |
| 12-26 07:32 | +10 | ZEC | UP | 0.58 | 0.78 | 1.73 |
| 12-26 07:32 | +5 | ZEC | UP | 0.58 | 0.64 | 0.26 |
| 12-26 07:32 | +10 stop | DOGE | DOWN | 0.59 | 0.71 | 0.88 |
| 12-26 07:32 | +20 | DOGE | DOWN | 0.59 | 0.85 | 2.34 |
| 12-26 07:32 | +15 | DOGE | DOWN | 0.59 | 0.74 | 1.19 |
| 12-26 07:32 | +10 | DOGE | DOWN | 0.59 | 0.71 | 0.88 |
| 12-26 07:32 | +5 | DOGE | DOWN | 0.59 | 0.64 | 0.16 |

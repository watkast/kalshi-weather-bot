# Range-Scalp Bot

*Updated Sat Dec 26 00:14 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 100753 | 87924 | 12829 (263) | 2 | $-26829.33 | -4.2% |
| **+10¢** | 74515 | 59481 | 15034 (321) | 2 | $-25579.40 | -5.5% |
| **+15¢** | 62352 | 46195 | 16157 (405) | 2 | $-22834.50 | -5.8% |
| **+20¢** | 55459 | 38449 | 17010 (504) | 2 | $-20597.80 | -5.9% |
| **+10¢ (15¢ stop)** | 121316 | 120956 | 360 (214) | 0 | $-43310.79 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-26 00:11 | +10 stop | HYPE | DOWN | 0.65 | 0.83 | 1.54 |
| 12-26 00:11 | +20 | HYPE | DOWN | 0.65 | 0.93 | 2.54 |
| 12-26 00:11 | +15 | HYPE | DOWN | 0.65 | 0.83 | 1.55 |
| 12-26 00:11 | +10 | HYPE | DOWN | 0.64 | 0.83 | 1.63 |
| 12-26 00:11 | +5 | HYPE | DOWN | 0.64 | 0.83 | 1.63 |
| 12-26 00:11 | +10 stop | ZEC | DOWN | 0.63 | 0.89 | 2.36 |
| 12-26 00:11 | +20 | ZEC | DOWN | 0.63 | 0.89 | 2.37 |
| 12-26 00:11 | +15 | ZEC | DOWN | 0.63 | 0.89 | 2.38 |
| 12-26 00:11 | +10 | ZEC | DOWN | 0.60 | 0.89 | 2.66 |
| 12-26 00:11 | +5 | ZEC | DOWN | 0.60 | 0.89 | 2.66 |
| 12-26 00:10 | +10 stop | NEAR | DOWN | 0.68 | 0.84 | 1.34 |
| 12-26 00:10 | +20 | NEAR | DOWN | 0.68 | 0.93 | 2.27 |
| 12-26 00:10 | +15 | NEAR | DOWN | 0.68 | 0.84 | 1.34 |
| 12-26 00:10 | +10 | NEAR | DOWN | 0.68 | 0.84 | 1.34 |
| 12-26 00:10 | +5 | NEAR | DOWN | 0.68 | 0.84 | 1.34 |
| 12-26 00:08 | +10 stop | HYPE | UP | 0.59 | 0.29 | -3.32 |
| 12-26 00:07 | +10 stop | BTC | DOWN | 0.61 | 0.80 | 1.61 |
| 12-26 00:07 | +5 | NEAR | DOWN | 0.71 | 0.81 | 0.78 |
| 12-26 00:06 | +10 stop | BTC | DOWN | 0.53 | 0.63 | 0.65 |
| 12-26 00:06 | +5 | NEAR | DOWN | 0.63 | 0.68 | 0.17 |
| 12-26 00:05 | +10 stop | ETH | DOWN | 0.60 | 0.78 | 1.50 |
| 12-26 00:05 | +20 | ETH | DOWN | 0.60 | 0.80 | 1.71 |
| 12-26 00:05 | +15 | ETH | DOWN | 0.60 | 0.78 | 1.50 |
| 12-26 00:05 | +10 | ETH | DOWN | 0.60 | 0.78 | 1.50 |
| 12-26 00:05 | +5 | ETH | DOWN | 0.60 | 0.78 | 1.50 |
| 12-26 00:05 | +10 stop | HYPE | UP | 0.53 | 0.64 | 0.75 |
| 12-26 00:05 | +5 | ZEC | DOWN | 0.64 | 0.73 | 0.60 |
| 12-26 00:02 | +10 stop | ZEC | DOWN | 0.65 | 0.45 | -2.34 |
| 12-26 00:02 | +10 | ZEC | DOWN | 0.65 | 0.75 | 0.70 |
| 12-26 00:02 | +5 | ZEC | DOWN | 0.65 | 0.71 | 0.29 |
| 12-26 00:02 | +10 stop | BNB | DOWN | 0.64 | 0.77 | 1.00 |
| 12-26 00:02 | +20 | BNB | DOWN | 0.64 | 0.86 | 1.94 |
| 12-26 00:02 | +15 | BNB | DOWN | 0.64 | 0.86 | 1.94 |
| 12-26 00:02 | +10 | BNB | DOWN | 0.64 | 0.77 | 1.00 |
| 12-26 00:02 | +5 | BNB | DOWN | 0.64 | 0.73 | 0.59 |
| 12-26 00:02 | +10 stop | DOGE | UP | 0.57 | 0.42 | -1.86 |
| 12-26 00:02 | +20 | DOGE | UP | 0.57 | open |  |
| 12-26 00:02 | +15 | DOGE | UP | 0.57 | open |  |
| 12-26 00:02 | +10 | DOGE | UP | 0.57 | open |  |
| 12-26 00:02 | +5 | DOGE | UP | 0.57 | open |  |

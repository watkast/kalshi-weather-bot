# Range-Scalp Bot

*Updated Mon Nov 30 17:09 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 76729 | 66904 | 9825 (172) | 3 | $-20957.87 | -4.3% |
| **+10¢** | 57126 | 45646 | 11480 (219) | 3 | $-19650.68 | -5.5% |
| **+15¢** | 47838 | 35481 | 12357 (279) | 3 | $-17656.47 | -5.9% |
| **+20¢** | 42569 | 29571 | 12998 (348) | 4 | $-15969.03 | -6.0% |
| **+10¢ (15¢ stop)** | 93483 | 93254 | 229 (138) | 0 | $-34804.94 | -6.0% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 11-30 17:09 | +15 | BTC | DOWN | 0.45 | 0.60 | 1.15 |
| 11-30 17:09 | +10 | BTC | DOWN | 0.45 | 0.60 | 1.15 |
| 11-30 17:09 | +5 | BTC | DOWN | 0.44 | 0.60 | 1.25 |
| 11-30 17:09 | +10 | SOL | DOWN | 0.57 | open |  |
| 11-30 17:08 | +10 stop | SOL | DOWN | 0.63 | 0.35 | -3.13 |
| 11-30 17:08 | +5 | BTC | DOWN | 0.65 | 0.70 | 0.19 |
| 11-30 17:08 | +10 stop | BTC | DOWN | 0.66 | 0.40 | -2.93 |
| 11-30 17:08 | +10 stop | HYPE | DOWN | 0.56 | 0.30 | -2.93 |
| 11-30 17:08 | +10 stop | ETH | UP | 0.63 | 0.83 | 1.73 |
| 11-30 17:07 | +10 stop | HYPE | UP | 0.47 | 0.63 | 1.30 |
| 11-30 17:07 | +5 | ZEC | DOWN | 0.63 | 0.72 | 0.58 |
| 11-30 17:06 | +10 stop | ZEC | DOWN | 0.67 | 0.83 | 1.34 |
| 11-30 17:06 | +10 stop | SOL | UP | 0.58 | 0.43 | -1.86 |
| 11-30 17:05 | +10 stop | ZEC | UP | 0.63 | 0.48 | -1.85 |
| 11-30 17:05 | +10 stop | ETH | UP | 0.64 | 0.75 | 0.79 |
| 11-30 17:03 | +5 | BTC | DOWN | 0.57 | 0.63 | 0.25 |
| 11-30 17:03 | +5 | SOL | DOWN | 0.64 | open |  |
| 11-30 17:03 | +10 stop | ZEC | DOWN | 0.54 | 0.37 | -2.05 |
| 11-30 17:03 | +20 | ZEC | DOWN | 0.55 | 0.83 | 2.54 |
| 11-30 17:03 | +15 | ZEC | DOWN | 0.55 | 0.72 | 1.39 |
| 11-30 17:03 | +10 | ZEC | DOWN | 0.55 | 0.72 | 1.39 |
| 11-30 17:03 | +5 | ZEC | DOWN | 0.55 | 0.60 | 0.17 |
| 11-30 17:02 | +5 | NEAR | UP | 0.62 | 0.70 | 0.48 |
| 11-30 17:02 | +10 stop | HYPE | UP | 0.54 | 0.64 | 0.65 |
| 11-30 17:02 | +10 stop | BNB | UP | 0.60 | 0.74 | 1.09 |
| 11-30 17:02 | +20 | BNB | UP | 0.60 | 0.82 | 1.92 |
| 11-30 17:02 | +15 | BNB | UP | 0.60 | 0.78 | 1.50 |
| 11-30 17:02 | +10 | BNB | UP | 0.60 | 0.74 | 1.09 |
| 11-30 17:02 | +5 | BNB | UP | 0.60 | 0.65 | 0.17 |
| 11-30 17:02 | +10 stop | NEAR | UP | 0.58 | 0.70 | 0.87 |
| 11-30 17:02 | +20 | NEAR | UP | 0.58 | 0.79 | 1.80 |
| 11-30 17:02 | +15 | NEAR | UP | 0.58 | 0.75 | 1.38 |
| 11-30 17:02 | +10 | NEAR | UP | 0.59 | 0.70 | 0.78 |
| 11-30 17:02 | +5 | NEAR | UP | 0.59 | 0.65 | 0.27 |
| 11-30 17:01 | +10 stop | SOL | DOWN | 0.55 | 0.38 | -2.05 |
| 11-30 17:01 | +20 | SOL | DOWN | 0.55 | open |  |
| 11-30 17:01 | +15 | SOL | DOWN | 0.55 | open |  |
| 11-30 17:01 | +10 | SOL | DOWN | 0.55 | 0.68 | 0.96 |
| 11-30 17:01 | +5 | SOL | DOWN | 0.55 | 0.60 | 0.15 |
| 11-30 17:01 | +10 stop | XRP | DOWN | 0.63 | 0.84 | 1.83 |

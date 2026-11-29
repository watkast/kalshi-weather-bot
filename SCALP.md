# Range-Scalp Bot

*Updated Sun Nov 29 08:11 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 75355 | 65758 | 9597 (172) | 1 | $-20156.37 | -4.3% |
| **+10¢** | 56124 | 44928 | 11196 (218) | 4 | $-18674.67 | -5.3% |
| **+15¢** | 46988 | 34930 | 12058 (276) | 6 | $-16699.14 | -5.7% |
| **+20¢** | 41803 | 29114 | 12689 (344) | 7 | $-15036.83 | -5.7% |
| **+10¢ (15¢ stop)** | 91682 | 91462 | 220 (136) | 0 | $-33863.05 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 11-29 08:11 | +10 stop | BNB | UP | 0.50 | 0.65 | 1.16 |
| 11-29 08:11 | +5 | BNB | UP | 0.50 | 0.65 | 1.16 |
| 11-29 08:09 | +10 stop | DOGE | UP | 0.64 | 0.39 | -2.84 |
| 11-29 08:08 | +5 | BTC | DOWN | 0.68 | 0.74 | 0.30 |
| 11-29 08:08 | +5 | HYPE | UP | 0.69 | 0.74 | 0.21 |
| 11-29 08:08 | +5 | BNB | DOWN | 0.46 | 0.54 | 0.44 |
| 11-29 08:08 | +10 stop | HYPE | UP | 0.61 | 0.73 | 0.89 |
| 11-29 08:08 | +10 | HYPE | UP | 0.61 | 0.73 | 0.89 |
| 11-29 08:08 | +5 | HYPE | UP | 0.61 | 0.67 | 0.27 |
| 11-29 08:07 | +10 stop | DOGE | UP | 0.54 | 0.64 | 0.69 |
| 11-29 08:07 | +5 | ZEC | DOWN | 0.66 | 0.81 | 1.23 |
| 11-29 08:07 | +10 stop | BTC | DOWN | 0.70 | 0.84 | 1.15 |
| 11-29 08:07 | +20 | BTC | DOWN | 0.70 | open |  |
| 11-29 08:07 | +15 | BTC | DOWN | 0.70 | 0.86 | 1.36 |
| 11-29 08:07 | +10 | BTC | DOWN | 0.70 | 0.84 | 1.15 |
| 11-29 08:07 | +5 | BTC | DOWN | 0.70 | 0.78 | 0.52 |
| 11-29 08:07 | +10 stop | ETH | DOWN | 0.66 | 0.76 | 0.71 |
| 11-29 08:07 | +20 | ETH | DOWN | 0.66 | 0.87 | 1.86 |
| 11-29 08:07 | +15 | ETH | DOWN | 0.66 | 0.82 | 1.33 |
| 11-29 08:07 | +10 | ETH | DOWN | 0.66 | 0.76 | 0.75 |
| 11-29 08:07 | +5 | ETH | DOWN | 0.65 | 0.73 | 0.50 |
| 11-29 08:06 | +10 stop | BNB | DOWN | 0.55 | 0.34 | -2.45 |
| 11-29 08:06 | +20 | BNB | DOWN | 0.55 | open |  |
| 11-29 08:06 | +15 | BNB | DOWN | 0.55 | open |  |
| 11-29 08:06 | +10 | BNB | DOWN | 0.54 | open |  |
| 11-29 08:06 | +5 | BNB | DOWN | 0.54 | 0.60 | 0.25 |
| 11-29 08:06 | +10 stop | ZEC | DOWN | 0.55 | 0.70 | 1.17 |
| 11-29 08:06 | +10 | ZEC | DOWN | 0.55 | 0.70 | 1.17 |
| 11-29 08:06 | +5 | ZEC | DOWN | 0.55 | 0.64 | 0.55 |
| 11-29 08:05 | +10 stop | NEAR | UP | 0.58 | 0.73 | 1.19 |
| 11-29 08:03 | +10 stop | HYPE | DOWN | 0.57 | 0.67 | 0.66 |
| 11-29 08:03 | +10 | HYPE | DOWN | 0.57 | 0.67 | 0.66 |
| 11-29 08:03 | +5 | HYPE | DOWN | 0.58 | 0.67 | 0.56 |
| 11-29 08:03 | +5 | SOL | UP | 0.56 | 0.65 | 0.56 |
| 11-29 08:03 | +5 | NEAR | DOWN | 0.62 | open |  |
| 11-29 08:03 | +5 | SOL | DOWN | 0.50 | 0.55 | 0.14 |
| 11-29 08:02 | +10 stop | ZEC | DOWN | 0.71 | 0.81 | 0.74 |
| 11-29 08:02 | +20 | ZEC | DOWN | 0.71 | open |  |
| 11-29 08:02 | +15 | ZEC | DOWN | 0.71 | open |  |
| 11-29 08:02 | +10 | ZEC | DOWN | 0.71 | 0.81 | 0.74 |

# Range-Scalp Bot

*Updated Sun Nov 29 19:26 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 75772 | 66091 | 9681 (172) | 2 | $-20499.69 | -4.3% |
| **+10¢** | 56439 | 45142 | 11297 (219) | 3 | $-19072.40 | -5.4% |
| **+15¢** | 47254 | 35090 | 12164 (278) | 3 | $-17094.24 | -5.8% |
| **+20¢** | 42050 | 29253 | 12797 (347) | 3 | $-15398.20 | -5.8% |
| **+10¢ (15¢ stop)** | 92257 | 92033 | 224 (136) | 0 | $-34170.63 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 11-29 19:21 | +10 stop | BTC | DOWN | 0.70 | 0.82 | 0.94 |
| 11-29 19:20 | +10 stop | BNB | DOWN | 0.67 | 0.89 | 1.96 |
| 11-29 19:20 | +10 stop | DOGE | DOWN | 0.67 | 0.77 | 0.71 |
| 11-29 19:20 | +10 stop | SOL | DOWN | 0.66 | 0.76 | 0.71 |
| 11-29 19:20 | +15 | SOL | DOWN | 0.68 | 0.93 | 2.30 |
| 11-29 19:20 | +10 | SOL | DOWN | 0.68 | 0.80 | 0.92 |
| 11-29 19:20 | +5 | SOL | DOWN | 0.68 | 0.74 | 0.30 |
| 11-29 19:20 | +10 stop | BTC | DOWN | 0.58 | 0.70 | 0.87 |
| 11-29 19:20 | +5 | DOGE | DOWN | 0.67 | 0.72 | 0.19 |
| 11-29 19:20 | +10 stop | ETH | DOWN | 0.69 | 0.83 | 1.15 |
| 11-29 19:19 | +5 | ETH | DOWN | 0.63 | 0.74 | 0.79 |
| 11-29 19:19 | +5 | NEAR | DOWN | 0.65 | 0.72 | 0.39 |
| 11-29 19:18 | +5 | BTC | UP | 0.54 | open |  |
| 11-29 19:18 | +10 stop | DOGE | UP | 0.51 | 0.36 | -1.85 |
| 11-29 19:18 | +5 | BTC | UP | 0.56 | 0.61 | 0.15 |
| 11-29 19:18 | +10 stop | ETH | UP | 0.54 | 0.36 | -2.15 |
| 11-29 19:18 | +20 | ETH | UP | 0.54 | open |  |
| 11-29 19:18 | +15 | ETH | UP | 0.54 | open |  |
| 11-29 19:18 | +10 | ETH | UP | 0.54 | open |  |
| 11-29 19:18 | +5 | ETH | UP | 0.54 | 0.59 | 0.15 |
| 11-29 19:18 | +5 | NEAR | DOWN | 0.52 | 0.61 | 0.55 |
| 11-29 19:17 | +10 stop | BNB | UP | 0.62 | 0.47 | -1.85 |
| 11-29 19:17 | +20 | BNB | UP | 0.62 | open |  |
| 11-29 19:17 | +15 | BNB | UP | 0.62 | open |  |
| 11-29 19:17 | +10 | BNB | UP | 0.62 | open |  |
| 11-29 19:17 | +5 | BNB | UP | 0.62 | open |  |
| 11-29 19:17 | +10 stop | HYPE | DOWN | 0.62 | 0.74 | 0.89 |
| 11-29 19:17 | +20 | HYPE | DOWN | 0.62 | 0.89 | 2.46 |
| 11-29 19:17 | +15 | HYPE | DOWN | 0.62 | 0.80 | 1.51 |
| 11-29 19:17 | +10 | HYPE | DOWN | 0.61 | 0.71 | 0.68 |
| 11-29 19:17 | +5 | HYPE | DOWN | 0.61 | 0.66 | 0.17 |
| 11-29 19:17 | +15 | ZEC | DOWN | 0.70 | 0.86 | 1.36 |
| 11-29 19:17 | +10 | ZEC | DOWN | 0.70 | 0.81 | 0.84 |
| 11-29 19:17 | +5 | ZEC | DOWN | 0.70 | 0.77 | 0.42 |
| 11-29 19:17 | +10 stop | BTC | UP | 0.59 | 0.40 | -2.24 |
| 11-29 19:17 | +20 | BTC | UP | 0.59 | open |  |
| 11-29 19:17 | +15 | BTC | UP | 0.59 | open |  |
| 11-29 19:17 | +10 | BTC | UP | 0.59 | open |  |
| 11-29 19:17 | +5 | BTC | UP | 0.59 | 0.64 | 0.16 |
| 11-29 19:17 | +5 | NEAR | DOWN | 0.59 | 0.64 | 0.16 |

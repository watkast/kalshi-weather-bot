# Range-Scalp Bot

*Updated Mon Dec 07 17:55 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 81848 | 71371 | 10477 (194) | 5 | $-22295.14 | -4.3% |
| **+10¢** | 60820 | 48559 | 12261 (242) | 8 | $-21129.63 | -5.5% |
| **+15¢** | 50947 | 37756 | 13191 (306) | 8 | $-19012.49 | -5.9% |
| **+20¢** | 45340 | 31461 | 13879 (381) | 9 | $-17233.14 | -6.1% |
| **+10¢ (15¢ stop)** | 99436 | 99174 | 262 (156) | 1 | $-36736.12 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-07 17:53 | +10 stop | XRP | DOWN | 0.68 | open |  |
| 12-07 17:53 | +10 stop | BNB | DOWN | 0.55 | 0.67 | 0.86 |
| 12-07 17:53 | +10 stop | SOL | DOWN | 0.64 | 0.83 | 1.63 |
| 12-07 17:53 | +5 | SOL | DOWN | 0.64 | 0.69 | 0.18 |
| 12-07 17:53 | +5 | BNB | DOWN | 0.62 | 0.67 | 0.17 |
| 12-07 17:53 | +5 | BNB | UP | 0.44 | 0.59 | 1.15 |
| 12-07 17:52 | +10 stop | XRP | UP | 0.65 | 0.39 | -2.93 |
| 12-07 17:52 | +20 | XRP | UP | 0.65 | open |  |
| 12-07 17:52 | +15 | XRP | UP | 0.66 | open |  |
| 12-07 17:52 | +10 | XRP | UP | 0.65 | open |  |
| 12-07 17:52 | +5 | XRP | UP | 0.65 | open |  |
| 12-07 17:52 | +5 | SOL | UP | 0.53 | 0.60 | 0.35 |
| 12-07 17:51 | +10 stop | ETH | DOWN | 0.69 | 0.87 | 1.57 |
| 12-07 17:51 | +10 stop | ZEC | UP | 0.56 | 0.76 | 1.69 |
| 12-07 17:51 | +15 | ZEC | UP | 0.55 | 0.76 | 1.79 |
| 12-07 17:51 | +10 | ZEC | UP | 0.55 | 0.76 | 1.79 |
| 12-07 17:51 | +5 | ZEC | UP | 0.56 | 0.76 | 1.69 |
| 12-07 17:51 | +10 stop | BTC | DOWN | 0.60 | 0.76 | 1.30 |
| 12-07 17:51 | +10 stop | BNB | UP | 0.69 | 0.41 | -3.12 |
| 12-07 17:51 | +5 | BNB | UP | 0.69 | 0.75 | 0.31 |
| 12-07 17:50 | +5 | SOL | UP | 0.55 | 0.68 | 0.96 |
| 12-07 17:50 | +10 stop | HYPE | DOWN | 0.70 | 0.83 | 1.01 |
| 12-07 17:50 | +5 | HYPE | DOWN | 0.70 | 0.76 | 0.28 |
| 12-07 17:50 | +10 stop | NEAR | UP | 0.65 | 0.45 | -2.34 |
| 12-07 17:50 | +10 | NEAR | UP | 0.65 | open |  |
| 12-07 17:50 | +5 | NEAR | UP | 0.65 | open |  |
| 12-07 17:49 | +10 stop | SOL | UP | 0.67 | 0.52 | -1.84 |
| 12-07 17:49 | +10 | SOL | UP | 0.68 | open |  |
| 12-07 17:49 | +10 stop | ETH | UP | 0.51 | 0.31 | -2.33 |
| 12-07 17:49 | +5 | ETH | UP | 0.52 | open |  |
| 12-07 17:49 | +10 stop | BTC | UP | 0.58 | 0.42 | -1.96 |
| 12-07 17:49 | +5 | BTC | UP | 0.58 | open |  |
| 12-07 17:48 | +10 stop | XRP | UP | 0.66 | 0.77 | 0.81 |
| 12-07 17:48 | +5 | SOL | UP | 0.64 | 0.69 | 0.18 |
| 12-07 17:48 | +10 stop | DOGE | DOWN | 0.66 | 0.77 | 0.81 |
| 12-07 17:48 | +10 stop | BNB | UP | 0.60 | 0.74 | 1.09 |
| 12-07 17:47 | +10 stop | DOGE | DOWN | 0.62 | 0.72 | 0.68 |
| 12-07 17:47 | +5 | ETH | DOWN | 0.55 | 0.60 | 0.15 |
| 12-07 17:46 | +10 stop | HYPE | UP | 0.66 | 0.76 | 0.71 |
| 12-07 17:46 | +20 | HYPE | UP | 0.67 | open |  |

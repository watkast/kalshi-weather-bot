# Range-Scalp Bot

*Updated Sat Dec 05 05:25 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 79385 | 69245 | 10140 (182) | 4 | $-21515.35 | -4.3% |
| **+10¢** | 59024 | 47154 | 11870 (228) | 4 | $-20361.57 | -5.5% |
| **+15¢** | 49437 | 36659 | 12778 (289) | 4 | $-18328.45 | -5.9% |
| **+20¢** | 44001 | 30552 | 13449 (363) | 4 | $-16610.16 | -6.0% |
| **+10¢ (15¢ stop)** | 96492 | 96251 | 241 (144) | 0 | $-35725.85 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-05 05:19 | +10 stop | BTC | UP | 0.67 | 0.77 | 0.71 |
| 12-05 05:18 | +5 | BNB | UP | 0.67 | 0.74 | 0.40 |
| 12-05 05:18 | +10 stop | HYPE | UP | 0.62 | 0.73 | 0.80 |
| 12-05 05:17 | +10 stop | ETH | UP | 0.59 | 0.76 | 1.40 |
| 12-05 05:17 | +10 stop | BNB | UP | 0.58 | 0.74 | 1.28 |
| 12-05 05:17 | +20 | BNB | UP | 0.58 | 0.79 | 1.80 |
| 12-05 05:17 | +15 | BNB | UP | 0.58 | 0.74 | 1.28 |
| 12-05 05:17 | +10 | BNB | UP | 0.58 | 0.74 | 1.28 |
| 12-05 05:17 | +5 | BNB | UP | 0.58 | 0.64 | 0.25 |
| 12-05 05:17 | +10 stop | SOL | UP | 0.67 | 0.78 | 0.81 |
| 12-05 05:17 | +20 | SOL | UP | 0.67 | 0.93 | 2.37 |
| 12-05 05:17 | +15 | SOL | UP | 0.67 | 0.83 | 1.34 |
| 12-05 05:17 | +10 | SOL | UP | 0.67 | 0.78 | 0.81 |
| 12-05 05:17 | +5 | SOL | UP | 0.67 | 0.75 | 0.50 |
| 12-05 05:17 | +10 stop | NEAR | UP | 0.63 | 0.74 | 0.79 |
| 12-05 05:17 | +20 | NEAR | UP | 0.63 | 0.83 | 1.73 |
| 12-05 05:17 | +15 | NEAR | UP | 0.63 | 0.83 | 1.73 |
| 12-05 05:17 | +10 | NEAR | UP | 0.63 | 0.74 | 0.79 |
| 12-05 05:17 | +5 | NEAR | UP | 0.63 | 0.74 | 0.79 |
| 12-05 05:16 | +10 stop | HYPE | DOWN | 0.60 | 0.43 | -2.05 |
| 12-05 05:16 | +20 | HYPE | DOWN | 0.60 | open |  |
| 12-05 05:16 | +15 | HYPE | DOWN | 0.60 | open |  |
| 12-05 05:16 | +10 | HYPE | DOWN | 0.61 | open |  |
| 12-05 05:16 | +5 | HYPE | DOWN | 0.61 | open |  |
| 12-05 05:16 | +10 stop | BTC | DOWN | 0.61 | 0.38 | -2.64 |
| 12-05 05:16 | +20 | BTC | DOWN | 0.61 | open |  |
| 12-05 05:16 | +15 | BTC | DOWN | 0.61 | open |  |
| 12-05 05:16 | +10 | BTC | DOWN | 0.61 | open |  |
| 12-05 05:16 | +5 | BTC | DOWN | 0.61 | open |  |
| 12-05 05:16 | +10 stop | ETH | DOWN | 0.59 | 0.40 | -2.24 |
| 12-05 05:16 | +20 | ETH | DOWN | 0.59 | open |  |
| 12-05 05:16 | +15 | ETH | DOWN | 0.59 | open |  |
| 12-05 05:16 | +10 | ETH | DOWN | 0.59 | open |  |
| 12-05 05:16 | +5 | ETH | DOWN | 0.58 | open |  |
| 12-05 05:16 | +10 stop | ZEC | DOWN | 0.61 | 0.38 | -2.64 |
| 12-05 05:16 | +20 | ZEC | DOWN | 0.61 | open |  |
| 12-05 05:16 | +15 | ZEC | DOWN | 0.61 | open |  |
| 12-05 05:16 | +10 | ZEC | DOWN | 0.61 | open |  |
| 12-05 05:16 | +5 | ZEC | DOWN | 0.61 | open |  |
| 12-05 05:16 | +10 stop | DOGE | UP | 0.63 | 0.79 | 1.31 |

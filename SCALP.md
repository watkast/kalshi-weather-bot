# Range-Scalp Bot

*Updated Sat Dec 19 13:21 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 91604 | 79910 | 11694 (236) | 4 | $-24602.41 | -4.3% |
| **+10¢** | 67914 | 54234 | 13680 (293) | 7 | $-23168.02 | -5.4% |
| **+15¢** | 56854 | 42131 | 14723 (374) | 7 | $-20803.13 | -5.8% |
| **+20¢** | 50585 | 35112 | 15473 (458) | 7 | $-18636.10 | -5.9% |
| **+10¢ (15¢ stop)** | 110752 | 110439 | 313 (189) | 5 | $-40164.63 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-19 13:21 | +15 | HYPE | UP | 0.57 | open |  |
| 12-19 13:21 | +10 stop | HYPE | UP | 0.56 | open |  |
| 12-19 13:21 | +10 | HYPE | UP | 0.56 | open |  |
| 12-19 13:21 | +5 | BNB | DOWN | 0.67 | open |  |
| 12-19 13:20 | +5 | BTC | DOWN | 0.45 | 0.60 | 1.15 |
| 12-19 13:20 | +5 | BNB | DOWN | 0.59 | 0.68 | 0.57 |
| 12-19 13:18 | +5 | BNB | DOWN | 0.55 | 0.60 | 0.15 |
| 12-19 13:18 | +5 | BNB | DOWN | 0.58 | 0.67 | 0.56 |
| 12-19 13:18 | +10 stop | BTC | DOWN | 0.60 | open |  |
| 12-19 13:18 | +10 | BTC | DOWN | 0.60 | open |  |
| 12-19 13:18 | +5 | SOL | DOWN | 0.59 | open |  |
| 12-19 13:18 | +5 | BTC | DOWN | 0.61 | 0.68 | 0.37 |
| 12-19 13:17 | +10 stop | DOGE | UP | 0.67 | 0.81 | 1.13 |
| 12-19 13:17 | +5 | DOGE | UP | 0.68 | 0.81 | 1.03 |
| 12-19 13:17 | +5 | BNB | DOWN | 0.59 | 0.67 | 0.49 |
| 12-19 13:17 | +10 stop | ZEC | DOWN | 0.71 | 0.82 | 0.84 |
| 12-19 13:16 | +10 stop | DOGE | DOWN | 0.51 | 0.34 | -2.04 |
| 12-19 13:16 | +20 | DOGE | DOWN | 0.51 | open |  |
| 12-19 13:16 | +15 | DOGE | DOWN | 0.51 | open |  |
| 12-19 13:16 | +10 | DOGE | DOWN | 0.51 | open |  |
| 12-19 13:16 | +5 | DOGE | DOWN | 0.51 | 0.59 | 0.45 |
| 12-19 13:16 | +10 stop | BNB | DOWN | 0.62 | open |  |
| 12-19 13:16 | +20 | BNB | DOWN | 0.62 | open |  |
| 12-19 13:16 | +15 | BNB | DOWN | 0.62 | open |  |
| 12-19 13:16 | +10 | BNB | DOWN | 0.62 | open |  |
| 12-19 13:16 | +5 | BNB | DOWN | 0.62 | 0.67 | 0.17 |
| 12-19 13:16 | +10 stop | BTC | DOWN | 0.54 | 0.64 | 0.65 |
| 12-19 13:16 | +20 | BTC | DOWN | 0.54 | open |  |
| 12-19 13:16 | +15 | BTC | DOWN | 0.54 | open |  |
| 12-19 13:16 | +10 | BTC | DOWN | 0.54 | 0.64 | 0.65 |
| 12-19 13:16 | +5 | BTC | DOWN | 0.54 | 0.60 | 0.25 |
| 12-19 13:16 | +10 stop | SOL | DOWN | 0.60 | open |  |
| 12-19 13:16 | +20 | SOL | DOWN | 0.60 | open |  |
| 12-19 13:16 | +15 | SOL | DOWN | 0.60 | open |  |
| 12-19 13:16 | +10 | SOL | DOWN | 0.59 | open |  |
| 12-19 13:16 | +5 | SOL | DOWN | 0.59 | 0.65 | 0.27 |
| 12-19 13:16 | +10 stop | NEAR | DOWN | 0.67 | 0.78 | 0.81 |
| 12-19 13:16 | +20 | NEAR | DOWN | 0.67 | 0.88 | 1.86 |
| 12-19 13:16 | +15 | NEAR | DOWN | 0.67 | 0.84 | 1.44 |
| 12-19 13:16 | +10 | NEAR | DOWN | 0.67 | 0.78 | 0.81 |

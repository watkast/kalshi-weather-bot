# Range-Scalp Bot

*Updated Mon Dec 14 15:47 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 86500 | 75440 | 11060 (216) | 3 | $-23413.86 | -4.3% |
| **+10¢** | 64227 | 51291 | 12936 (270) | 4 | $-22037.65 | -5.5% |
| **+15¢** | 53756 | 39827 | 13929 (339) | 4 | $-19947.41 | -5.9% |
| **+20¢** | 47831 | 33174 | 14657 (417) | 4 | $-18080.93 | -6.0% |
| **+10¢ (15¢ stop)** | 104870 | 104582 | 288 (175) | 4 | $-38335.75 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-14 15:46 | +10 stop | ETH | DOWN | 0.70 | open |  |
| 12-14 15:46 | +20 | ETH | DOWN | 0.70 | open |  |
| 12-14 15:46 | +15 | ETH | DOWN | 0.70 | open |  |
| 12-14 15:46 | +10 | ETH | DOWN | 0.70 | open |  |
| 12-14 15:46 | +5 | ETH | DOWN | 0.70 | open |  |
| 12-14 15:46 | +10 stop | BTC | DOWN | 0.67 | open |  |
| 12-14 15:46 | +20 | BTC | DOWN | 0.67 | open |  |
| 12-14 15:46 | +15 | BTC | DOWN | 0.67 | open |  |
| 12-14 15:46 | +10 | BTC | DOWN | 0.67 | open |  |
| 12-14 15:46 | +5 | BTC | DOWN | 0.67 | 0.74 | 0.40 |
| 12-14 15:46 | +10 stop | ZEC | DOWN | 0.66 | open |  |
| 12-14 15:46 | +20 | ZEC | DOWN | 0.66 | open |  |
| 12-14 15:46 | +15 | ZEC | DOWN | 0.66 | open |  |
| 12-14 15:46 | +10 | ZEC | DOWN | 0.64 | open |  |
| 12-14 15:46 | +5 | ZEC | DOWN | 0.64 | open |  |
| 12-14 15:46 | +10 stop | NEAR | DOWN | 0.62 | open |  |
| 12-14 15:46 | +20 | NEAR | DOWN | 0.62 | open |  |
| 12-14 15:46 | +15 | NEAR | DOWN | 0.62 | open |  |
| 12-14 15:46 | +10 | NEAR | DOWN | 0.62 | open |  |
| 12-14 15:46 | +5 | NEAR | DOWN | 0.62 | open |  |
| 12-14 15:42 | +10 stop | BNB | DOWN | 0.52 | 0.70 | 1.47 |
| 12-14 15:42 | +20 | BNB | DOWN | 0.52 | yes | -5.38 |
| 12-14 15:42 | +15 | BNB | DOWN | 0.52 | 0.70 | 1.47 |
| 12-14 15:42 | +10 | BNB | DOWN | 0.52 | 0.70 | 1.47 |
| 12-14 15:42 | +5 | BNB | DOWN | 0.52 | 0.57 | 0.14 |
| 12-14 15:40 | +10 stop | SOL | DOWN | 0.56 | 0.40 | -1.93 |
| 12-14 15:40 | +10 | SOL | DOWN | 0.55 | yes | -5.68 |
| 12-14 15:40 | +5 | SOL | DOWN | 0.56 | 0.62 | 0.27 |
| 12-14 15:37 | +10 stop | SOL | DOWN | 0.60 | 0.76 | 1.30 |
| 12-14 15:35 | +10 stop | SOL | UP | 0.62 | 0.41 | -2.44 |
| 12-14 15:35 | +10 stop | BNB | DOWN | 0.63 | 0.74 | 0.79 |
| 12-14 15:35 | +20 | BNB | DOWN | 0.63 | 0.83 | 1.73 |
| 12-14 15:35 | +15 | BNB | DOWN | 0.63 | 0.81 | 1.52 |
| 12-14 15:35 | +10 | BNB | DOWN | 0.63 | 0.74 | 0.79 |
| 12-14 15:35 | +5 | BNB | DOWN | 0.63 | 0.74 | 0.79 |
| 12-14 15:35 | +20 | ETH | DOWN | 0.61 | 0.85 | 2.14 |
| 12-14 15:35 | +15 | ETH | DOWN | 0.63 | 0.85 | 1.94 |
| 12-14 15:35 | +5 | ETH | DOWN | 0.63 | 0.74 | 0.79 |
| 12-14 15:34 | +15 | BTC | DOWN | 0.66 | 0.81 | 1.23 |
| 12-14 15:34 | +5 | BTC | DOWN | 0.66 | 0.75 | 0.60 |

# Range-Scalp Bot

*Updated Thu Dec 31 20:20 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 108585 | 94740 | 13845 (284) | 5 | $-29122.96 | -4.3% |
| **+10¢** | 80262 | 64027 | 16235 (355) | 6 | $-27779.55 | -5.5% |
| **+15¢** | 67107 | 49654 | 17453 (447) | 6 | $-24954.49 | -5.9% |
| **+20¢** | 59707 | 41357 | 18350 (550) | 6 | $-22393.21 | -6.0% |
| **+10¢ (15¢ stop)** | 130507 | 130117 | 390 (235) | 3 | $-46122.31 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-31 20:20 | +10 stop | BTC | UP | 0.63 | open |  |
| 12-31 20:20 | +10 stop | ETH | DOWN | 0.64 | open |  |
| 12-31 20:20 | +5 | ETH | DOWN | 0.64 | open |  |
| 12-31 20:20 | +10 stop | BNB | DOWN | 0.56 | 0.39 | -2.05 |
| 12-31 20:18 | +10 stop | ZEC | DOWN | 0.67 | 0.45 | -2.54 |
| 12-31 20:18 | +20 | ZEC | DOWN | 0.67 | open |  |
| 12-31 20:18 | +15 | ZEC | DOWN | 0.67 | open |  |
| 12-31 20:18 | +10 | ZEC | DOWN | 0.67 | open |  |
| 12-31 20:18 | +5 | ZEC | DOWN | 0.67 | open |  |
| 12-31 20:18 | +10 stop | ETH | UP | 0.48 | 0.33 | -1.84 |
| 12-31 20:18 | +10 stop | BNB | UP | 0.65 | 0.48 | -2.04 |
| 12-31 20:17 | +10 stop | BNB | UP | 0.50 | 0.60 | 0.65 |
| 12-31 20:17 | +5 | DOGE | UP | 0.64 | 0.73 | 0.59 |
| 12-31 20:17 | +10 stop | ETH | UP | 0.50 | 0.63 | 0.95 |
| 12-31 20:17 | +10 stop | SOL | UP | 0.68 | open |  |
| 12-31 20:16 | +10 stop | BTC | UP | 0.71 | 0.54 | -2.03 |
| 12-31 20:16 | +20 | BTC | UP | 0.71 | open |  |
| 12-31 20:16 | +15 | BTC | UP | 0.71 | open |  |
| 12-31 20:16 | +10 | BTC | UP | 0.71 | open |  |
| 12-31 20:16 | +5 | BTC | UP | 0.71 | open |  |
| 12-31 20:16 | +10 stop | NEAR | UP | 0.70 | 0.93 | 2.06 |
| 12-31 20:16 | +20 | NEAR | UP | 0.70 | 0.93 | 2.06 |
| 12-31 20:16 | +15 | NEAR | UP | 0.69 | 0.93 | 2.16 |
| 12-31 20:16 | +10 | NEAR | UP | 0.70 | 0.93 | 2.06 |
| 12-31 20:16 | +5 | NEAR | UP | 0.70 | 0.75 | 0.21 |
| 12-31 20:15 | +10 stop | BNB | DOWN | 0.61 | 0.33 | -3.13 |
| 12-31 20:15 | +20 | BNB | DOWN | 0.61 | open |  |
| 12-31 20:15 | +15 | BNB | DOWN | 0.61 | open |  |
| 12-31 20:15 | +10 | BNB | DOWN | 0.61 | open |  |
| 12-31 20:15 | +5 | BNB | DOWN | 0.61 | open |  |
| 12-31 20:15 | +10 stop | DOGE | DOWN | 0.48 | 0.26 | -2.52 |
| 12-31 20:15 | +20 | DOGE | DOWN | 0.48 | open |  |
| 12-31 20:15 | +15 | DOGE | DOWN | 0.48 | open |  |
| 12-31 20:15 | +10 | DOGE | DOWN | 0.48 | open |  |
| 12-31 20:15 | +5 | DOGE | DOWN | 0.48 | 0.57 | 0.54 |
| 12-31 20:15 | +10 stop | ETH | DOWN | 0.62 | 0.45 | -2.05 |
| 12-31 20:15 | +20 | ETH | DOWN | 0.62 | open |  |
| 12-31 20:15 | +15 | ETH | DOWN | 0.62 | open |  |
| 12-31 20:15 | +10 | ETH | DOWN | 0.62 | open |  |
| 12-31 20:15 | +5 | ETH | DOWN | 0.62 | 0.71 | 0.58 |

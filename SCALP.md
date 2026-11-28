# Range-Scalp Bot

*Updated Sat Nov 28 21:40 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 75088 | 65531 | 9557 (172) | 3 | $-20037.27 | -4.2% |
| **+10¢** | 55926 | 44768 | 11158 (218) | 3 | $-18609.21 | -5.3% |
| **+15¢** | 46820 | 34801 | 12019 (276) | 3 | $-16671.05 | -5.7% |
| **+20¢** | 41650 | 29000 | 12650 (344) | 4 | $-15028.11 | -5.8% |
| **+10¢ (15¢ stop)** | 91372 | 91152 | 220 (136) | 1 | $-33740.41 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 11-28 21:40 | +10 stop | HYPE | DOWN | 0.60 | open |  |
| 11-28 21:40 | +15 | HYPE | DOWN | 0.60 | open |  |
| 11-28 21:40 | +10 | HYPE | DOWN | 0.60 | open |  |
| 11-28 21:40 | +5 | HYPE | DOWN | 0.60 | open |  |
| 11-28 21:39 | +10 stop | ZEC | DOWN | 0.66 | 0.50 | -1.94 |
| 11-28 21:39 | +10 | ZEC | DOWN | 0.64 | open |  |
| 11-28 21:39 | +5 | ZEC | DOWN | 0.64 | open |  |
| 11-28 21:39 | +10 stop | XRP | UP | 0.54 | 0.72 | 1.47 |
| 11-28 21:38 | +5 | HYPE | DOWN | 0.60 | 0.76 | 1.25 |
| 11-28 21:37 | +10 stop | ZEC | DOWN | 0.63 | 0.78 | 1.20 |
| 11-28 21:36 | +10 stop | ZEC | DOWN | 0.68 | 0.49 | -2.23 |
| 11-28 21:36 | +20 | ZEC | DOWN | 0.68 | open |  |
| 11-28 21:36 | +15 | ZEC | DOWN | 0.68 | open |  |
| 11-28 21:36 | +10 | ZEC | DOWN | 0.68 | 0.78 | 0.72 |
| 11-28 21:36 | +5 | ZEC | DOWN | 0.68 | 0.78 | 0.72 |
| 11-28 21:36 | +10 stop | XRP | UP | 0.67 | 0.51 | -1.94 |
| 11-28 21:35 | +10 stop | NEAR | DOWN | 0.61 | 0.75 | 1.14 |
| 11-28 21:35 | +10 stop | HYPE | DOWN | 0.65 | 0.76 | 0.81 |
| 11-28 21:35 | +20 | HYPE | DOWN | 0.65 | open |  |
| 11-28 21:35 | +15 | HYPE | DOWN | 0.65 | 0.84 | 1.64 |
| 11-28 21:35 | +10 | HYPE | DOWN | 0.65 | 0.76 | 0.81 |
| 11-28 21:35 | +5 | HYPE | DOWN | 0.65 | 0.72 | 0.39 |
| 11-28 21:34 | +10 stop | XRP | DOWN | 0.67 | 0.44 | -2.64 |
| 11-28 21:34 | +20 | XRP | DOWN | 0.67 | open |  |
| 11-28 21:34 | +15 | XRP | DOWN | 0.67 | open |  |
| 11-28 21:34 | +10 | XRP | DOWN | 0.67 | open |  |
| 11-28 21:34 | +5 | XRP | DOWN | 0.67 | open |  |
| 11-28 21:32 | +10 stop | NEAR | DOWN | 0.70 | 0.53 | -1.99 |
| 11-28 21:31 | +10 stop | NEAR | DOWN | 0.71 | 0.55 | -1.91 |
| 11-28 21:31 | +20 | NEAR | DOWN | 0.71 | open |  |
| 11-28 21:31 | +15 | NEAR | DOWN | 0.71 | 0.87 | 1.39 |
| 11-28 21:31 | +10 | NEAR | DOWN | 0.71 | 0.82 | 0.86 |
| 11-28 21:31 | +5 | NEAR | DOWN | 0.71 | 0.77 | 0.34 |
| 11-28 21:28 | +10 stop | BNB | UP | 0.56 | 0.91 | 3.26 |
| 11-28 21:28 | +10 | BNB | UP | 0.58 | 0.91 | 3.06 |
| 11-28 21:28 | +5 | BNB | DOWN | 0.69 | yes | -7.05 |
| 11-28 21:27 | +10 stop | BNB | DOWN | 0.63 | 0.39 | -2.74 |
| 11-28 21:26 | +10 stop | BNB | UP | 0.56 | 0.38 | -2.15 |
| 11-28 21:25 | +10 stop | DOGE | DOWN | 0.61 | 0.84 | 2.03 |
| 11-28 21:25 | +10 stop | SOL | DOWN | 0.70 | 0.89 | 1.68 |

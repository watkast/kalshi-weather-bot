# Range-Scalp Bot

*Updated Mon Dec 14 12:43 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 86274 | 75241 | 11033 (216) | 5 | $-23371.52 | -4.3% |
| **+10¢** | 64061 | 51153 | 12908 (270) | 5 | $-22024.46 | -5.5% |
| **+15¢** | 53618 | 39717 | 13901 (339) | 5 | $-19957.85 | -5.9% |
| **+20¢** | 47712 | 33087 | 14625 (417) | 5 | $-18069.00 | -6.0% |
| **+10¢ (15¢ stop)** | 104634 | 104346 | 288 (175) | 1 | $-38365.92 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-14 12:42 | +15 | BNB | DOWN | 0.64 | open |  |
| 12-14 12:42 | +5 | BNB | DOWN | 0.64 | open |  |
| 12-14 12:41 | +10 stop | BNB | DOWN | 0.66 | open |  |
| 12-14 12:41 | +10 | BNB | DOWN | 0.66 | open |  |
| 12-14 12:41 | +5 | BNB | DOWN | 0.66 | 0.74 | 0.50 |
| 12-14 12:41 | +10 stop | XRP | DOWN | 0.56 | 0.73 | 1.38 |
| 12-14 12:41 | +10 stop | NEAR | DOWN | 0.66 | 0.88 | 1.96 |
| 12-14 12:40 | +5 | BNB | DOWN | 0.63 | 0.72 | 0.58 |
| 12-14 12:40 | +10 stop | BNB | DOWN | 0.59 | 0.72 | 0.98 |
| 12-14 12:40 | +20 | BNB | DOWN | 0.59 | open |  |
| 12-14 12:40 | +15 | BNB | DOWN | 0.59 | 0.74 | 1.19 |
| 12-14 12:40 | +10 | BNB | DOWN | 0.59 | 0.72 | 0.98 |
| 12-14 12:40 | +5 | BNB | DOWN | 0.59 | 0.66 | 0.37 |
| 12-14 12:40 | +10 stop | XRP | DOWN | 0.67 | 0.78 | 0.81 |
| 12-14 12:38 | +10 stop | DOGE | DOWN | 0.63 | 0.29 | -3.72 |
| 12-14 12:38 | +10 | DOGE | DOWN | 0.63 | open |  |
| 12-14 12:38 | +5 | DOGE | DOWN | 0.63 | open |  |
| 12-14 12:35 | +10 stop | XRP | DOWN | 0.58 | 0.70 | 0.83 |
| 12-14 12:35 | +10 | DOGE | DOWN | 0.53 | 0.63 | 0.65 |
| 12-14 12:35 | +5 | DOGE | DOWN | 0.53 | 0.58 | 0.14 |
| 12-14 12:33 | +10 stop | NEAR | DOWN | 0.71 | 0.48 | -2.63 |
| 12-14 12:32 | +10 stop | XRP | DOWN | 0.62 | 0.75 | 0.99 |
| 12-14 12:32 | +10 stop | DOGE | DOWN | 0.62 | 0.43 | -2.24 |
| 12-14 12:32 | +20 | DOGE | DOWN | 0.62 | open |  |
| 12-14 12:32 | +15 | DOGE | DOWN | 0.61 | open |  |
| 12-14 12:32 | +10 | DOGE | DOWN | 0.61 | 0.71 | 0.68 |
| 12-14 12:32 | +5 | DOGE | DOWN | 0.62 | 0.67 | 0.17 |
| 12-14 12:32 | +10 stop | SOL | DOWN | 0.63 | 0.77 | 1.10 |
| 12-14 12:32 | +20 | SOL | DOWN | 0.63 | 0.83 | 1.73 |
| 12-14 12:32 | +15 | SOL | DOWN | 0.63 | 0.83 | 1.73 |
| 12-14 12:32 | +10 | SOL | DOWN | 0.64 | 0.77 | 1.00 |
| 12-14 12:32 | +5 | SOL | DOWN | 0.64 | 0.71 | 0.38 |
| 12-14 12:31 | +10 stop | ZEC | DOWN | 0.71 | 0.81 | 0.74 |
| 12-14 12:31 | +20 | ZEC | DOWN | 0.71 | 0.92 | 1.89 |
| 12-14 12:31 | +15 | ZEC | DOWN | 0.71 | 0.89 | 1.58 |
| 12-14 12:31 | +10 | ZEC | DOWN | 0.71 | 0.81 | 0.74 |
| 12-14 12:31 | +5 | ZEC | DOWN | 0.71 | 0.81 | 0.74 |
| 12-14 12:31 | +10 stop | BTC | DOWN | 0.55 | 0.68 | 0.96 |
| 12-14 12:31 | +20 | BTC | DOWN | 0.55 | 0.80 | 2.20 |
| 12-14 12:31 | +15 | BTC | DOWN | 0.55 | 0.80 | 2.20 |

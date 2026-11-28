# Range-Scalp Bot

*Updated Sat Nov 28 21:30 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 75083 | 65527 | 9556 (172) | 1 | $-20032.92 | -4.2% |
| **+10¢** | 55923 | 44765 | 11158 (218) | 0 | $-18611.60 | -5.3% |
| **+15¢** | 46817 | 34799 | 12018 (276) | 1 | $-16668.30 | -5.7% |
| **+20¢** | 41648 | 29000 | 12648 (344) | 2 | $-15017.06 | -5.7% |
| **+10¢ (15¢ stop)** | 91362 | 91142 | 220 (136) | 0 | $-33732.38 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 11-28 21:28 | +10 stop | BNB | UP | 0.56 | 0.91 | 3.26 |
| 11-28 21:28 | +10 | BNB | UP | 0.58 | 0.91 | 3.06 |
| 11-28 21:28 | +5 | BNB | DOWN | 0.69 | open |  |
| 11-28 21:27 | +10 stop | BNB | DOWN | 0.63 | 0.39 | -2.74 |
| 11-28 21:26 | +10 stop | BNB | UP | 0.56 | 0.38 | -2.15 |
| 11-28 21:25 | +10 stop | DOGE | DOWN | 0.61 | 0.84 | 2.03 |
| 11-28 21:25 | +10 stop | SOL | DOWN | 0.70 | 0.89 | 1.68 |
| 11-28 21:25 | +15 | SOL | DOWN | 0.70 | 0.89 | 1.68 |
| 11-28 21:25 | +10 | SOL | DOWN | 0.70 | 0.89 | 1.68 |
| 11-28 21:25 | +5 | SOL | DOWN | 0.69 | 0.77 | 0.52 |
| 11-28 21:23 | +10 stop | BTC | DOWN | 0.69 | 0.86 | 1.46 |
| 11-28 21:23 | +15 | BTC | DOWN | 0.69 | 0.86 | 1.46 |
| 11-28 21:23 | +10 | BTC | DOWN | 0.69 | 0.86 | 1.46 |
| 11-28 21:23 | +5 | BTC | DOWN | 0.69 | 0.86 | 1.46 |
| 11-28 21:23 | +10 stop | BNB | DOWN | 0.56 | 0.39 | -2.05 |
| 11-28 21:23 | +15 | BNB | DOWN | 0.56 | open |  |
| 11-28 21:23 | +10 | BNB | DOWN | 0.56 | 0.66 | 0.66 |
| 11-28 21:23 | +5 | BNB | DOWN | 0.56 | 0.62 | 0.25 |
| 11-28 21:22 | +10 stop | DOGE | DOWN | 0.63 | 0.47 | -1.95 |
| 11-28 21:22 | +15 | DOGE | DOWN | 0.63 | 0.84 | 1.83 |
| 11-28 21:22 | +10 | DOGE | DOWN | 0.63 | 0.84 | 1.83 |
| 11-28 21:22 | +5 | DOGE | DOWN | 0.63 | 0.84 | 1.83 |
| 11-28 21:21 | +10 stop | BNB | DOWN | 0.61 | 0.76 | 1.15 |
| 11-28 21:21 | +5 | BNB | DOWN | 0.62 | 0.67 | 0.17 |
| 11-28 21:19 | +5 | BTC | DOWN | 0.57 | 0.66 | 0.56 |
| 11-28 21:19 | +10 | XRP | DOWN | 0.62 | 0.75 | 0.99 |
| 11-28 21:19 | +10 stop | BNB | DOWN | 0.45 | 0.58 | 0.94 |
| 11-28 21:19 | +5 | BNB | DOWN | 0.45 | 0.58 | 0.94 |
| 11-28 21:19 | +5 | XRP | DOWN | 0.65 | 0.75 | 0.70 |
| 11-28 21:18 | +10 stop | XRP | DOWN | 0.58 | 0.75 | 1.38 |
| 11-28 21:18 | +15 | XRP | DOWN | 0.58 | 0.75 | 1.38 |
| 11-28 21:18 | +5 | BNB | DOWN | 0.52 | 0.66 | 1.06 |
| 11-28 21:17 | +10 stop | XRP | DOWN | 0.55 | 0.36 | -2.25 |
| 11-28 21:17 | +10 | XRP | DOWN | 0.55 | 0.65 | 0.66 |
| 11-28 21:17 | +5 | XRP | DOWN | 0.55 | 0.60 | 0.15 |
| 11-28 21:16 | +10 stop | BTC | DOWN | 0.67 | 0.81 | 1.13 |
| 11-28 21:16 | +20 | BTC | DOWN | 0.67 | 0.90 | 2.11 |
| 11-28 21:16 | +15 | BTC | DOWN | 0.67 | 0.82 | 1.23 |
| 11-28 21:16 | +10 | BTC | DOWN | 0.67 | 0.81 | 1.13 |
| 11-28 21:16 | +5 | BTC | DOWN | 0.67 | 0.72 | 0.19 |

# Range-Scalp Bot

*Updated Fri Jan 01 20:36 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 109846 | 95838 | 14008 (291) | 5 | $-29454.94 | -4.3% |
| **+10¢** | 81213 | 64795 | 16418 (362) | 7 | $-28024.56 | -5.5% |
| **+15¢** | 67899 | 50245 | 17654 (457) | 7 | $-25173.57 | -5.9% |
| **+20¢** | 60418 | 41863 | 18555 (560) | 8 | $-22512.14 | -5.9% |
| **+10¢ (15¢ stop)** | 131998 | 131602 | 396 (239) | 7 | $-46391.01 | -5.6% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 01-01 20:36 | +5 | DOGE | DOWN | 0.59 | 0.65 | 0.27 |
| 01-01 20:35 | +10 stop | BNB | DOWN | 0.67 | open |  |
| 01-01 20:35 | +15 | BNB | DOWN | 0.67 | open |  |
| 01-01 20:35 | +10 | BNB | DOWN | 0.67 | open |  |
| 01-01 20:35 | +5 | BNB | DOWN | 0.67 | open |  |
| 01-01 20:35 | +10 stop | HYPE | DOWN | 0.63 | open |  |
| 01-01 20:35 | +10 | HYPE | DOWN | 0.63 | open |  |
| 01-01 20:35 | +10 stop | NEAR | DOWN | 0.49 | open |  |
| 01-01 20:35 | +5 | NEAR | DOWN | 0.49 | 0.54 | 0.14 |
| 01-01 20:34 | +10 stop | ZEC | UP | 0.55 | open |  |
| 01-01 20:34 | +10 stop | BNB | DOWN | 0.64 | 0.76 | 0.90 |
| 01-01 20:34 | +10 | BNB | DOWN | 0.64 | 0.76 | 0.90 |
| 01-01 20:34 | +5 | BNB | DOWN | 0.65 | 0.76 | 0.81 |
| 01-01 20:33 | +5 | HYPE | DOWN | 0.70 | open |  |
| 01-01 20:33 | +10 stop | ZEC | UP | 0.56 | 0.66 | 0.66 |
| 01-01 20:33 | +10 stop | BTC | UP | 0.51 | open |  |
| 01-01 20:33 | +10 stop | NEAR | UP | 0.63 | 0.48 | -1.85 |
| 01-01 20:32 | +10 stop | ETH | UP | 0.66 | open |  |
| 01-01 20:32 | +5 | NEAR | DOWN | 0.44 | 0.51 | 0.34 |
| 01-01 20:32 | +5 | SOL | DOWN | 0.68 | 0.74 | 0.30 |
| 01-01 20:32 | +5 | XRP | DOWN | 0.71 | 0.77 | 0.32 |
| 01-01 20:32 | +10 stop | NEAR | DOWN | 0.56 | 0.39 | -2.05 |
| 01-01 20:32 | +20 | NEAR | DOWN | 0.56 | open |  |
| 01-01 20:32 | +15 | NEAR | DOWN | 0.56 | open |  |
| 01-01 20:32 | +10 | NEAR | DOWN | 0.56 | open |  |
| 01-01 20:32 | +5 | NEAR | DOWN | 0.56 | 0.62 | 0.25 |
| 01-01 20:31 | +5 | HYPE | DOWN | 0.64 | 0.69 | 0.18 |
| 01-01 20:31 | +5 | ZEC | DOWN | 0.63 | open |  |
| 01-01 20:31 | +10 stop | BTC | DOWN | 0.60 | 0.45 | -1.85 |
| 01-01 20:31 | +20 | BTC | DOWN | 0.60 | open |  |
| 01-01 20:31 | +15 | BTC | DOWN | 0.60 | open |  |
| 01-01 20:31 | +10 | BTC | DOWN | 0.60 | open |  |
| 01-01 20:31 | +5 | BTC | DOWN | 0.60 | open |  |
| 01-01 20:30 | +10 stop | BNB | DOWN | 0.60 | 0.70 | 0.68 |
| 01-01 20:30 | +20 | BNB | DOWN | 0.60 | open |  |
| 01-01 20:30 | +15 | BNB | DOWN | 0.60 | 0.76 | 1.30 |
| 01-01 20:30 | +10 | BNB | DOWN | 0.60 | 0.70 | 0.68 |
| 01-01 20:30 | +5 | BNB | DOWN | 0.60 | 0.70 | 0.68 |
| 01-01 20:30 | +10 stop | DOGE | DOWN | 0.64 | open |  |
| 01-01 20:30 | +20 | DOGE | DOWN | 0.64 | open |  |

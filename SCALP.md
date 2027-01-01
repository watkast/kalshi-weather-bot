# Range-Scalp Bot

*Updated Fri Jan 01 22:08 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 109982 | 95963 | 14019 (291) | 2 | $-29451.18 | -4.3% |
| **+10¢** | 81311 | 64881 | 16430 (362) | 3 | $-28000.93 | -5.5% |
| **+15¢** | 67982 | 50313 | 17669 (457) | 4 | $-25144.84 | -5.9% |
| **+20¢** | 60493 | 41920 | 18573 (560) | 3 | $-22497.03 | -5.9% |
| **+10¢ (15¢ stop)** | 132140 | 131744 | 396 (239) | 1 | $-46431.39 | -5.6% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 01-01 22:07 | +15 | NEAR | DOWN | 0.71 | open |  |
| 01-01 22:07 | +5 | NEAR | DOWN | 0.71 | 0.76 | 0.22 |
| 01-01 22:07 | +5 | SOL | DOWN | 0.64 | 0.76 | 0.90 |
| 01-01 22:07 | +5 | HYPE | UP | 0.57 | open |  |
| 01-01 22:06 | +10 stop | HYPE | UP | 0.68 | 0.35 | -3.62 |
| 01-01 22:06 | +10 | HYPE | UP | 0.68 | open |  |
| 01-01 22:06 | +10 stop | ETH | DOWN | 0.55 | 0.65 | 0.66 |
| 01-01 22:06 | +10 stop | XRP | DOWN | 0.62 | 0.79 | 1.41 |
| 01-01 22:06 | +10 stop | ZEC | DOWN | 0.59 | 0.78 | 1.60 |
| 01-01 22:06 | +10 | ZEC | DOWN | 0.59 | 0.78 | 1.60 |
| 01-01 22:06 | +5 | ZEC | DOWN | 0.59 | 0.68 | 0.57 |
| 01-01 22:05 | +10 stop | ETH | DOWN | 0.55 | 0.65 | 0.66 |
| 01-01 22:05 | +10 stop | NEAR | DOWN | 0.60 | 0.76 | 1.30 |
| 01-01 22:05 | +10 | NEAR | DOWN | 0.60 | 0.76 | 1.30 |
| 01-01 22:05 | +20 | BTC | DOWN | 0.65 | open |  |
| 01-01 22:05 | +15 | BTC | DOWN | 0.64 | open |  |
| 01-01 22:05 | +5 | SOL | DOWN | 0.50 | 0.61 | 0.75 |
| 01-01 22:05 | +10 stop | BTC | DOWN | 0.70 | open |  |
| 01-01 22:05 | +10 | BTC | DOWN | 0.70 | open |  |
| 01-01 22:05 | +5 | BTC | DOWN | 0.71 | 0.77 | 0.32 |
| 01-01 22:05 | +5 | DOGE | DOWN | 0.65 | 0.74 | 0.60 |
| 01-01 22:05 | +5 | NEAR | DOWN | 0.63 | 0.69 | 0.28 |
| 01-01 22:04 | +5 | HYPE | UP | 0.59 | 0.65 | 0.27 |
| 01-01 22:03 | +5 | NEAR | DOWN | 0.54 | 0.61 | 0.35 |
| 01-01 22:03 | +10 stop | ETH | UP | 0.50 | 0.34 | -1.94 |
| 01-01 22:03 | +10 stop | BNB | DOWN | 0.69 | 0.80 | 0.83 |
| 01-01 22:03 | +10 | BNB | DOWN | 0.68 | 0.80 | 0.92 |
| 01-01 22:03 | +5 | BNB | DOWN | 0.68 | 0.76 | 0.51 |
| 01-01 22:03 | +5 | ZEC | DOWN | 0.65 | 0.70 | 0.20 |
| 01-01 22:02 | +5 | ZEC | DOWN | 0.62 | 0.67 | 0.17 |
| 01-01 22:02 | +10 stop | HYPE | DOWN | 0.50 | 0.60 | 0.65 |
| 01-01 22:02 | +20 | HYPE | DOWN | 0.50 | 0.83 | 3.02 |
| 01-01 22:02 | +15 | HYPE | DOWN | 0.50 | 0.83 | 3.02 |
| 01-01 22:02 | +10 | HYPE | DOWN | 0.50 | 0.60 | 0.65 |
| 01-01 22:02 | +5 | HYPE | DOWN | 0.50 | 0.55 | 0.14 |
| 01-01 22:02 | +10 stop | NEAR | DOWN | 0.54 | 0.67 | 0.96 |
| 01-01 22:02 | +20 | NEAR | DOWN | 0.53 | 0.76 | 1.99 |
| 01-01 22:02 | +15 | NEAR | DOWN | 0.53 | 0.69 | 1.27 |
| 01-01 22:02 | +10 | NEAR | DOWN | 0.53 | 0.67 | 1.06 |
| 01-01 22:02 | +5 | NEAR | DOWN | 0.53 | 0.58 | 0.14 |

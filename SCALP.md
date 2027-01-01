# Range-Scalp Bot

*Updated Fri Jan 01 12:20 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 109557 | 95568 | 13989 (291) | 1 | $-29474.40 | -4.3% |
| **+10¢** | 80996 | 64602 | 16394 (362) | 2 | $-28081.73 | -5.5% |
| **+15¢** | 67706 | 50080 | 17626 (457) | 2 | $-25254.95 | -5.9% |
| **+20¢** | 60245 | 41720 | 18525 (560) | 2 | $-22621.80 | -6.0% |
| **+10¢ (15¢ stop)** | 131709 | 131313 | 396 (239) | 1 | $-46446.75 | -5.6% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 01-01 12:20 | +20 | HYPE | DOWN | 0.59 | open |  |
| 01-01 12:20 | +15 | HYPE | DOWN | 0.59 | open |  |
| 01-01 12:20 | +10 stop | HYPE | DOWN | 0.66 | open |  |
| 01-01 12:18 | +5 | ZEC | UP | 0.69 | 0.84 | 1.25 |
| 01-01 12:18 | +5 | NEAR | UP | 0.63 | 0.68 | 0.17 |
| 01-01 12:17 | +10 stop | BTC | DOWN | 0.70 | 0.80 | 0.73 |
| 01-01 12:17 | +15 | BTC | DOWN | 0.70 | 0.88 | 1.57 |
| 01-01 12:17 | +10 | BTC | DOWN | 0.70 | 0.80 | 0.73 |
| 01-01 12:17 | +5 | BTC | DOWN | 0.70 | 0.75 | 0.21 |
| 01-01 12:17 | +10 stop | ETH | DOWN | 0.69 | 0.79 | 0.73 |
| 01-01 12:17 | +20 | ETH | DOWN | 0.69 | 0.95 | 2.39 |
| 01-01 12:17 | +15 | ETH | DOWN | 0.69 | 0.95 | 2.39 |
| 01-01 12:17 | +10 | ETH | DOWN | 0.69 | 0.79 | 0.73 |
| 01-01 12:17 | +5 | ETH | DOWN | 0.69 | 0.76 | 0.42 |
| 01-01 12:17 | +10 stop | HYPE | UP | 0.60 | 0.43 | -2.05 |
| 01-01 12:17 | +10 | HYPE | UP | 0.60 | open |  |
| 01-01 12:17 | +5 | HYPE | UP | 0.60 | open |  |
| 01-01 12:17 | +10 stop | NEAR | DOWN | 0.52 | 0.36 | -1.95 |
| 01-01 12:17 | +20 | NEAR | DOWN | 0.52 | open |  |
| 01-01 12:17 | +15 | NEAR | DOWN | 0.52 | open |  |
| 01-01 12:17 | +10 | NEAR | DOWN | 0.52 | open |  |
| 01-01 12:17 | +5 | NEAR | DOWN | 0.52 | 0.57 | 0.14 |
| 01-01 12:16 | +10 stop | DOGE | DOWN | 0.66 | 0.77 | 0.81 |
| 01-01 12:16 | +20 | DOGE | DOWN | 0.66 | 0.92 | 2.40 |
| 01-01 12:16 | +15 | DOGE | DOWN | 0.66 | 0.84 | 1.54 |
| 01-01 12:16 | +10 | DOGE | DOWN | 0.67 | 0.77 | 0.71 |
| 01-01 12:16 | +5 | DOGE | DOWN | 0.67 | 0.77 | 0.71 |
| 01-01 12:16 | +10 stop | BNB | DOWN | 0.66 | 0.77 | 0.81 |
| 01-01 12:16 | +20 | BNB | DOWN | 0.65 | 0.86 | 1.85 |
| 01-01 12:16 | +15 | BNB | DOWN | 0.65 | 0.81 | 1.33 |
| 01-01 12:16 | +10 | BNB | DOWN | 0.65 | 0.77 | 0.91 |
| 01-01 12:16 | +5 | BNB | DOWN | 0.65 | 0.77 | 0.91 |
| 01-01 12:16 | +10 stop | BTC | DOWN | 0.53 | 0.70 | 1.37 |
| 01-01 12:16 | +20 | BTC | DOWN | 0.53 | 0.75 | 1.88 |
| 01-01 12:16 | +15 | BTC | DOWN | 0.53 | 0.70 | 1.37 |
| 01-01 12:16 | +10 | BTC | DOWN | 0.53 | 0.70 | 1.37 |
| 01-01 12:16 | +5 | BTC | DOWN | 0.53 | 0.60 | 0.35 |
| 01-01 12:16 | +10 stop | ETH | DOWN | 0.59 | 0.80 | 1.81 |
| 01-01 12:16 | +20 | ETH | DOWN | 0.59 | 0.80 | 1.81 |
| 01-01 12:16 | +15 | ETH | DOWN | 0.60 | 0.80 | 1.71 |

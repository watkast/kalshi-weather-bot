# Range-Scalp Bot

*Updated Fri Jan 01 19:55 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 109810 | 95805 | 14005 (291) | 0 | $-29450.31 | -4.3% |
| **+10¢** | 81185 | 64772 | 16413 (362) | 2 | $-28015.03 | -5.5% |
| **+15¢** | 67875 | 50227 | 17648 (457) | 1 | $-25159.46 | -5.9% |
| **+20¢** | 60397 | 41849 | 18548 (560) | 1 | $-22493.19 | -5.9% |
| **+10¢ (15¢ stop)** | 131955 | 131559 | 396 (239) | 0 | $-46380.66 | -5.6% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 01-01 19:53 | +10 stop | HYPE | UP | 0.58 | 0.17 | -4.35 |
| 01-01 19:52 | +5 | ZEC | DOWN | 0.56 | 0.61 | 0.15 |
| 01-01 19:51 | +10 stop | ZEC | DOWN | 0.59 | 0.82 | 2.02 |
| 01-01 19:51 | +10 | ZEC | DOWN | 0.59 | 0.82 | 2.02 |
| 01-01 19:51 | +5 | ZEC | DOWN | 0.59 | 0.65 | 0.27 |
| 01-01 19:51 | +10 stop | ZEC | UP | 0.58 | 0.69 | 0.77 |
| 01-01 19:51 | +10 | ZEC | UP | 0.58 | 0.69 | 0.77 |
| 01-01 19:51 | +5 | ZEC | UP | 0.58 | 0.69 | 0.77 |
| 01-01 19:51 | +5 | NEAR | DOWN | 0.67 | 0.77 | 0.71 |
| 01-01 19:50 | +5 | BTC | DOWN | 0.63 | 0.70 | 0.38 |
| 01-01 19:50 | +10 stop | SOL | DOWN | 0.67 | 0.83 | 1.34 |
| 01-01 19:50 | +15 | SOL | DOWN | 0.67 | 0.83 | 1.34 |
| 01-01 19:50 | +10 stop | XRP | DOWN | 0.55 | 0.79 | 2.10 |
| 01-01 19:50 | +5 | SOL | DOWN | 0.61 | 0.66 | 0.17 |
| 01-01 19:50 | +5 | XRP | DOWN | 0.52 | 0.58 | 0.24 |
| 01-01 19:49 | +10 stop | ZEC | UP | 0.57 | 0.67 | 0.67 |
| 01-01 19:49 | +15 | ZEC | UP | 0.57 | open |  |
| 01-01 19:49 | +10 | ZEC | UP | 0.55 | 0.67 | 0.86 |
| 01-01 19:49 | +5 | ZEC | UP | 0.55 | 0.67 | 0.86 |
| 01-01 19:49 | +10 stop | DOGE | DOWN | 0.71 | 0.85 | 1.16 |
| 01-01 19:49 | +10 | DOGE | DOWN | 0.71 | 0.85 | 1.16 |
| 01-01 19:49 | +5 | DOGE | DOWN | 0.71 | 0.76 | 0.22 |
| 01-01 19:49 | +5 | SOL | UP | 0.39 | 0.61 | 1.86 |
| 01-01 19:49 | +10 stop | HYPE | DOWN | 0.65 | 0.50 | -1.84 |
| 01-01 19:49 | +20 | HYPE | DOWN | 0.65 | 0.86 | 1.85 |
| 01-01 19:49 | +15 | HYPE | DOWN | 0.65 | 0.82 | 1.43 |
| 01-01 19:49 | +10 | HYPE | DOWN | 0.65 | 0.82 | 1.43 |
| 01-01 19:49 | +5 | HYPE | DOWN | 0.65 | 0.82 | 1.43 |
| 01-01 19:49 | +10 stop | NEAR | DOWN | 0.65 | 0.77 | 0.91 |
| 01-01 19:49 | +15 | NEAR | DOWN | 0.65 | 0.83 | 1.54 |
| 01-01 19:49 | +10 | NEAR | DOWN | 0.65 | 0.77 | 0.91 |
| 01-01 19:49 | +5 | NEAR | DOWN | 0.65 | 0.70 | 0.19 |
| 01-01 19:48 | +5 | BNB | DOWN | 0.70 | 0.78 | 0.52 |
| 01-01 19:48 | +5 | ZEC | UP | 0.59 | 0.72 | 0.98 |
| 01-01 19:47 | +5 | NEAR | DOWN | 0.58 | 0.69 | 0.77 |
| 01-01 19:47 | +5 | BTC | DOWN | 0.57 | 0.64 | 0.35 |
| 01-01 19:47 | +10 stop | DOGE | DOWN | 0.60 | 0.71 | 0.78 |
| 01-01 19:47 | +20 | DOGE | DOWN | 0.60 | 0.85 | 2.24 |
| 01-01 19:47 | +15 | DOGE | DOWN | 0.60 | 0.75 | 1.19 |
| 01-01 19:47 | +10 | DOGE | DOWN | 0.60 | 0.71 | 0.78 |

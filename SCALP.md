# Range-Scalp Bot

*Updated Fri Jan 01 18:44 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 109726 | 95723 | 14003 (291) | 2 | $-29483.46 | -4.3% |
| **+10¢** | 81125 | 64713 | 16412 (362) | 1 | $-28071.04 | -5.5% |
| **+15¢** | 67823 | 50179 | 17644 (457) | 1 | $-25212.33 | -5.9% |
| **+20¢** | 60351 | 41808 | 18543 (560) | 2 | $-22555.32 | -6.0% |
| **+10¢ (15¢ stop)** | 131881 | 131485 | 396 (239) | 0 | $-46412.16 | -5.6% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 01-01 18:42 | +10 stop | BNB | UP | 0.71 | 0.91 | 1.78 |
| 01-01 18:42 | +20 | BNB | UP | 0.71 | open |  |
| 01-01 18:42 | +5 | BNB | UP | 0.70 | 0.80 | 0.73 |
| 01-01 18:42 | +5 | XRP | DOWN | 0.65 | 0.90 | 2.27 |
| 01-01 18:41 | +10 stop | XRP | DOWN | 0.60 | 0.90 | 2.76 |
| 01-01 18:41 | +15 | XRP | DOWN | 0.60 | 0.90 | 2.76 |
| 01-01 18:41 | +10 | XRP | DOWN | 0.60 | 0.90 | 2.76 |
| 01-01 18:41 | +5 | XRP | DOWN | 0.60 | 0.65 | 0.17 |
| 01-01 18:40 | +10 | ETH | DOWN | 0.67 | 0.80 | 1.02 |
| 01-01 18:40 | +5 | ETH | DOWN | 0.71 | 0.80 | 0.63 |
| 01-01 18:40 | +10 stop | NEAR | UP | 0.69 | 0.95 | 2.45 |
| 01-01 18:40 | +20 | NEAR | UP | 0.69 | 0.95 | 2.45 |
| 01-01 18:40 | +15 | NEAR | UP | 0.69 | 0.95 | 2.45 |
| 01-01 18:40 | +10 | NEAR | UP | 0.70 | 0.95 | 2.35 |
| 01-01 18:39 | +10 stop | HYPE | UP | 0.71 | 0.81 | 0.74 |
| 01-01 18:39 | +15 | HYPE | UP | 0.71 | 0.86 | 1.26 |
| 01-01 18:39 | +10 | HYPE | UP | 0.71 | 0.81 | 0.74 |
| 01-01 18:39 | +5 | HYPE | UP | 0.71 | 0.81 | 0.74 |
| 01-01 18:36 | +5 | BNB | UP | 0.62 | 0.73 | 0.79 |
| 01-01 18:36 | +5 | XRP | DOWN | 0.68 | 0.75 | 0.40 |
| 01-01 18:36 | +10 stop | NEAR | UP | 0.59 | 0.81 | 1.92 |
| 01-01 18:35 | +5 | BNB | UP | 0.59 | 0.66 | 0.38 |
| 01-01 18:35 | +10 stop | DOGE | DOWN | 0.69 | 0.87 | 1.57 |
| 01-01 18:35 | +15 | DOGE | DOWN | 0.70 | 0.87 | 1.47 |
| 01-01 18:35 | +10 | DOGE | DOWN | 0.70 | 0.87 | 1.47 |
| 01-01 18:35 | +5 | DOGE | DOWN | 0.71 | 0.78 | 0.42 |
| 01-01 18:34 | +5 | SOL | DOWN | 0.61 | 0.72 | 0.78 |
| 01-01 18:34 | +10 stop | BTC | DOWN | 0.63 | 0.74 | 0.79 |
| 01-01 18:34 | +10 stop | NEAR | DOWN | 0.64 | 0.45 | -2.25 |
| 01-01 18:34 | +5 | NEAR | DOWN | 0.63 | open |  |
| 01-01 18:34 | +10 stop | ETH | DOWN | 0.62 | 0.43 | -2.25 |
| 01-01 18:34 | +5 | ETH | DOWN | 0.62 | 0.69 | 0.38 |
| 01-01 18:34 | +10 stop | SOL | DOWN | 0.56 | 0.72 | 1.27 |
| 01-01 18:34 | +20 | SOL | DOWN | 0.56 | 0.80 | 2.10 |
| 01-01 18:34 | +15 | SOL | DOWN | 0.56 | 0.72 | 1.27 |
| 01-01 18:34 | +10 | SOL | DOWN | 0.56 | 0.72 | 1.27 |
| 01-01 18:34 | +5 | SOL | DOWN | 0.55 | 0.60 | 0.15 |
| 01-01 18:33 | +5 | BNB | UP | 0.48 | 0.61 | 0.95 |
| 01-01 18:33 | +10 stop | XRP | DOWN | 0.65 | 0.75 | 0.70 |
| 01-01 18:33 | +20 | XRP | DOWN | 0.66 | 0.90 | 2.17 |

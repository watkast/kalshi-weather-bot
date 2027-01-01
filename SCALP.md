# Range-Scalp Bot

*Updated Fri Jan 01 09:27 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 109359 | 95394 | 13965 (291) | 5 | $-29422.31 | -4.3% |
| **+10¢** | 80840 | 64472 | 16368 (362) | 5 | $-28058.02 | -5.5% |
| **+15¢** | 67579 | 49978 | 17601 (457) | 6 | $-25255.85 | -6.0% |
| **+20¢** | 60133 | 41633 | 18500 (560) | 6 | $-22643.73 | -6.0% |
| **+10¢ (15¢ stop)** | 131483 | 131087 | 396 (239) | 3 | $-46459.13 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 01-01 09:27 | +10 stop | XRP | DOWN | 0.55 | open |  |
| 01-01 09:26 | +10 stop | ZEC | UP | 0.62 | open |  |
| 01-01 09:26 | +20 | ZEC | UP | 0.62 | open |  |
| 01-01 09:26 | +15 | ZEC | UP | 0.62 | open |  |
| 01-01 09:26 | +10 | ZEC | UP | 0.62 | open |  |
| 01-01 09:26 | +5 | ZEC | UP | 0.63 | open |  |
| 01-01 09:26 | +10 stop | HYPE | UP | 0.61 | 0.74 | 0.99 |
| 01-01 09:26 | +10 | HYPE | UP | 0.62 | 0.74 | 0.89 |
| 01-01 09:26 | +5 | HYPE | UP | 0.62 | 0.74 | 0.89 |
| 01-01 09:26 | +10 stop | BTC | UP | 0.57 | open |  |
| 01-01 09:26 | +20 | BTC | UP | 0.57 | open |  |
| 01-01 09:26 | +15 | BTC | UP | 0.57 | open |  |
| 01-01 09:26 | +10 | BTC | UP | 0.59 | open |  |
| 01-01 09:26 | +5 | BTC | UP | 0.59 | open |  |
| 01-01 09:25 | +10 stop | ETH | DOWN | 0.28 | 0.56 | 2.47 |
| 01-01 09:25 | +20 | ETH | DOWN | 0.32 | 0.56 | 2.06 |
| 01-01 09:25 | +15 | ETH | DOWN | 0.31 | 0.56 | 2.17 |
| 01-01 09:25 | +10 | ETH | DOWN | 0.31 | 0.56 | 2.17 |
| 01-01 09:25 | +5 | ETH | DOWN | 0.33 | 0.56 | 1.96 |
| 01-01 09:25 | +10 stop | DOGE | UP | 0.71 | 0.83 | 0.95 |
| 01-01 09:24 | +10 stop | SOL | UP | 0.57 | 0.67 | 0.66 |
| 01-01 09:24 | +10 stop | XRP | DOWN | 0.65 | 0.50 | -1.84 |
| 01-01 09:24 | +10 stop | NEAR | DOWN | 0.56 | 0.30 | -2.93 |
| 01-01 09:24 | +20 | NEAR | DOWN | 0.56 | open |  |
| 01-01 09:24 | +15 | NEAR | DOWN | 0.56 | open |  |
| 01-01 09:24 | +10 | NEAR | DOWN | 0.56 | open |  |
| 01-01 09:24 | +5 | NEAR | DOWN | 0.56 | open |  |
| 01-01 09:23 | +10 stop | DOGE | DOWN | 0.68 | 0.45 | -2.61 |
| 01-01 09:22 | +10 stop | SOL | DOWN | 0.61 | 0.43 | -2.13 |
| 01-01 09:22 | +10 stop | HYPE | DOWN | 0.56 | 0.41 | -1.85 |
| 01-01 09:21 | +10 stop | SOL | UP | 0.57 | 0.42 | -1.86 |
| 01-01 09:20 | +10 | NEAR | DOWN | 0.65 | 0.77 | 0.91 |
| 01-01 09:20 | +10 stop | SOL | DOWN | 0.60 | 0.44 | -1.99 |
| 01-01 09:20 | +5 | SOL | DOWN | 0.60 | open |  |
| 01-01 09:20 | +10 stop | HYPE | DOWN | 0.62 | 0.75 | 0.99 |
| 01-01 09:19 | +10 stop | XRP | DOWN | 0.70 | 0.82 | 0.94 |
| 01-01 09:19 | +15 | ZEC | UP | 0.67 | 0.83 | 1.34 |
| 01-01 09:19 | +10 stop | DOGE | DOWN | 0.69 | 0.81 | 0.96 |
| 01-01 09:19 | +10 stop | SOL | UP | 0.50 | 0.34 | -1.94 |
| 01-01 09:18 | +10 stop | NEAR | DOWN | 0.56 | 0.68 | 0.86 |

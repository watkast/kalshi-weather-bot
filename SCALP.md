# Range-Scalp Bot

*Updated Fri Jan 01 21:57 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 109957 | 95941 | 14016 (291) | 5 | $-29444.42 | -4.3% |
| **+10¢** | 81294 | 64868 | 16426 (362) | 6 | $-27991.94 | -5.5% |
| **+15¢** | 67968 | 50304 | 17664 (457) | 7 | $-25131.80 | -5.9% |
| **+20¢** | 60479 | 41913 | 18566 (560) | 7 | $-22471.23 | -5.9% |
| **+10¢ (15¢ stop)** | 132119 | 131723 | 396 (239) | 4 | $-46431.90 | -5.6% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 01-01 21:57 | +10 stop | DOGE | UP | 0.61 | open |  |
| 01-01 21:57 | +10 | DOGE | UP | 0.61 | open |  |
| 01-01 21:57 | +5 | DOGE | UP | 0.61 | open |  |
| 01-01 21:57 | +10 stop | HYPE | DOWN | 0.59 | open |  |
| 01-01 21:57 | +20 | HYPE | DOWN | 0.59 | open |  |
| 01-01 21:57 | +15 | HYPE | DOWN | 0.60 | open |  |
| 01-01 21:57 | +10 | HYPE | DOWN | 0.60 | open |  |
| 01-01 21:57 | +5 | HYPE | DOWN | 0.60 | open |  |
| 01-01 21:57 | +5 | SOL | UP | 0.61 | open |  |
| 01-01 21:57 | +5 | NEAR | UP | 0.49 | 0.54 | 0.14 |
| 01-01 21:57 | +10 stop | BNB | DOWN | 0.56 | 0.41 | -1.85 |
| 01-01 21:57 | +20 | BNB | DOWN | 0.57 | open |  |
| 01-01 21:57 | +15 | BNB | DOWN | 0.59 | open |  |
| 01-01 21:57 | +10 | BNB | DOWN | 0.59 | open |  |
| 01-01 21:57 | +5 | BNB | DOWN | 0.59 | open |  |
| 01-01 21:57 | +10 stop | ETH | UP | 0.60 | 0.85 | 2.25 |
| 01-01 21:57 | +15 | ETH | UP | 0.59 | 0.85 | 2.34 |
| 01-01 21:57 | +10 | ETH | UP | 0.58 | 0.85 | 2.43 |
| 01-01 21:57 | +5 | ETH | UP | 0.56 | 0.65 | 0.61 |
| 01-01 21:57 | +10 stop | SOL | UP | 0.56 | open |  |
| 01-01 21:57 | +15 | SOL | UP | 0.56 | open |  |
| 01-01 21:57 | +5 | SOL | UP | 0.56 | 0.62 | 0.25 |
| 01-01 21:56 | +10 stop | NEAR | DOWN | 0.45 | open |  |
| 01-01 21:56 | +20 | NEAR | DOWN | 0.45 | open |  |
| 01-01 21:56 | +15 | NEAR | DOWN | 0.45 | open |  |
| 01-01 21:56 | +10 | NEAR | DOWN | 0.45 | open |  |
| 01-01 21:56 | +5 | NEAR | DOWN | 0.45 | 0.54 | 0.54 |
| 01-01 21:56 | +10 stop | BTC | DOWN | 0.36 | 0.58 | 1.85 |
| 01-01 21:55 | +5 | HYPE | UP | 0.32 | 0.50 | 1.46 |
| 01-01 21:55 | +15 | ZEC | UP | 0.50 | open |  |
| 01-01 21:55 | +5 | HYPE | UP | 0.50 | 0.57 | 0.34 |
| 01-01 21:54 | +10 stop | HYPE | UP | 0.56 | 0.27 | -3.22 |
| 01-01 21:54 | +5 | HYPE | UP | 0.56 | 0.62 | 0.25 |
| 01-01 21:54 | +10 stop | SOL | UP | 0.68 | 0.44 | -2.74 |
| 01-01 21:54 | +10 | SOL | UP | 0.68 | open |  |
| 01-01 21:54 | +5 | SOL | UP | 0.68 | 0.77 | 0.61 |
| 01-01 21:53 | +10 stop | ZEC | UP | 0.67 | 0.37 | -3.33 |
| 01-01 21:53 | +5 | DOGE | UP | 0.68 | 0.78 | 0.75 |
| 01-01 21:53 | +5 | BNB | DOWN | 0.66 | 0.73 | 0.40 |
| 01-01 21:53 | +10 stop | ZEC | UP | 0.56 | 0.67 | 0.76 |

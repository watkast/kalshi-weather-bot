# Range-Scalp Bot

*Updated Fri Jan 01 17:53 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 109655 | 95661 | 13994 (291) | 7 | $-29455.41 | -4.3% |
| **+10¢** | 81072 | 64670 | 16402 (362) | 6 | $-28059.05 | -5.5% |
| **+15¢** | 67770 | 50137 | 17633 (457) | 8 | $-25208.16 | -5.9% |
| **+20¢** | 60307 | 41775 | 18532 (560) | 8 | $-22552.47 | -6.0% |
| **+10¢ (15¢ stop)** | 131821 | 131425 | 396 (239) | 1 | $-46431.51 | -5.6% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 01-01 17:52 | +10 stop | ETH | UP | 0.54 | 0.65 | 0.76 |
| 01-01 17:52 | +10 | ETH | UP | 0.54 | 0.65 | 0.76 |
| 01-01 17:51 | +5 | ETH | UP | 0.65 | open |  |
| 01-01 17:50 | +10 stop | HYPE | DOWN | 0.58 | 0.70 | 0.87 |
| 01-01 17:50 | +10 stop | BTC | DOWN | 0.58 | open |  |
| 01-01 17:49 | +10 stop | BNB | DOWN | 0.64 | 0.75 | 0.79 |
| 01-01 17:48 | +10 stop | XRP | DOWN | 0.61 | 0.74 | 0.99 |
| 01-01 17:48 | +10 stop | DOGE | DOWN | 0.60 | 0.74 | 1.09 |
| 01-01 17:48 | +10 stop | HYPE | DOWN | 0.67 | 0.48 | -2.24 |
| 01-01 17:48 | +10 stop | NEAR | DOWN | 0.61 | 0.72 | 0.78 |
| 01-01 17:47 | +10 stop | SOL | DOWN | 0.66 | 0.76 | 0.71 |
| 01-01 17:47 | +10 | SOL | DOWN | 0.66 | 0.76 | 0.71 |
| 01-01 17:47 | +5 | SOL | DOWN | 0.66 | 0.74 | 0.50 |
| 01-01 17:47 | +10 stop | BNB | UP | 0.52 | 0.35 | -2.04 |
| 01-01 17:46 | +10 stop | ZEC | DOWN | 0.63 | 0.74 | 0.79 |
| 01-01 17:46 | +20 | ZEC | DOWN | 0.64 | 0.84 | 1.73 |
| 01-01 17:46 | +15 | ZEC | DOWN | 0.64 | 0.84 | 1.73 |
| 01-01 17:46 | +10 | ZEC | DOWN | 0.64 | 0.74 | 0.69 |
| 01-01 17:46 | +5 | ZEC | DOWN | 0.63 | 0.68 | 0.17 |
| 01-01 17:46 | +10 stop | DOGE | UP | 0.56 | 0.41 | -1.85 |
| 01-01 17:46 | +20 | DOGE | UP | 0.56 | open |  |
| 01-01 17:46 | +15 | DOGE | UP | 0.56 | open |  |
| 01-01 17:46 | +10 | DOGE | UP | 0.56 | open |  |
| 01-01 17:46 | +5 | DOGE | UP | 0.55 | open |  |
| 01-01 17:46 | +10 stop | ETH | UP | 0.52 | 0.62 | 0.65 |
| 01-01 17:46 | +20 | ETH | UP | 0.52 | open |  |
| 01-01 17:46 | +15 | ETH | UP | 0.52 | open |  |
| 01-01 17:46 | +10 | ETH | UP | 0.52 | 0.62 | 0.65 |
| 01-01 17:46 | +5 | ETH | UP | 0.52 | 0.61 | 0.55 |
| 01-01 17:46 | +10 stop | HYPE | UP | 0.59 | 0.41 | -2.14 |
| 01-01 17:46 | +20 | HYPE | UP | 0.59 | open |  |
| 01-01 17:46 | +15 | HYPE | UP | 0.59 | open |  |
| 01-01 17:46 | +10 | HYPE | UP | 0.59 | open |  |
| 01-01 17:46 | +5 | HYPE | UP | 0.59 | open |  |
| 01-01 17:46 | +10 stop | SOL | UP | 0.56 | 0.66 | 0.66 |
| 01-01 17:46 | +20 | SOL | UP | 0.56 | open |  |
| 01-01 17:46 | +15 | SOL | UP | 0.56 | open |  |
| 01-01 17:46 | +10 | SOL | UP | 0.56 | 0.66 | 0.66 |
| 01-01 17:46 | +5 | SOL | UP | 0.56 | 0.66 | 0.66 |
| 01-01 17:46 | +10 stop | XRP | UP | 0.51 | 0.35 | -1.94 |

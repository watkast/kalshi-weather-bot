# Range-Scalp Bot

*Updated Fri Jan 01 02:54 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 109060 | 95139 | 13921 (291) | 6 | $-29286.95 | -4.3% |
| **+10¢** | 80610 | 64293 | 16317 (362) | 6 | $-27924.81 | -5.5% |
| **+15¢** | 67393 | 49847 | 17546 (457) | 6 | $-25110.99 | -5.9% |
| **+20¢** | 59961 | 41517 | 18444 (560) | 6 | $-22529.94 | -6.0% |
| **+10¢ (15¢ stop)** | 131104 | 130708 | 396 (239) | 1 | $-46339.02 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 01-01 02:53 | +10 stop | BTC | UP | 0.61 | 0.73 | 0.89 |
| 01-01 02:52 | +10 stop | BNB | UP | 0.71 | 0.85 | 1.16 |
| 01-01 02:52 | +10 stop | NEAR | DOWN | 0.71 | 0.49 | -2.53 |
| 01-01 02:52 | +15 | NEAR | DOWN | 0.71 | open |  |
| 01-01 02:52 | +10 | NEAR | DOWN | 0.71 | open |  |
| 01-01 02:52 | +5 | NEAR | DOWN | 0.71 | open |  |
| 01-01 02:52 | +10 stop | ZEC | UP | 0.43 | open |  |
| 01-01 02:52 | +5 | ETH | DOWN | 0.71 | 0.80 | 0.63 |
| 01-01 02:51 | +5 | SOL | DOWN | 0.68 | open |  |
| 01-01 02:50 | +10 stop | BNB | UP | 0.56 | 0.66 | 0.66 |
| 01-01 02:50 | +10 stop | BTC | UP | 0.58 | 0.68 | 0.66 |
| 01-01 02:50 | +10 stop | ETH | DOWN | 0.63 | 0.80 | 1.40 |
| 01-01 02:50 | +10 stop | ZEC | DOWN | 0.60 | 0.43 | -2.04 |
| 01-01 02:50 | +10 stop | HYPE | UP | 0.71 | 0.84 | 1.05 |
| 01-01 02:49 | +5 | SOL | DOWN | 0.59 | 0.67 | 0.47 |
| 01-01 02:49 | +5 | ETH | DOWN | 0.64 | 0.71 | 0.38 |
| 01-01 02:49 | +5 | BNB | DOWN | 0.59 | open |  |
| 01-01 02:47 | +5 | NEAR | DOWN | 0.68 | 0.73 | 0.20 |
| 01-01 02:47 | +5 | BTC | DOWN | 0.64 | open |  |
| 01-01 02:47 | +10 stop | ETH | DOWN | 0.64 | 0.44 | -2.35 |
| 01-01 02:47 | +10 | ETH | DOWN | 0.64 | 0.80 | 1.31 |
| 01-01 02:47 | +5 | ETH | DOWN | 0.64 | 0.70 | 0.28 |
| 01-01 02:47 | +5 | HYPE | DOWN | 0.71 | open |  |
| 01-01 02:47 | +5 | SOL | DOWN | 0.67 | 0.72 | 0.19 |
| 01-01 02:47 | +5 | XRP | DOWN | 0.61 | 0.74 | 0.99 |
| 01-01 02:46 | +10 stop | BTC | DOWN | 0.64 | 0.40 | -2.74 |
| 01-01 02:46 | +20 | BTC | DOWN | 0.64 | open |  |
| 01-01 02:46 | +15 | BTC | DOWN | 0.64 | open |  |
| 01-01 02:46 | +10 | BTC | DOWN | 0.64 | open |  |
| 01-01 02:46 | +5 | BTC | DOWN | 0.64 | 0.70 | 0.28 |
| 01-01 02:46 | +10 stop | ZEC | DOWN | 0.71 | 0.55 | -1.93 |
| 01-01 02:46 | +20 | ZEC | DOWN | 0.71 | open |  |
| 01-01 02:46 | +15 | ZEC | DOWN | 0.71 | open |  |
| 01-01 02:46 | +10 | ZEC | DOWN | 0.71 | open |  |
| 01-01 02:46 | +5 | ZEC | DOWN | 0.71 | open |  |
| 01-01 02:46 | +10 stop | ETH | DOWN | 0.61 | 0.73 | 0.89 |
| 01-01 02:46 | +20 | ETH | DOWN | 0.61 | 0.82 | 1.82 |
| 01-01 02:46 | +15 | ETH | DOWN | 0.61 | 0.80 | 1.61 |
| 01-01 02:46 | +10 | ETH | DOWN | 0.62 | 0.73 | 0.79 |
| 01-01 02:46 | +5 | ETH | DOWN | 0.61 | 0.68 | 0.37 |

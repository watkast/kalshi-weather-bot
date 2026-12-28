# Range-Scalp Bot

*Updated Mon Dec 28 19:54 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 104890 | 91534 | 13356 (273) | 8 | $-28015.32 | -4.2% |
| **+10¢** | 77530 | 61874 | 15656 (334) | 8 | $-26752.78 | -5.5% |
| **+15¢** | 64837 | 48010 | 16827 (418) | 9 | $-23952.32 | -5.9% |
| **+20¢** | 57706 | 40003 | 17703 (518) | 9 | $-21538.34 | -6.0% |
| **+10¢ (15¢ stop)** | 126198 | 125829 | 369 (221) | 2 | $-44610.69 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-28 19:53 | +10 stop | BNB | DOWN | 0.61 | open |  |
| 12-28 19:53 | +10 stop | NEAR | UP | 0.63 | open |  |
| 12-28 19:52 | +10 stop | BNB | DOWN | 0.58 | 0.41 | -2.05 |
| 12-28 19:52 | +10 stop | DOGE | DOWN | 0.64 | 0.75 | 0.79 |
| 12-28 19:52 | +10 stop | ETH | UP | 0.65 | 0.75 | 0.70 |
| 12-28 19:51 | +10 stop | BTC | UP | 0.64 | 0.83 | 1.63 |
| 12-28 19:51 | +10 stop | ETH | UP | 0.60 | 0.70 | 0.68 |
| 12-28 19:51 | +10 stop | SOL | UP | 0.62 | 0.47 | -1.85 |
| 12-28 19:50 | +10 stop | ETH | DOWN | 0.64 | 0.42 | -2.55 |
| 12-28 19:50 | +10 | ETH | DOWN | 0.64 | open |  |
| 12-28 19:50 | +5 | ETH | DOWN | 0.64 | open |  |
| 12-28 19:50 | +10 stop | NEAR | UP | 0.64 | 0.84 | 1.73 |
| 12-28 19:50 | +10 stop | BNB | DOWN | 0.66 | 0.41 | -2.83 |
| 12-28 19:50 | +20 | BNB | DOWN | 0.66 | open |  |
| 12-28 19:50 | +15 | BNB | DOWN | 0.66 | open |  |
| 12-28 19:50 | +10 | BNB | DOWN | 0.65 | open |  |
| 12-28 19:50 | +5 | BNB | DOWN | 0.65 | open |  |
| 12-28 19:50 | +5 | BTC | DOWN | 0.57 | open |  |
| 12-28 19:50 | +10 stop | DOGE | DOWN | 0.62 | 0.46 | -2.00 |
| 12-28 19:50 | +15 | DOGE | DOWN | 0.62 | open |  |
| 12-28 19:50 | +10 | DOGE | DOWN | 0.62 | 0.75 | 0.94 |
| 12-28 19:50 | +5 | DOGE | DOWN | 0.62 | 0.75 | 0.94 |
| 12-28 19:50 | +10 stop | SOL | DOWN | 0.54 | 0.38 | -1.95 |
| 12-28 19:50 | +15 | SOL | DOWN | 0.54 | open |  |
| 12-28 19:50 | +10 | SOL | DOWN | 0.54 | open |  |
| 12-28 19:50 | +5 | SOL | DOWN | 0.54 | open |  |
| 12-28 19:50 | +10 stop | XRP | UP | 0.67 | 0.77 | 0.71 |
| 12-28 19:49 | +10 stop | HYPE | UP | 0.57 | 0.68 | 0.76 |
| 12-28 19:49 | +10 stop | NEAR | UP | 0.52 | 0.64 | 0.85 |
| 12-28 19:49 | +10 stop | ZEC | UP | 0.61 | 0.74 | 0.99 |
| 12-28 19:48 | +10 stop | XRP | DOWN | 0.67 | 0.51 | -1.96 |
| 12-28 19:48 | +10 | XRP | DOWN | 0.67 | open |  |
| 12-28 19:48 | +5 | XRP | DOWN | 0.67 | open |  |
| 12-28 19:48 | +5 | ZEC | DOWN | 0.60 | open |  |
| 12-28 19:47 | +10 stop | ZEC | DOWN | 0.60 | 0.42 | -2.15 |
| 12-28 19:47 | +15 | ZEC | DOWN | 0.60 | open |  |
| 12-28 19:47 | +10 | ZEC | DOWN | 0.60 | open |  |
| 12-28 19:47 | +5 | ZEC | DOWN | 0.60 | 0.67 | 0.37 |
| 12-28 19:46 | +10 stop | NEAR | DOWN | 0.69 | 0.52 | -2.03 |
| 12-28 19:46 | +20 | NEAR | DOWN | 0.69 | open |  |

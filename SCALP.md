# Range-Scalp Bot

*Updated Sun Dec 27 04:38 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 102598 | 89537 | 13061 (269) | 2 | $-27331.30 | -4.2% |
| **+10¢** | 75848 | 60536 | 15312 (328) | 5 | $-26108.59 | -5.5% |
| **+15¢** | 63440 | 46989 | 16451 (411) | 3 | $-23332.13 | -5.9% |
| **+20¢** | 56438 | 39121 | 17317 (510) | 4 | $-21046.02 | -6.0% |
| **+10¢ (15¢ stop)** | 123476 | 123110 | 366 (219) | 4 | $-43914.06 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-27 04:37 | +10 stop | HYPE | DOWN | 0.62 | 0.75 | 0.99 |
| 12-27 04:37 | +10 | HYPE | DOWN | 0.62 | 0.75 | 0.99 |
| 12-27 04:37 | +5 | ETH | DOWN | 0.68 | open |  |
| 12-27 04:36 | +10 stop | SOL | DOWN | 0.70 | open |  |
| 12-27 04:36 | +10 | SOL | DOWN | 0.71 | open |  |
| 12-27 04:36 | +10 stop | XRP | DOWN | 0.69 | open |  |
| 12-27 04:36 | +5 | XRP | DOWN | 0.69 | 0.74 | 0.21 |
| 12-27 04:35 | +10 stop | ETH | DOWN | 0.69 | open |  |
| 12-27 04:35 | +10 | ETH | DOWN | 0.69 | open |  |
| 12-27 04:35 | +5 | ETH | DOWN | 0.69 | 0.76 | 0.42 |
| 12-27 04:35 | +5 | NEAR | DOWN | 0.68 | 0.78 | 0.76 |
| 12-27 04:34 | +10 stop | ZEC | UP | 0.70 | 0.52 | -2.13 |
| 12-27 04:34 | +10 stop | DOGE | DOWN | 0.70 | open |  |
| 12-27 04:34 | +10 | DOGE | DOWN | 0.70 | open |  |
| 12-27 04:34 | +15 | XRP | DOWN | 0.66 | open |  |
| 12-27 04:34 | +5 | XRP | DOWN | 0.65 | 0.72 | 0.39 |
| 12-27 04:33 | +10 stop | NEAR | DOWN | 0.65 | 0.78 | 1.01 |
| 12-27 04:33 | +10 | NEAR | DOWN | 0.65 | 0.78 | 1.01 |
| 12-27 04:33 | +5 | NEAR | DOWN | 0.65 | 0.71 | 0.29 |
| 12-27 04:33 | +5 | DOGE | DOWN | 0.71 | 0.77 | 0.32 |
| 12-27 04:33 | +5 | HYPE | DOWN | 0.62 | 0.67 | 0.17 |
| 12-27 04:33 | +5 | SOL | DOWN | 0.64 | 0.69 | 0.18 |
| 12-27 04:32 | +10 stop | XRP | DOWN | 0.70 | 0.50 | -2.33 |
| 12-27 04:32 | +5 | ETH | DOWN | 0.71 | 0.76 | 0.22 |
| 12-27 04:32 | +10 stop | ZEC | DOWN | 0.64 | 0.47 | -2.05 |
| 12-27 04:32 | +10 | ZEC | DOWN | 0.64 | open |  |
| 12-27 04:32 | +5 | ZEC | DOWN | 0.64 | open |  |
| 12-27 04:32 | +10 | XRP | DOWN | 0.68 | open |  |
| 12-27 04:32 | +10 stop | HYPE | DOWN | 0.55 | 0.65 | 0.66 |
| 12-27 04:32 | +20 | HYPE | DOWN | 0.55 | 0.75 | 1.68 |
| 12-27 04:32 | +15 | HYPE | DOWN | 0.55 | 0.75 | 1.68 |
| 12-27 04:32 | +10 | HYPE | DOWN | 0.55 | 0.65 | 0.66 |
| 12-27 04:32 | +5 | HYPE | DOWN | 0.55 | 0.60 | 0.15 |
| 12-27 04:31 | +5 | XRP | DOWN | 0.67 | 0.72 | 0.19 |
| 12-27 04:31 | +10 stop | BNB | DOWN | 0.67 | 0.79 | 0.92 |
| 12-27 04:31 | +20 | BNB | DOWN | 0.67 | 0.90 | 2.07 |
| 12-27 04:31 | +15 | BNB | DOWN | 0.67 | 0.83 | 1.30 |
| 12-27 04:31 | +10 | BNB | DOWN | 0.67 | 0.79 | 0.92 |
| 12-27 04:31 | +5 | BNB | DOWN | 0.67 | 0.75 | 0.50 |
| 12-27 04:30 | +10 stop | BTC | DOWN | 0.67 | 0.77 | 0.71 |

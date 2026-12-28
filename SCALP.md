# Range-Scalp Bot

*Updated Mon Dec 28 12:58 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 104828 | 91484 | 13344 (271) | 1 | $-27982.85 | -4.2% |
| **+10¢** | 77480 | 61839 | 15641 (331) | 1 | $-26722.53 | -5.5% |
| **+15¢** | 64798 | 47988 | 16810 (415) | 3 | $-23907.24 | -5.9% |
| **+20¢** | 57670 | 39983 | 17687 (515) | 5 | $-21507.07 | -6.0% |
| **+10¢ (15¢ stop)** | 126108 | 125741 | 367 (219) | 0 | $-44584.90 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-28 12:56 | +10 stop | ETH | DOWN | 0.66 | 0.80 | 1.12 |
| 12-28 12:56 | +10 stop | SOL | DOWN | 0.71 | 0.81 | 0.74 |
| 12-28 12:56 | +10 stop | ZEC | UP | 0.59 | 0.69 | 0.68 |
| 12-28 12:56 | +5 | BTC | DOWN | 0.66 | 0.85 | 1.65 |
| 12-28 12:56 | +10 stop | NEAR | DOWN | 0.63 | 0.77 | 1.10 |
| 12-28 12:55 | +5 | BTC | DOWN | 0.55 | 0.64 | 0.55 |
| 12-28 12:54 | +10 stop | ETH | UP | 0.64 | 0.40 | -2.74 |
| 12-28 12:54 | +10 stop | XRP | DOWN | 0.60 | 0.84 | 2.13 |
| 12-28 12:53 | +10 stop | BNB | DOWN | 0.63 | 0.74 | 0.79 |
| 12-28 12:53 | +10 stop | SOL | UP | 0.61 | 0.43 | -2.15 |
| 12-28 12:52 | +10 stop | NEAR | UP | 0.53 | 0.37 | -1.95 |
| 12-28 12:52 | +10 stop | XRP | UP | 0.53 | 0.38 | -1.85 |
| 12-28 12:52 | +10 stop | SOL | UP | 0.58 | 0.70 | 0.87 |
| 12-28 12:52 | +10 stop | HYPE | DOWN | 0.57 | 0.77 | 1.69 |
| 12-28 12:52 | +10 stop | ZEC | UP | 0.70 | 0.80 | 0.73 |
| 12-28 12:51 | +10 stop | ETH | UP | 0.53 | 0.64 | 0.75 |
| 12-28 12:51 | +10 stop | BTC | DOWN | 0.59 | 0.85 | 2.34 |
| 12-28 12:51 | +10 stop | BNB | DOWN | 0.67 | 0.49 | -2.14 |
| 12-28 12:51 | +20 | BNB | DOWN | 0.67 | 0.90 | 2.08 |
| 12-28 12:51 | +15 | BNB | DOWN | 0.67 | 0.90 | 2.08 |
| 12-28 12:51 | +10 | BNB | DOWN | 0.67 | 0.77 | 0.71 |
| 12-28 12:51 | +5 | BNB | DOWN | 0.67 | 0.74 | 0.40 |
| 12-28 12:51 | +10 stop | ETH | DOWN | 0.62 | 0.44 | -2.15 |
| 12-28 12:51 | +20 | ETH | DOWN | 0.62 | open |  |
| 12-28 12:51 | +15 | ETH | DOWN | 0.62 | 0.80 | 1.51 |
| 12-28 12:51 | +10 | ETH | DOWN | 0.62 | 0.72 | 0.68 |
| 12-28 12:51 | +5 | ETH | DOWN | 0.62 | 0.70 | 0.48 |
| 12-28 12:51 | +5 | HYPE | DOWN | 0.63 | 0.77 | 1.10 |
| 12-28 12:51 | +5 | BTC | DOWN | 0.57 | 0.62 | 0.15 |
| 12-28 12:50 | +5 | BTC | DOWN | 0.62 | 0.67 | 0.17 |
| 12-28 12:50 | +10 stop | ZEC | UP | 0.66 | 0.77 | 0.81 |
| 12-28 12:49 | +5 | SOL | DOWN | 0.69 | 0.81 | 0.94 |
| 12-28 12:49 | +10 stop | XRP | DOWN | 0.70 | 0.54 | -1.93 |
| 12-28 12:49 | +20 | XRP | DOWN | 0.70 | 0.91 | 1.85 |
| 12-28 12:49 | +15 | XRP | DOWN | 0.70 | 0.86 | 1.36 |
| 12-28 12:49 | +10 | XRP | DOWN | 0.70 | 0.84 | 1.15 |
| 12-28 12:49 | +5 | XRP | DOWN | 0.70 | 0.84 | 1.15 |
| 12-28 12:48 | +10 stop | NEAR | DOWN | 0.63 | 0.48 | -1.85 |
| 12-28 12:48 | +10 stop | ZEC | UP | 0.63 | 0.47 | -1.95 |
| 12-28 12:48 | +10 stop | DOGE | UP | 0.65 | 0.79 | 1.12 |

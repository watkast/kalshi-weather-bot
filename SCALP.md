# Range-Scalp Bot

*Updated Fri Jan 01 10:59 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 109464 | 95490 | 13974 (291) | 3 | $-29425.04 | -4.3% |
| **+10¢** | 80921 | 64542 | 16379 (362) | 3 | $-28052.47 | -5.5% |
| **+15¢** | 67646 | 50036 | 17610 (457) | 3 | $-25224.43 | -5.9% |
| **+20¢** | 60191 | 41682 | 18509 (560) | 3 | $-22600.89 | -6.0% |
| **+10¢ (15¢ stop)** | 131613 | 131217 | 396 (239) | 0 | $-46464.12 | -5.6% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 01-01 10:55 | +10 stop | BNB | UP | 0.62 | 0.83 | 1.83 |
| 01-01 10:55 | +5 | SOL | UP | 0.70 | 0.76 | 0.32 |
| 01-01 10:55 | +10 stop | DOGE | UP | 0.68 | 0.81 | 1.03 |
| 01-01 10:55 | +5 | BTC | UP | 0.60 | 0.72 | 0.88 |
| 01-01 10:54 | +5 | SOL | DOWN | 0.53 | 0.59 | 0.25 |
| 01-01 10:54 | +10 stop | ZEC | DOWN | 0.60 | 0.33 | -3.03 |
| 01-01 10:54 | +10 stop | ZEC | UP | 0.42 | 0.58 | 1.24 |
| 01-01 10:53 | +10 stop | HYPE | UP | 0.69 | 0.81 | 0.94 |
| 01-01 10:53 | +10 stop | BNB | DOWN | 0.64 | 0.38 | -2.94 |
| 01-01 10:53 | +10 stop | BNB | DOWN | 0.47 | 0.59 | 0.85 |
| 01-01 10:52 | +10 stop | ZEC | DOWN | 0.63 | 0.45 | -2.15 |
| 01-01 10:52 | +5 | BTC | UP | 0.52 | 0.58 | 0.24 |
| 01-01 10:51 | +10 stop | HYPE | UP | 0.57 | 0.68 | 0.77 |
| 01-01 10:51 | +5 | BTC | UP | 0.58 | 0.63 | 0.15 |
| 01-01 10:51 | +10 stop | XRP | UP | 0.66 | 0.76 | 0.71 |
| 01-01 10:51 | +10 stop | ETH | UP | 0.66 | 0.79 | 1.02 |
| 01-01 10:51 | +10 stop | ZEC | DOWN | 0.53 | 0.66 | 0.97 |
| 01-01 10:50 | +10 stop | BNB | DOWN | 0.60 | 0.45 | -1.85 |
| 01-01 10:50 | +15 | BNB | DOWN | 0.60 | open |  |
| 01-01 10:50 | +10 | BNB | DOWN | 0.60 | open |  |
| 01-01 10:50 | +10 stop | HYPE | DOWN | 0.59 | 0.41 | -2.14 |
| 01-01 10:50 | +10 | HYPE | DOWN | 0.59 | open |  |
| 01-01 10:50 | +10 stop | XRP | DOWN | 0.46 | 0.60 | 1.05 |
| 01-01 10:49 | +10 stop | BTC | UP | 0.55 | 0.72 | 1.37 |
| 01-01 10:49 | +20 | BTC | UP | 0.55 | 0.78 | 1.99 |
| 01-01 10:49 | +15 | BTC | UP | 0.55 | 0.72 | 1.37 |
| 01-01 10:49 | +10 | BTC | UP | 0.55 | 0.72 | 1.37 |
| 01-01 10:49 | +5 | BTC | UP | 0.55 | 0.61 | 0.25 |
| 01-01 10:48 | +10 stop | ETH | DOWN | 0.45 | 0.55 | 0.64 |
| 01-01 10:48 | +10 stop | ZEC | DOWN | 0.69 | 0.52 | -2.01 |
| 01-01 10:48 | +5 | XRP | UP | 0.61 | 0.67 | 0.27 |
| 01-01 10:47 | +10 stop | BNB | DOWN | 0.54 | 0.65 | 0.76 |
| 01-01 10:47 | +10 | BNB | DOWN | 0.54 | 0.65 | 0.76 |
| 01-01 10:47 | +5 | BNB | DOWN | 0.63 | open |  |
| 01-01 10:47 | +10 stop | ETH | DOWN | 0.68 | 0.49 | -2.24 |
| 01-01 10:47 | +20 | ETH | DOWN | 0.68 | open |  |
| 01-01 10:47 | +15 | ETH | DOWN | 0.68 | open |  |
| 01-01 10:47 | +10 | ETH | DOWN | 0.68 | open |  |
| 01-01 10:47 | +5 | ETH | DOWN | 0.68 | open |  |
| 01-01 10:46 | +10 stop | SOL | UP | 0.54 | 0.69 | 1.17 |

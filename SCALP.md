# Range-Scalp Bot

*Updated Thu Dec 03 02:01 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 77935 | 67964 | 9971 (173) | 0 | $-21257.17 | -4.3% |
| **+10¢** | 57986 | 46322 | 11664 (220) | 0 | $-20036.81 | -5.5% |
| **+15¢** | 48564 | 36005 | 12559 (280) | 0 | $-18062.45 | -5.9% |
| **+20¢** | 43211 | 29996 | 13215 (350) | 0 | $-16397.66 | -6.0% |
| **+10¢ (15¢ stop)** | 94897 | 94668 | 229 (138) | 0 | $-35288.99 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-03 01:59 | +10 stop | ZEC | UP | 0.39 | 0.57 | 1.45 |
| 12-03 01:58 | +10 stop | XRP | UP | 0.55 | 0.77 | 1.89 |
| 12-03 01:58 | +5 | XRP | UP | 0.64 | 0.77 | 1.00 |
| 12-03 01:58 | +10 stop | ZEC | DOWN | 0.62 | 0.45 | -2.05 |
| 12-03 01:58 | +20 | ZEC | DOWN | 0.62 | 0.94 | 2.99 |
| 12-03 01:58 | +15 | ZEC | DOWN | 0.62 | 0.94 | 2.99 |
| 12-03 01:58 | +10 | ZEC | DOWN | 0.62 | 0.94 | 2.99 |
| 12-03 01:58 | +5 | ZEC | DOWN | 0.62 | 0.94 | 2.99 |
| 12-03 01:57 | +10 stop | XRP | DOWN | 0.60 | 0.34 | -2.93 |
| 12-03 01:57 | +20 | XRP | DOWN | 0.60 | yes | -6.17 |
| 12-03 01:57 | +15 | XRP | DOWN | 0.59 | yes | -6.07 |
| 12-03 01:57 | +5 | XRP | DOWN | 0.59 | 0.64 | 0.16 |
| 12-03 01:56 | +10 stop | BTC | UP | 0.61 | 0.87 | 2.35 |
| 12-03 01:56 | +10 | BTC | UP | 0.61 | 0.87 | 2.35 |
| 12-03 01:56 | +5 | BTC | UP | 0.61 | 0.87 | 2.35 |
| 12-03 01:56 | +10 stop | SOL | DOWN | 0.65 | 0.78 | 1.01 |
| 12-03 01:56 | +10 | ETH | UP | 0.59 | 0.74 | 1.19 |
| 12-03 01:55 | +10 stop | ETH | UP | 0.67 | 0.82 | 1.26 |
| 12-03 01:54 | +5 | ETH | DOWN | 0.67 | yes | -6.86 |
| 12-03 01:54 | +10 stop | BNB | UP | 0.62 | 0.76 | 1.10 |
| 12-03 01:53 | +10 stop | BTC | UP | 0.66 | 0.77 | 0.81 |
| 12-03 01:52 | +10 stop | DOGE | UP | 0.55 | 0.75 | 1.68 |
| 12-03 01:52 | +10 stop | XRP | DOWN | 0.66 | 0.42 | -2.74 |
| 12-03 01:52 | +10 | XRP | DOWN | 0.66 | yes | -6.76 |
| 12-03 01:52 | +5 | XRP | DOWN | 0.66 | 0.73 | 0.40 |
| 12-03 01:52 | +10 stop | ETH | DOWN | 0.64 | 0.46 | -2.15 |
| 12-03 01:52 | +5 | ETH | DOWN | 0.64 | 0.72 | 0.48 |
| 12-03 01:52 | +10 stop | NEAR | DOWN | 0.52 | 0.64 | 0.86 |
| 12-03 01:52 | +5 | NEAR | DOWN | 0.46 | 0.58 | 0.84 |
| 12-03 01:52 | +10 stop | BTC | DOWN | 0.56 | 0.41 | -1.85 |
| 12-03 01:51 | +10 | NEAR | UP | 0.55 | no | -5.68 |
| 12-03 01:51 | +5 | NEAR | UP | 0.55 | 0.63 | 0.45 |
| 12-03 01:51 | +10 stop | NEAR | UP | 0.61 | 0.41 | -2.34 |
| 12-03 01:51 | +10 stop | ETH | DOWN | 0.56 | 0.67 | 0.76 |
| 12-03 01:51 | +10 stop | BTC | DOWN | 0.45 | 0.55 | 0.64 |
| 12-03 01:51 | +10 stop | BNB | DOWN | 0.50 | 0.62 | 0.85 |
| 12-03 01:50 | +10 stop | SOL | DOWN | 0.65 | 0.80 | 1.21 |
| 12-03 01:50 | +10 stop | ZEC | DOWN | 0.62 | 0.73 | 0.79 |
| 12-03 01:50 | +10 stop | XRP | DOWN | 0.61 | 0.74 | 0.99 |
| 12-03 01:50 | +10 | XRP | DOWN | 0.61 | 0.74 | 0.99 |

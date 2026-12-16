# Range-Scalp Bot

*Updated Wed Dec 16 08:58 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 87244 | 76085 | 11159 (219) | 1 | $-23629.79 | -4.3% |
| **+10¢** | 64764 | 51719 | 13045 (273) | 2 | $-22206.57 | -5.5% |
| **+15¢** | 54202 | 40156 | 14046 (347) | 2 | $-20057.90 | -5.9% |
| **+20¢** | 48241 | 33468 | 14773 (427) | 2 | $-18088.15 | -6.0% |
| **+10¢ (15¢ stop)** | 105694 | 105402 | 292 (177) | 0 | $-38632.26 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-16 08:56 | +5 | BNB | DOWN | 0.71 | 0.87 | 1.37 |
| 12-16 08:54 | +10 stop | BNB | DOWN | 0.70 | 0.87 | 1.48 |
| 12-16 08:53 | +10 stop | BNB | UP | 0.66 | 0.48 | -2.14 |
| 12-16 08:52 | +10 stop | ZEC | DOWN | 0.64 | 0.81 | 1.42 |
| 12-16 08:51 | +10 stop | ETH | UP | 0.54 | 0.38 | -1.95 |
| 12-16 08:51 | +10 | ETH | UP | 0.54 | open |  |
| 12-16 08:51 | +10 stop | ZEC | DOWN | 0.53 | 0.69 | 1.27 |
| 12-16 08:51 | +10 stop | XRP | DOWN | 0.60 | 0.72 | 0.88 |
| 12-16 08:51 | +10 | XRP | DOWN | 0.60 | 0.72 | 0.88 |
| 12-16 08:51 | +5 | XRP | DOWN | 0.60 | 0.65 | 0.17 |
| 12-16 08:51 | +10 | BTC | DOWN | 0.60 | 0.71 | 0.78 |
| 12-16 08:51 | +10 stop | BTC | DOWN | 0.66 | 0.78 | 0.91 |
| 12-16 08:50 | +10 stop | NEAR | DOWN | 0.65 | 0.79 | 1.08 |
| 12-16 08:50 | +5 | BTC | DOWN | 0.66 | 0.71 | 0.19 |
| 12-16 08:50 | +10 stop | ETH | DOWN | 0.59 | 0.40 | -2.24 |
| 12-16 08:49 | +10 stop | BNB | UP | 0.62 | 0.72 | 0.68 |
| 12-16 08:49 | +10 stop | BTC | DOWN | 0.54 | 0.64 | 0.65 |
| 12-16 08:49 | +20 | BTC | DOWN | 0.54 | 0.78 | 2.09 |
| 12-16 08:49 | +15 | BTC | DOWN | 0.55 | 0.71 | 1.27 |
| 12-16 08:49 | +10 | BTC | DOWN | 0.55 | 0.65 | 0.66 |
| 12-16 08:49 | +5 | BTC | DOWN | 0.55 | 0.61 | 0.25 |
| 12-16 08:49 | +10 stop | DOGE | DOWN | 0.66 | 0.81 | 1.23 |
| 12-16 08:49 | +15 | DOGE | DOWN | 0.66 | 0.81 | 1.23 |
| 12-16 08:49 | +10 | DOGE | DOWN | 0.66 | 0.81 | 1.23 |
| 12-16 08:49 | +5 | DOGE | DOWN | 0.66 | 0.81 | 1.23 |
| 12-16 08:48 | +10 stop | NEAR | UP | 0.58 | 0.35 | -2.64 |
| 12-16 08:48 | +10 | NEAR | UP | 0.58 | open |  |
| 12-16 08:48 | +5 | NEAR | UP | 0.58 | open |  |
| 12-16 08:48 | +10 stop | ETH | DOWN | 0.65 | 0.50 | -1.84 |
| 12-16 08:48 | +5 | ETH | DOWN | 0.65 | 0.72 | 0.39 |
| 12-16 08:47 | +10 stop | BNB | DOWN | 0.67 | 0.50 | -2.04 |
| 12-16 08:47 | +20 | BNB | DOWN | 0.67 | 0.87 | 1.76 |
| 12-16 08:47 | +15 | BNB | DOWN | 0.66 | 0.87 | 1.85 |
| 12-16 08:47 | +10 | BNB | DOWN | 0.66 | 0.87 | 1.85 |
| 12-16 08:47 | +5 | BNB | DOWN | 0.66 | 0.72 | 0.28 |
| 12-16 08:47 | +10 stop | XRP | DOWN | 0.62 | 0.73 | 0.79 |
| 12-16 08:47 | +20 | XRP | DOWN | 0.62 | 0.82 | 1.72 |
| 12-16 08:47 | +15 | XRP | DOWN | 0.62 | 0.79 | 1.41 |
| 12-16 08:47 | +10 | XRP | DOWN | 0.62 | 0.73 | 0.79 |
| 12-16 08:47 | +5 | XRP | DOWN | 0.62 | 0.67 | 0.17 |

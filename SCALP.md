# Range-Scalp Bot

*Updated Thu Dec 17 15:45 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 88478 | 77158 | 11320 (229) | 0 | $-23908.08 | -4.3% |
| **+10¢** | 65658 | 52431 | 13227 (284) | 0 | $-22434.11 | -5.4% |
| **+15¢** | 54960 | 40722 | 14238 (361) | 0 | $-20189.66 | -5.9% |
| **+20¢** | 48914 | 33941 | 14973 (442) | 0 | $-18177.76 | -5.9% |
| **+10¢ (15¢ stop)** | 107113 | 106809 | 304 (185) | 0 | $-38966.24 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-17 15:43 | +5 | ZEC | DOWN | 0.58 | 0.63 | 0.17 |
| 12-17 15:42 | +10 stop | ZEC | DOWN | 0.68 | 0.38 | -3.33 |
| 12-17 15:42 | +5 | ZEC | DOWN | 0.56 | 0.67 | 0.76 |
| 12-17 15:41 | +5 | ZEC | UP | 0.54 | 0.64 | 0.65 |
| 12-17 15:40 | +10 stop | ZEC | UP | 0.60 | 0.42 | -2.15 |
| 12-17 15:39 | +10 stop | BTC | DOWN | 0.33 | 0.54 | 1.76 |
| 12-17 15:39 | +5 | BTC | DOWN | 0.31 | 0.54 | 1.97 |
| 12-17 15:39 | +10 stop | DOGE | DOWN | 0.52 | 0.65 | 0.96 |
| 12-17 15:39 | +10 stop | XRP | DOWN | 0.60 | 0.25 | -3.81 |
| 12-17 15:38 | +10 stop | BNB | DOWN | 0.69 | 0.49 | -2.33 |
| 12-17 15:37 | +10 stop | NEAR | DOWN | 0.46 | 0.27 | -2.22 |
| 12-17 15:37 | +10 stop | XRP | DOWN | 0.61 | 0.44 | -2.05 |
| 12-17 15:37 | +10 stop | HYPE | UP | 0.62 | 0.76 | 1.10 |
| 12-17 15:37 | +10 | HYPE | UP | 0.63 | 0.76 | 1.00 |
| 12-17 15:37 | +5 | HYPE | UP | 0.63 | 0.70 | 0.38 |
| 12-17 15:36 | +5 | SOL | DOWN | 0.70 | 0.82 | 0.94 |
| 12-17 15:36 | +10 stop | DOGE | DOWN | 0.67 | 0.77 | 0.71 |
| 12-17 15:36 | +10 stop | ZEC | DOWN | 0.52 | 0.66 | 1.06 |
| 12-17 15:36 | +5 | NEAR | UP | 0.65 | 0.72 | 0.41 |
| 12-17 15:36 | +10 stop | BNB | UP | 0.54 | 0.33 | -2.44 |
| 12-17 15:35 | +10 stop | ZEC | DOWN | 0.46 | 0.56 | 0.64 |
| 12-17 15:35 | +10 stop | ETH | DOWN | 0.54 | 0.65 | 0.76 |
| 12-17 15:35 | +5 | SOL | DOWN | 0.59 | 0.64 | 0.16 |
| 12-17 15:35 | +10 stop | BTC | DOWN | 0.60 | 0.73 | 0.99 |
| 12-17 15:34 | +10 stop | ETH | DOWN | 0.49 | 0.59 | 0.65 |
| 12-17 15:34 | +5 | BTC | DOWN | 0.60 | 0.73 | 0.99 |
| 12-17 15:33 | +5 | HYPE | UP | 0.71 | 0.80 | 0.63 |
| 12-17 15:33 | +5 | ZEC | UP | 0.62 | 0.68 | 0.27 |
| 12-17 15:33 | +10 stop | ETH | UP | 0.58 | 0.42 | -1.96 |
| 12-17 15:33 | +5 | SOL | DOWN | 0.54 | 0.62 | 0.45 |
| 12-17 15:33 | +10 stop | BTC | DOWN | 0.51 | 0.63 | 0.85 |
| 12-17 15:32 | +10 stop | SOL | DOWN | 0.57 | 0.69 | 0.87 |
| 12-17 15:32 | +20 | SOL | DOWN | 0.57 | 0.82 | 2.21 |
| 12-17 15:32 | +15 | SOL | DOWN | 0.57 | 0.73 | 1.28 |
| 12-17 15:32 | +10 | SOL | DOWN | 0.57 | 0.69 | 0.87 |
| 12-17 15:32 | +5 | SOL | DOWN | 0.57 | 0.62 | 0.15 |
| 12-17 15:32 | +10 | XRP | UP | 0.54 | 0.74 | 1.69 |
| 12-17 15:32 | +5 | BTC | UP | 0.48 | 0.53 | 0.14 |
| 12-17 15:31 | +5 | XRP | UP | 0.61 | 0.74 | 1.00 |
| 12-17 15:31 | +10 stop | NEAR | UP | 0.67 | 0.52 | -1.84 |

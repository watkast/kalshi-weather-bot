# Range-Scalp Bot

*Updated Thu Dec 17 21:00 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 88868 | 77497 | 11371 (229) | 0 | $-24026.79 | -4.3% |
| **+10¢** | 65934 | 52640 | 13294 (285) | 0 | $-22596.20 | -5.5% |
| **+15¢** | 55195 | 40893 | 14302 (362) | 0 | $-20288.42 | -5.9% |
| **+20¢** | 49120 | 34082 | 15038 (443) | 0 | $-18258.63 | -5.9% |
| **+10¢ (15¢ stop)** | 107597 | 107293 | 304 (185) | 0 | $-39172.20 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-17 20:58 | +10 stop | ETH | UP | 0.39 | 0.63 | 2.06 |
| 12-17 20:58 | +20 | ETH | UP | 0.40 | 0.63 | 2.01 |
| 12-17 20:58 | +15 | ETH | UP | 0.41 | 0.63 | 1.86 |
| 12-17 20:58 | +10 | ETH | UP | 0.41 | 0.63 | 1.86 |
| 12-17 20:57 | +10 stop | XRP | DOWN | 0.67 | 0.47 | -2.34 |
| 12-17 20:57 | +10 stop | SOL | DOWN | 0.64 | 0.35 | -3.23 |
| 12-17 20:57 | +15 | SOL | DOWN | 0.64 | yes | -6.57 |
| 12-17 20:57 | +10 | SOL | DOWN | 0.64 | yes | -6.57 |
| 12-17 20:57 | +10 stop | BTC | DOWN | 0.70 | 0.82 | 0.94 |
| 12-17 20:57 | +20 | BTC | DOWN | 0.66 | 0.92 | 2.43 |
| 12-17 20:57 | +15 | BTC | DOWN | 0.65 | 0.82 | 1.43 |
| 12-17 20:57 | +10 | BTC | DOWN | 0.64 | 0.82 | 1.52 |
| 12-17 20:56 | +10 stop | XRP | UP | 0.35 | 0.67 | 2.88 |
| 12-17 20:56 | +10 stop | BNB | UP | 0.62 | 0.46 | -1.95 |
| 12-17 20:56 | +5 | SOL | UP | 0.55 | 0.64 | 0.55 |
| 12-17 20:55 | +10 stop | SOL | DOWN | 0.51 | 0.61 | 0.65 |
| 12-17 20:55 | +10 | SOL | DOWN | 0.51 | 0.61 | 0.65 |
| 12-17 20:55 | +5 | SOL | DOWN | 0.51 | 0.57 | 0.24 |
| 12-17 20:54 | +10 stop | BNB | DOWN | 0.66 | 0.47 | -2.24 |
| 12-17 20:54 | +5 | BNB | DOWN | 0.66 | yes | -6.76 |
| 12-17 20:54 | +10 stop | SOL | UP | 0.42 | 0.56 | 1.04 |
| 12-17 20:54 | +15 | SOL | UP | 0.42 | 0.57 | 1.14 |
| 12-17 20:54 | +10 | SOL | UP | 0.41 | 0.56 | 1.15 |
| 12-17 20:54 | +5 | SOL | UP | 0.41 | 0.56 | 1.15 |
| 12-17 20:53 | +10 stop | SOL | UP | 0.57 | 0.70 | 0.97 |
| 12-17 20:53 | +10 stop | BTC | DOWN | 0.62 | 0.80 | 1.51 |
| 12-17 20:53 | +10 | BTC | DOWN | 0.62 | 0.80 | 1.51 |
| 12-17 20:53 | +10 stop | ETH | UP | 0.55 | 0.21 | -3.70 |
| 12-17 20:53 | +5 | ETH | UP | 0.56 | 0.63 | 0.35 |
| 12-17 20:52 | +10 stop | BTC | DOWN | 0.55 | 0.66 | 0.76 |
| 12-17 20:52 | +20 | BTC | DOWN | 0.56 | 0.80 | 2.10 |
| 12-17 20:52 | +15 | BTC | DOWN | 0.55 | 0.80 | 2.20 |
| 12-17 20:52 | +10 | BTC | DOWN | 0.55 | 0.66 | 0.76 |
| 12-17 20:51 | +10 stop | ETH | DOWN | 0.61 | 0.42 | -2.25 |
| 12-17 20:51 | +15 | ETH | DOWN | 0.61 | 0.78 | 1.40 |
| 12-17 20:51 | +10 | ETH | DOWN | 0.61 | 0.78 | 1.40 |
| 12-17 20:51 | +5 | ETH | DOWN | 0.61 | 0.67 | 0.27 |
| 12-17 20:51 | +15 | HYPE | UP | 0.66 | 0.84 | 1.54 |
| 12-17 20:51 | +10 | HYPE | UP | 0.66 | 0.78 | 0.91 |
| 12-17 20:50 | +10 stop | ZEC | DOWN | 0.66 | 0.48 | -2.14 |

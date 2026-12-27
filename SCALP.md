# Range-Scalp Bot

*Updated Sun Dec 27 07:01 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 102789 | 89712 | 13077 (269) | 0 | $-27337.10 | -4.2% |
| **+10¢** | 75981 | 60646 | 15335 (328) | 0 | $-26129.05 | -5.5% |
| **+15¢** | 63550 | 47076 | 16474 (411) | 0 | $-23327.26 | -5.9% |
| **+20¢** | 56538 | 39196 | 17342 (511) | 0 | $-21027.03 | -5.9% |
| **+10¢ (15¢ stop)** | 123695 | 123329 | 366 (219) | 0 | $-43991.71 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-27 06:57 | +10 stop | BNB | UP | 0.71 | 0.87 | 1.37 |
| 12-27 06:57 | +10 stop | XRP | UP | 0.62 | 0.72 | 0.68 |
| 12-27 06:57 | +10 | BNB | UP | 0.70 | 0.87 | 1.47 |
| 12-27 06:57 | +5 | BNB | UP | 0.70 | 0.79 | 0.63 |
| 12-27 06:57 | +10 stop | SOL | DOWN | 0.67 | 0.85 | 1.55 |
| 12-27 06:57 | +10 | ETH | UP | 0.69 | 0.81 | 0.94 |
| 12-27 06:57 | +5 | ETH | UP | 0.70 | 0.77 | 0.42 |
| 12-27 06:57 | +5 | HYPE | DOWN | 0.61 | 0.81 | 1.72 |
| 12-27 06:57 | +10 stop | XRP | DOWN | 0.58 | 0.35 | -2.64 |
| 12-27 06:56 | +10 stop | HYPE | DOWN | 0.52 | 0.64 | 0.85 |
| 12-27 06:56 | +5 | HYPE | DOWN | 0.51 | 0.60 | 0.55 |
| 12-27 06:55 | +10 stop | BNB | DOWN | 0.61 | 0.71 | 0.68 |
| 12-27 06:55 | +10 | BNB | DOWN | 0.61 | 0.71 | 0.68 |
| 12-27 06:55 | +5 | BNB | DOWN | 0.61 | 0.71 | 0.68 |
| 12-27 06:55 | +10 stop | XRP | DOWN | 0.58 | 0.72 | 1.07 |
| 12-27 06:55 | +10 stop | ETH | UP | 0.64 | 0.74 | 0.69 |
| 12-27 06:55 | +15 | ETH | UP | 0.63 | 0.81 | 1.52 |
| 12-27 06:55 | +10 | ETH | UP | 0.63 | 0.73 | 0.69 |
| 12-27 06:55 | +5 | ETH | UP | 0.65 | 0.70 | 0.19 |
| 12-27 06:55 | +10 stop | SOL | DOWN | 0.71 | 0.82 | 0.84 |
| 12-27 06:54 | +5 | XRP | UP | 0.64 | 0.69 | 0.18 |
| 12-27 06:54 | +10 stop | BTC | DOWN | 0.69 | 0.82 | 1.04 |
| 12-27 06:54 | +5 | BTC | DOWN | 0.69 | 0.78 | 0.62 |
| 12-27 06:53 | +10 stop | BNB | DOWN | 0.53 | 0.63 | 0.65 |
| 12-27 06:53 | +10 | BNB | DOWN | 0.53 | 0.63 | 0.65 |
| 12-27 06:53 | +10 stop | XRP | UP | 0.66 | 0.51 | -1.84 |
| 12-27 06:52 | +10 stop | SOL | UP | 0.60 | 0.45 | -1.85 |
| 12-27 06:52 | +5 | SOL | UP | 0.62 | 0.98 | 3.46 |
| 12-27 06:52 | +5 | HYPE | DOWN | 0.59 | 0.67 | 0.47 |
| 12-27 06:52 | +10 stop | BNB | DOWN | 0.63 | 0.46 | -2.05 |
| 12-27 06:52 | +5 | BNB | DOWN | 0.62 | 0.67 | 0.17 |
| 12-27 06:52 | +5 | HYPE | UP | 0.42 | 0.54 | 0.84 |
| 12-27 06:51 | +10 stop | NEAR | DOWN | 0.58 | 0.42 | -1.96 |
| 12-27 06:51 | +10 stop | ETH | UP | 0.64 | 0.75 | 0.79 |
| 12-27 06:50 | +10 stop | SOL | UP | 0.54 | 0.64 | 0.65 |
| 12-27 06:50 | +10 stop | XRP | UP | 0.57 | 0.70 | 0.97 |
| 12-27 06:50 | +10 stop | NEAR | DOWN | 0.58 | 0.68 | 0.71 |
| 12-27 06:50 | +10 stop | ETH | UP | 0.55 | 0.65 | 0.66 |
| 12-27 06:50 | +10 stop | HYPE | DOWN | 0.56 | 0.67 | 0.76 |
| 12-27 06:50 | +5 | HYPE | DOWN | 0.51 | 0.59 | 0.45 |

# Range-Scalp Bot

*Updated Sun Dec 06 09:05 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 80549 | 70251 | 10298 (183) | 0 | $-21902.12 | -4.3% |
| **+10¢** | 59887 | 47827 | 12060 (229) | 0 | $-20776.95 | -5.5% |
| **+15¢** | 50180 | 37202 | 12978 (290) | 0 | $-18704.95 | -5.9% |
| **+20¢** | 44663 | 31007 | 13656 (365) | 2 | $-16942.75 | -6.0% |
| **+10¢ (15¢ stop)** | 97865 | 97623 | 242 (145) | 0 | $-36186.88 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-06 09:02 | +5 | NEAR | DOWN | 0.67 | 0.79 | 0.92 |
| 12-06 09:02 | +5 | ZEC | DOWN | 0.64 | 0.69 | 0.18 |
| 12-06 09:02 | +5 | HYPE | DOWN | 0.61 | 0.77 | 1.30 |
| 12-06 09:02 | +5 | NEAR | DOWN | 0.59 | 0.68 | 0.57 |
| 12-06 09:01 | +5 | ZEC | DOWN | 0.57 | 0.67 | 0.66 |
| 12-06 09:01 | +10 stop | SOL | DOWN | 0.65 | 0.78 | 1.01 |
| 12-06 09:01 | +20 | SOL | DOWN | 0.65 | 0.85 | 1.75 |
| 12-06 09:01 | +15 | SOL | DOWN | 0.65 | 0.85 | 1.75 |
| 12-06 09:01 | +10 | SOL | DOWN | 0.65 | 0.78 | 1.01 |
| 12-06 09:01 | +5 | SOL | DOWN | 0.65 | 0.71 | 0.29 |
| 12-06 09:01 | +10 stop | XRP | DOWN | 0.63 | 0.75 | 0.89 |
| 12-06 09:01 | +20 | XRP | DOWN | 0.63 | 0.87 | 2.15 |
| 12-06 09:01 | +15 | XRP | DOWN | 0.63 | 0.78 | 1.20 |
| 12-06 09:01 | +10 | XRP | DOWN | 0.63 | 0.75 | 0.89 |
| 12-06 09:01 | +5 | XRP | DOWN | 0.63 | 0.75 | 0.89 |
| 12-06 09:01 | +10 stop | ZEC | DOWN | 0.61 | 0.74 | 0.99 |
| 12-06 09:01 | +20 | ZEC | DOWN | 0.62 | open |  |
| 12-06 09:01 | +15 | ZEC | DOWN | 0.62 | 0.78 | 1.30 |
| 12-06 09:01 | +10 | ZEC | DOWN | 0.62 | 0.74 | 0.89 |
| 12-06 09:01 | +5 | ZEC | DOWN | 0.62 | 0.68 | 0.27 |
| 12-06 09:01 | +10 stop | NEAR | DOWN | 0.59 | 0.69 | 0.68 |
| 12-06 09:01 | +20 | NEAR | DOWN | 0.59 | 0.79 | 1.71 |
| 12-06 09:01 | +15 | NEAR | DOWN | 0.59 | 0.79 | 1.71 |
| 12-06 09:01 | +10 | NEAR | DOWN | 0.59 | 0.69 | 0.68 |
| 12-06 09:01 | +5 | NEAR | DOWN | 0.59 | 0.65 | 0.27 |
| 12-06 09:01 | +10 stop | HYPE | DOWN | 0.62 | 0.77 | 1.20 |
| 12-06 09:01 | +20 | HYPE | DOWN | 0.62 | open |  |
| 12-06 09:01 | +15 | HYPE | DOWN | 0.62 | 0.77 | 1.20 |
| 12-06 09:01 | +10 | HYPE | DOWN | 0.62 | 0.77 | 1.20 |
| 12-06 09:01 | +5 | HYPE | DOWN | 0.62 | 0.68 | 0.27 |
| 12-06 08:57 | +10 stop | HYPE | DOWN | 0.63 | 0.48 | -1.85 |
| 12-06 08:56 | +5 | BTC | UP | 0.58 | 0.63 | 0.15 |
| 12-06 08:56 | +10 stop | ETH | DOWN | 0.66 | 0.47 | -2.24 |
| 12-06 08:56 | +20 | ETH | DOWN | 0.65 | 0.87 | 1.96 |
| 12-06 08:56 | +15 | ETH | DOWN | 0.65 | 0.82 | 1.47 |
| 12-06 08:56 | +10 | ETH | DOWN | 0.65 | 0.82 | 1.43 |
| 12-06 08:56 | +5 | ETH | DOWN | 0.66 | 0.82 | 1.38 |
| 12-06 08:56 | +10 stop | BTC | UP | 0.61 | 0.71 | 0.68 |
| 12-06 08:56 | +15 | BTC | UP | 0.61 | 0.81 | 1.72 |
| 12-06 08:56 | +10 | BTC | UP | 0.61 | 0.71 | 0.68 |

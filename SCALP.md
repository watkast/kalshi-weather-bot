# Range-Scalp Bot

*Updated Wed Dec 09 08:13 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 83152 | 72512 | 10640 (197) | 0 | $-22643.39 | -4.3% |
| **+10¢** | 61771 | 49308 | 12463 (245) | 0 | $-21529.09 | -5.5% |
| **+15¢** | 51728 | 38312 | 13416 (311) | 0 | $-19467.25 | -6.0% |
| **+20¢** | 46053 | 31940 | 14113 (386) | 0 | $-17625.33 | -6.1% |
| **+10¢ (15¢ stop)** | 100983 | 100716 | 267 (161) | 0 | $-37395.58 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-09 08:09 | +10 stop | BTC | UP | 0.56 | 0.37 | -2.25 |
| 12-09 08:08 | +10 stop | XRP | DOWN | 0.51 | 0.64 | 0.95 |
| 12-09 08:07 | +10 stop | BNB | DOWN | 0.63 | 0.85 | 1.94 |
| 12-09 08:07 | +15 | BNB | DOWN | 0.64 | 0.85 | 1.84 |
| 12-09 08:07 | +10 | BNB | DOWN | 0.65 | 0.85 | 1.75 |
| 12-09 08:07 | +5 | BNB | DOWN | 0.67 | 0.85 | 1.55 |
| 12-09 08:04 | +5 | ZEC | DOWN | 0.70 | 0.79 | 0.63 |
| 12-09 08:04 | +10 stop | XRP | DOWN | 0.66 | 0.50 | -1.91 |
| 12-09 08:04 | +10 | XRP | DOWN | 0.66 | 0.82 | 1.32 |
| 12-09 08:04 | +5 | XRP | DOWN | 0.65 | 0.76 | 0.76 |
| 12-09 08:03 | +5 | ZEC | DOWN | 0.62 | 0.68 | 0.27 |
| 12-09 08:03 | +5 | BTC | DOWN | 0.62 | 0.72 | 0.68 |
| 12-09 08:03 | +5 | BNB | DOWN | 0.57 | 0.63 | 0.25 |
| 12-09 08:03 | +10 stop | ZEC | DOWN | 0.61 | 0.71 | 0.68 |
| 12-09 08:03 | +15 | ZEC | DOWN | 0.62 | 0.79 | 1.41 |
| 12-09 08:03 | +10 | ZEC | DOWN | 0.61 | 0.71 | 0.68 |
| 12-09 08:03 | +5 | ZEC | DOWN | 0.61 | 0.66 | 0.17 |
| 12-09 08:02 | +10 stop | HYPE | DOWN | 0.69 | 0.84 | 1.29 |
| 12-09 08:02 | +20 | HYPE | DOWN | 0.69 | 0.95 | 2.46 |
| 12-09 08:02 | +15 | HYPE | DOWN | 0.69 | 0.84 | 1.29 |
| 12-09 08:02 | +10 | HYPE | DOWN | 0.69 | 0.84 | 1.29 |
| 12-09 08:02 | +5 | HYPE | DOWN | 0.69 | 0.75 | 0.35 |
| 12-09 08:02 | +10 stop | NEAR | DOWN | 0.71 | 0.83 | 0.95 |
| 12-09 08:02 | +20 | NEAR | DOWN | 0.71 | 0.92 | 1.86 |
| 12-09 08:02 | +15 | NEAR | DOWN | 0.71 | 0.86 | 1.26 |
| 12-09 08:02 | +10 | NEAR | DOWN | 0.71 | 0.83 | 0.95 |
| 12-09 08:02 | +5 | NEAR | DOWN | 0.71 | 0.79 | 0.53 |
| 12-09 08:01 | +10 stop | XRP | DOWN | 0.68 | 0.78 | 0.73 |
| 12-09 08:01 | +20 | XRP | DOWN | 0.68 | 0.89 | 1.89 |
| 12-09 08:01 | +15 | XRP | DOWN | 0.68 | 0.83 | 1.25 |
| 12-09 08:01 | +10 | XRP | DOWN | 0.67 | 0.77 | 0.71 |
| 12-09 08:01 | +5 | XRP | DOWN | 0.68 | 0.74 | 0.30 |
| 12-09 08:01 | +10 stop | ETH | DOWN | 0.65 | 0.76 | 0.81 |
| 12-09 08:01 | +20 | ETH | DOWN | 0.65 | 0.87 | 1.96 |
| 12-09 08:01 | +15 | ETH | DOWN | 0.65 | 0.82 | 1.43 |
| 12-09 08:01 | +10 | ETH | DOWN | 0.65 | 0.76 | 0.81 |
| 12-09 08:01 | +5 | ETH | DOWN | 0.65 | 0.71 | 0.30 |
| 12-09 08:01 | +10 stop | ZEC | DOWN | 0.56 | 0.74 | 1.47 |
| 12-09 08:01 | +20 | ZEC | DOWN | 0.56 | 0.79 | 2.00 |
| 12-09 08:01 | +15 | ZEC | DOWN | 0.57 | 0.74 | 1.38 |

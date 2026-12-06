# Range-Scalp Bot

*Updated Sun Dec 06 04:39 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 80185 | 69928 | 10257 (183) | 0 | $-21841.27 | -4.3% |
| **+10¢** | 59625 | 47616 | 12009 (229) | 0 | $-20708.06 | -5.5% |
| **+15¢** | 49964 | 37044 | 12920 (290) | 0 | $-18598.68 | -5.9% |
| **+20¢** | 44476 | 30880 | 13596 (364) | 0 | $-16855.35 | -6.0% |
| **+10¢ (15¢ stop)** | 97466 | 97224 | 242 (145) | 0 | $-36110.02 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-06 04:32 | +5 | SOL | DOWN | 0.71 | 0.78 | 0.42 |
| 12-06 04:31 | +10 stop | DOGE | DOWN | 0.71 | 0.83 | 0.95 |
| 12-06 04:31 | +20 | DOGE | DOWN | 0.71 | 0.92 | 1.93 |
| 12-06 04:31 | +15 | DOGE | DOWN | 0.71 | 0.86 | 1.26 |
| 12-06 04:31 | +10 | DOGE | DOWN | 0.71 | 0.83 | 0.95 |
| 12-06 04:31 | +5 | DOGE | DOWN | 0.71 | 0.76 | 0.22 |
| 12-06 04:31 | +10 stop | ETH | DOWN | 0.67 | 0.77 | 0.71 |
| 12-06 04:31 | +20 | ETH | DOWN | 0.67 | 0.87 | 1.76 |
| 12-06 04:31 | +15 | ETH | DOWN | 0.67 | 0.82 | 1.23 |
| 12-06 04:31 | +10 | ETH | DOWN | 0.67 | 0.77 | 0.71 |
| 12-06 04:31 | +5 | ETH | DOWN | 0.67 | 0.73 | 0.30 |
| 12-06 04:31 | +10 stop | BTC | DOWN | 0.70 | 0.80 | 0.73 |
| 12-06 04:31 | +20 | BTC | DOWN | 0.70 | 0.91 | 1.85 |
| 12-06 04:31 | +15 | BTC | DOWN | 0.70 | 0.86 | 1.36 |
| 12-06 04:31 | +10 | BTC | DOWN | 0.69 | 0.80 | 0.83 |
| 12-06 04:31 | +5 | BTC | DOWN | 0.69 | 0.77 | 0.52 |
| 12-06 04:31 | +10 stop | HYPE | DOWN | 0.63 | 0.73 | 0.69 |
| 12-06 04:31 | +20 | HYPE | DOWN | 0.63 | 0.83 | 1.73 |
| 12-06 04:31 | +15 | HYPE | DOWN | 0.63 | 0.79 | 1.31 |
| 12-06 04:31 | +10 | HYPE | DOWN | 0.63 | 0.73 | 0.69 |
| 12-06 04:31 | +5 | HYPE | DOWN | 0.63 | 0.68 | 0.17 |
| 12-06 04:30 | +10 stop | SOL | DOWN | 0.61 | 0.73 | 0.89 |
| 12-06 04:30 | +20 | SOL | DOWN | 0.61 | 0.81 | 1.72 |
| 12-06 04:30 | +15 | SOL | DOWN | 0.61 | 0.78 | 1.40 |
| 12-06 04:30 | +10 | SOL | DOWN | 0.61 | 0.73 | 0.89 |
| 12-06 04:30 | +5 | SOL | DOWN | 0.61 | 0.66 | 0.17 |
| 12-06 04:30 | +10 stop | BNB | DOWN | 0.62 | 0.73 | 0.79 |
| 12-06 04:30 | +20 | BNB | DOWN | 0.62 | 0.83 | 1.83 |
| 12-06 04:30 | +15 | BNB | DOWN | 0.62 | 0.80 | 1.51 |
| 12-06 04:30 | +10 | BNB | DOWN | 0.63 | 0.73 | 0.69 |
| 12-06 04:30 | +5 | BNB | DOWN | 0.63 | 0.73 | 0.69 |
| 12-06 04:24 | +10 stop | DOGE | UP | 0.65 | 0.78 | 1.01 |
| 12-06 04:24 | +20 | DOGE | UP | 0.65 | 0.85 | 1.75 |
| 12-06 04:24 | +15 | DOGE | UP | 0.66 | 0.85 | 1.70 |
| 12-06 04:24 | +10 | DOGE | UP | 0.66 | 0.78 | 0.91 |
| 12-06 04:24 | +5 | DOGE | UP | 0.66 | 0.78 | 0.91 |
| 12-06 04:20 | +15 | DOGE | UP | 0.57 | 0.74 | 1.38 |
| 12-06 04:20 | +5 | DOGE | UP | 0.57 | 0.62 | 0.15 |
| 12-06 04:19 | +10 stop | ZEC | UP | 0.60 | 0.74 | 1.09 |
| 12-06 04:18 | +10 stop | DOGE | UP | 0.68 | 0.53 | -1.84 |

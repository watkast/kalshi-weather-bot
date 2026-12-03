# Range-Scalp Bot

*Updated Thu Dec 03 23:15 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 78154 | 68158 | 9996 (176) | 0 | $-21269.18 | -4.3% |
| **+10¢** | 58140 | 46450 | 11690 (223) | 0 | $-20025.50 | -5.5% |
| **+15¢** | 48702 | 36113 | 12589 (284) | 0 | $-18032.99 | -5.9% |
| **+20¢** | 43341 | 30093 | 13248 (355) | 0 | $-16353.41 | -6.0% |
| **+10¢ (15¢ stop)** | 95153 | 94920 | 233 (138) | 0 | $-35418.04 | -6.0% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-03 23:12 | +10 stop | NEAR | DOWN | 0.63 | 0.91 | 2.54 |
| 12-03 23:12 | +20 | NEAR | DOWN | 0.63 | 0.91 | 2.54 |
| 12-03 23:12 | +15 | NEAR | DOWN | 0.63 | 0.91 | 2.54 |
| 12-03 23:12 | +10 | NEAR | DOWN | 0.63 | 0.91 | 2.54 |
| 12-03 23:12 | +5 | NEAR | DOWN | 0.63 | 0.72 | 0.59 |
| 12-03 23:07 | +5 | ZEC | DOWN | 0.61 | 0.72 | 0.78 |
| 12-03 23:06 | +10 stop | BTC | DOWN | 0.66 | 0.80 | 1.12 |
| 12-03 23:06 | +20 | BTC | DOWN | 0.66 | 0.87 | 1.86 |
| 12-03 23:06 | +15 | BTC | DOWN | 0.66 | 0.85 | 1.65 |
| 12-03 23:06 | +10 | BTC | DOWN | 0.66 | 0.80 | 1.12 |
| 12-03 23:06 | +5 | BTC | DOWN | 0.67 | 0.73 | 0.30 |
| 12-03 23:06 | +10 stop | ETH | DOWN | 0.66 | 0.78 | 0.91 |
| 12-03 23:06 | +10 | ETH | DOWN | 0.66 | 0.78 | 0.91 |
| 12-03 23:06 | +5 | ETH | DOWN | 0.65 | 0.78 | 1.01 |
| 12-03 23:06 | +10 stop | ZEC | DOWN | 0.54 | 0.64 | 0.65 |
| 12-03 23:06 | +20 | ZEC | DOWN | 0.53 | 0.83 | 2.72 |
| 12-03 23:06 | +15 | ZEC | DOWN | 0.53 | 0.72 | 1.57 |
| 12-03 23:06 | +10 | ZEC | DOWN | 0.54 | 0.64 | 0.70 |
| 12-03 23:06 | +5 | ZEC | DOWN | 0.54 | 0.59 | 0.20 |
| 12-03 23:06 | +5 | HYPE | DOWN | 0.62 | 0.74 | 0.89 |
| 12-03 23:06 | +10 stop | NEAR | DOWN | 0.62 | 0.39 | -2.64 |
| 12-03 23:06 | +10 | NEAR | DOWN | 0.62 | 0.74 | 0.89 |
| 12-03 23:06 | +5 | NEAR | DOWN | 0.62 | 0.74 | 0.89 |
| 12-03 23:05 | +5 | HYPE | DOWN | 0.59 | 0.71 | 0.84 |
| 12-03 23:03 | +10 stop | NEAR | DOWN | 0.62 | 0.74 | 0.89 |
| 12-03 23:02 | +10 stop | HYPE | DOWN | 0.65 | 0.76 | 0.80 |
| 12-03 23:02 | +20 | HYPE | DOWN | 0.65 | 0.91 | 2.40 |
| 12-03 23:02 | +15 | HYPE | DOWN | 0.66 | 0.84 | 1.54 |
| 12-03 23:02 | +10 | HYPE | DOWN | 0.66 | 0.76 | 0.71 |
| 12-03 23:02 | +5 | HYPE | DOWN | 0.66 | 0.74 | 0.50 |
| 12-03 23:02 | +10 stop | NEAR | UP | 0.52 | 0.36 | -1.95 |
| 12-03 23:02 | +10 stop | ZEC | DOWN | 0.59 | 0.73 | 1.09 |
| 12-03 23:02 | +20 | ZEC | DOWN | 0.55 | 0.79 | 2.10 |
| 12-03 23:02 | +15 | ZEC | DOWN | 0.55 | 0.73 | 1.48 |
| 12-03 23:02 | +10 | ZEC | DOWN | 0.55 | 0.68 | 0.96 |
| 12-03 23:02 | +5 | ZEC | DOWN | 0.56 | 0.62 | 0.25 |
| 12-03 23:01 | +10 stop | NEAR | UP | 0.54 | 0.64 | 0.65 |
| 12-03 23:01 | +10 stop | BTC | DOWN | 0.58 | 0.70 | 0.87 |
| 12-03 23:01 | +20 | BTC | DOWN | 0.58 | 0.78 | 1.69 |
| 12-03 23:01 | +15 | BTC | DOWN | 0.59 | 0.76 | 1.40 |

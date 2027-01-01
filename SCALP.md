# Range-Scalp Bot

*Updated Fri Jan 01 01:43 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 108978 | 95070 | 13908 (290) | 3 | $-29252.59 | -4.3% |
| **+10¢** | 80550 | 64245 | 16305 (362) | 3 | $-27905.26 | -5.5% |
| **+15¢** | 67343 | 49812 | 17531 (457) | 3 | $-25079.94 | -5.9% |
| **+20¢** | 59915 | 41486 | 18429 (560) | 3 | $-22505.01 | -6.0% |
| **+10¢ (15¢ stop)** | 131004 | 130608 | 396 (239) | 0 | $-46324.81 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 01-01 01:41 | +10 stop | BNB | UP | 0.55 | 0.28 | -3.03 |
| 01-01 01:41 | +10 stop | DOGE | DOWN | 0.66 | 0.46 | -2.34 |
| 01-01 01:41 | +10 stop | ZEC | UP | 0.64 | 0.45 | -2.24 |
| 01-01 01:40 | +10 stop | XRP | DOWN | 0.59 | 0.76 | 1.40 |
| 01-01 01:40 | +15 | XRP | DOWN | 0.59 | 0.76 | 1.40 |
| 01-01 01:40 | +10 | XRP | DOWN | 0.59 | 0.76 | 1.40 |
| 01-01 01:40 | +5 | XRP | DOWN | 0.59 | 0.76 | 1.40 |
| 01-01 01:40 | +5 | ZEC | UP | 0.63 | open |  |
| 01-01 01:39 | +10 stop | ZEC | UP | 0.53 | 0.66 | 0.96 |
| 01-01 01:39 | +5 | ZEC | UP | 0.53 | 0.60 | 0.35 |
| 01-01 01:39 | +10 stop | XRP | DOWN | 0.63 | 0.76 | 1.00 |
| 01-01 01:38 | +10 stop | BTC | DOWN | 0.61 | 0.74 | 0.99 |
| 01-01 01:38 | +10 stop | SOL | DOWN | 0.66 | 0.82 | 1.33 |
| 01-01 01:37 | +10 stop | ETH | DOWN | 0.55 | 0.71 | 1.27 |
| 01-01 01:37 | +10 stop | DOGE | UP | 0.64 | 0.45 | -2.25 |
| 01-01 01:36 | +10 stop | SOL | DOWN | 0.45 | 0.59 | 1.05 |
| 01-01 01:36 | +10 stop | ETH | DOWN | 0.64 | 0.42 | -2.55 |
| 01-01 01:36 | +10 stop | HYPE | UP | 0.70 | 0.86 | 1.36 |
| 01-01 01:35 | +10 stop | BTC | DOWN | 0.62 | 0.45 | -2.05 |
| 01-01 01:35 | +10 stop | XRP | UP | 0.63 | 0.40 | -2.64 |
| 01-01 01:35 | +10 stop | NEAR | UP | 0.68 | 0.85 | 1.45 |
| 01-01 01:34 | +10 stop | SOL | UP | 0.58 | 0.39 | -2.25 |
| 01-01 01:33 | +10 stop | BNB | UP | 0.71 | 0.56 | -1.83 |
| 01-01 01:33 | +10 stop | ETH | DOWN | 0.65 | 0.44 | -2.44 |
| 01-01 01:33 | +10 | ETH | DOWN | 0.65 | 0.75 | 0.70 |
| 01-01 01:33 | +5 | ETH | DOWN | 0.64 | 0.71 | 0.38 |
| 01-01 01:33 | +10 stop | HYPE | UP | 0.70 | 0.81 | 0.84 |
| 01-01 01:33 | +5 | ZEC | UP | 0.59 | 0.67 | 0.47 |
| 01-01 01:32 | +10 stop | DOGE | DOWN | 0.55 | 0.36 | -2.25 |
| 01-01 01:32 | +10 | DOGE | DOWN | 0.55 | 0.74 | 1.58 |
| 01-01 01:32 | +5 | DOGE | DOWN | 0.55 | 0.61 | 0.25 |
| 01-01 01:32 | +5 | NEAR | DOWN | 0.68 | open |  |
| 01-01 01:31 | +10 stop | BTC | DOWN | 0.68 | 0.48 | -2.34 |
| 01-01 01:31 | +20 | BTC | DOWN | 0.68 | 0.91 | 2.09 |
| 01-01 01:31 | +15 | BTC | DOWN | 0.68 | 0.91 | 2.09 |
| 01-01 01:31 | +10 | BTC | DOWN | 0.68 | 0.81 | 1.03 |
| 01-01 01:31 | +5 | BTC | DOWN | 0.68 | 0.74 | 0.30 |
| 01-01 01:31 | +10 stop | XRP | DOWN | 0.58 | 0.37 | -2.45 |
| 01-01 01:31 | +20 | XRP | DOWN | 0.58 | 0.83 | 2.22 |
| 01-01 01:31 | +15 | XRP | DOWN | 0.58 | 0.76 | 1.49 |

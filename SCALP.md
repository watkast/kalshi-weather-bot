# Range-Scalp Bot

*Updated Mon Dec 14 03:28 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 86091 | 75077 | 11014 (215) | 2 | $-23364.01 | -4.3% |
| **+10¢** | 63933 | 51048 | 12885 (269) | 3 | $-22020.10 | -5.5% |
| **+15¢** | 53506 | 39629 | 13877 (338) | 3 | $-19967.32 | -5.9% |
| **+20¢** | 47616 | 33016 | 14600 (415) | 3 | $-18088.14 | -6.1% |
| **+10¢ (15¢ stop)** | 104426 | 104139 | 287 (174) | 0 | $-38303.05 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-14 03:20 | +10 stop | HYPE | DOWN | 0.71 | 0.83 | 0.95 |
| 12-14 03:19 | +10 stop | BTC | DOWN | 0.68 | 0.78 | 0.71 |
| 12-14 03:19 | +10 stop | SOL | DOWN | 0.65 | 0.75 | 0.70 |
| 12-14 03:19 | +5 | SOL | DOWN | 0.65 | 0.71 | 0.29 |
| 12-14 03:18 | +5 | XRP | DOWN | 0.70 | 0.75 | 0.21 |
| 12-14 03:18 | +5 | SOL | DOWN | 0.62 | 0.69 | 0.34 |
| 12-14 03:18 | +10 stop | SOL | DOWN | 0.54 | 0.69 | 1.16 |
| 12-14 03:17 | +10 stop | BTC | DOWN | 0.52 | 0.62 | 0.65 |
| 12-14 03:17 | +5 | DOGE | DOWN | 0.66 | 0.73 | 0.40 |
| 12-14 03:17 | +10 stop | ZEC | DOWN | 0.46 | 0.57 | 0.74 |
| 12-14 03:17 | +5 | SOL | DOWN | 0.56 | 0.65 | 0.57 |
| 12-14 03:17 | +5 | BNB | DOWN | 0.70 | 0.75 | 0.21 |
| 12-14 03:17 | +10 stop | ETH | DOWN | 0.63 | 0.73 | 0.69 |
| 12-14 03:17 | +20 | ETH | DOWN | 0.63 | 0.88 | 2.25 |
| 12-14 03:17 | +15 | ETH | DOWN | 0.63 | 0.78 | 1.20 |
| 12-14 03:17 | +10 | ETH | DOWN | 0.63 | 0.73 | 0.69 |
| 12-14 03:17 | +5 | ETH | DOWN | 0.62 | 0.71 | 0.53 |
| 12-14 03:17 | +10 stop | XRP | DOWN | 0.70 | 0.81 | 0.84 |
| 12-14 03:17 | +20 | XRP | DOWN | 0.69 | 0.90 | 1.90 |
| 12-14 03:17 | +15 | XRP | DOWN | 0.67 | 0.85 | 1.59 |
| 12-14 03:17 | +10 | XRP | DOWN | 0.65 | 0.75 | 0.70 |
| 12-14 03:17 | +5 | XRP | DOWN | 0.65 | 0.73 | 0.50 |
| 12-14 03:17 | +10 stop | NEAR | DOWN | 0.54 | 0.67 | 0.96 |
| 12-14 03:17 | +20 | NEAR | DOWN | 0.50 | 0.73 | 1.98 |
| 12-14 03:17 | +15 | NEAR | DOWN | 0.49 | 0.67 | 1.46 |
| 12-14 03:17 | +10 | NEAR | DOWN | 0.62 | 0.73 | 0.79 |
| 12-14 03:17 | +5 | NEAR | DOWN | 0.62 | 0.67 | 0.17 |
| 12-14 03:16 | +10 stop | HYPE | UP | 0.61 | 0.44 | -2.05 |
| 12-14 03:16 | +20 | HYPE | UP | 0.65 | open |  |
| 12-14 03:16 | +15 | HYPE | UP | 0.66 | open |  |
| 12-14 03:16 | +10 | HYPE | UP | 0.66 | open |  |
| 12-14 03:16 | +5 | HYPE | UP | 0.66 | open |  |
| 12-14 03:16 | +10 stop | SOL | UP | 0.51 | 0.34 | -2.04 |
| 12-14 03:16 | +20 | SOL | UP | 0.51 | open |  |
| 12-14 03:16 | +15 | SOL | UP | 0.51 | open |  |
| 12-14 03:16 | +10 | SOL | UP | 0.51 | open |  |
| 12-14 03:16 | +5 | SOL | UP | 0.51 | 0.57 | 0.24 |
| 12-14 03:16 | +10 stop | BTC | UP | 0.61 | 0.45 | -1.95 |
| 12-14 03:16 | +20 | BTC | UP | 0.61 | open |  |
| 12-14 03:16 | +15 | BTC | UP | 0.60 | open |  |

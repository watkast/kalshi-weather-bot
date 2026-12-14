# Range-Scalp Bot

*Updated Mon Dec 14 03:18 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 86083 | 75069 | 11014 (215) | 8 | $-23366.33 | -4.3% |
| **+10¢** | 63928 | 51043 | 12885 (269) | 8 | $-22024.26 | -5.5% |
| **+15¢** | 53500 | 39623 | 13877 (338) | 9 | $-19975.57 | -6.0% |
| **+20¢** | 47610 | 33010 | 14600 (415) | 9 | $-18100.12 | -6.1% |
| **+10¢ (15¢ stop)** | 104415 | 104128 | 287 (174) | 8 | $-38309.49 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-14 03:18 | +5 | SOL | DOWN | 0.62 | open |  |
| 12-14 03:18 | +10 stop | SOL | DOWN | 0.54 | open |  |
| 12-14 03:17 | +10 stop | BTC | DOWN | 0.52 | open |  |
| 12-14 03:17 | +5 | DOGE | DOWN | 0.66 | open |  |
| 12-14 03:17 | +10 stop | ZEC | DOWN | 0.46 | open |  |
| 12-14 03:17 | +5 | SOL | DOWN | 0.56 | 0.65 | 0.57 |
| 12-14 03:17 | +5 | BNB | DOWN | 0.70 | open |  |
| 12-14 03:17 | +10 stop | ETH | DOWN | 0.63 | open |  |
| 12-14 03:17 | +20 | ETH | DOWN | 0.63 | open |  |
| 12-14 03:17 | +15 | ETH | DOWN | 0.63 | open |  |
| 12-14 03:17 | +10 | ETH | DOWN | 0.63 | open |  |
| 12-14 03:17 | +5 | ETH | DOWN | 0.62 | open |  |
| 12-14 03:17 | +10 stop | XRP | DOWN | 0.70 | open |  |
| 12-14 03:17 | +20 | XRP | DOWN | 0.69 | open |  |
| 12-14 03:17 | +15 | XRP | DOWN | 0.67 | open |  |
| 12-14 03:17 | +10 | XRP | DOWN | 0.65 | open |  |
| 12-14 03:17 | +5 | XRP | DOWN | 0.65 | 0.73 | 0.50 |
| 12-14 03:17 | +10 stop | NEAR | DOWN | 0.54 | open |  |
| 12-14 03:17 | +20 | NEAR | DOWN | 0.50 | open |  |
| 12-14 03:17 | +15 | NEAR | DOWN | 0.49 | open |  |
| 12-14 03:17 | +10 | NEAR | DOWN | 0.62 | open |  |
| 12-14 03:17 | +5 | NEAR | DOWN | 0.62 | open |  |
| 12-14 03:16 | +10 stop | HYPE | UP | 0.61 | open |  |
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
| 12-14 03:16 | +10 | BTC | UP | 0.60 | open |  |
| 12-14 03:16 | +5 | BTC | UP | 0.60 | open |  |
| 12-14 03:16 | +10 stop | BNB | DOWN | 0.57 | 0.69 | 0.87 |
| 12-14 03:16 | +20 | BNB | DOWN | 0.57 | open |  |
| 12-14 03:16 | +15 | BNB | DOWN | 0.57 | open |  |

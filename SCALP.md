# Range-Scalp Bot

*Updated Sat Dec 19 16:05 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 91812 | 80092 | 11720 (236) | 4 | $-24656.21 | -4.3% |
| **+10¢** | 68070 | 54359 | 13711 (293) | 4 | $-23228.43 | -5.4% |
| **+15¢** | 56977 | 42220 | 14757 (374) | 7 | $-20872.42 | -5.8% |
| **+20¢** | 50693 | 35180 | 15513 (458) | 9 | $-18742.38 | -5.9% |
| **+10¢ (15¢ stop)** | 111006 | 110693 | 313 (189) | 5 | $-40271.34 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-19 16:03 | +5 | XRP | DOWN | 0.70 | 0.76 | 0.28 |
| 12-19 16:03 | +10 stop | NEAR | DOWN | 0.70 | open |  |
| 12-19 16:03 | +10 stop | ZEC | DOWN | 0.59 | open |  |
| 12-19 16:03 | +5 | BNB | DOWN | 0.65 | 0.75 | 0.70 |
| 12-19 16:03 | +10 stop | ETH | DOWN | 0.60 | open |  |
| 12-19 16:02 | +10 stop | XRP | DOWN | 0.66 | open |  |
| 12-19 16:02 | +20 | XRP | DOWN | 0.64 | open |  |
| 12-19 16:02 | +15 | XRP | DOWN | 0.64 | open |  |
| 12-19 16:02 | +10 | XRP | DOWN | 0.64 | 0.76 | 0.90 |
| 12-19 16:02 | +5 | XRP | DOWN | 0.64 | 0.69 | 0.18 |
| 12-19 16:02 | +10 | NEAR | DOWN | 0.67 | open |  |
| 12-19 16:02 | +5 | NEAR | DOWN | 0.67 | open |  |
| 12-19 16:01 | +10 stop | DOGE | DOWN | 0.63 | 0.75 | 0.89 |
| 12-19 16:01 | +10 | DOGE | DOWN | 0.63 | 0.75 | 0.89 |
| 12-19 16:01 | +5 | DOGE | DOWN | 0.63 | 0.75 | 0.89 |
| 12-19 16:01 | +10 stop | HYPE | DOWN | 0.64 | 0.78 | 1.10 |
| 12-19 16:01 | +15 | HYPE | DOWN | 0.64 | 0.83 | 1.63 |
| 12-19 16:01 | +10 | HYPE | DOWN | 0.64 | 0.78 | 1.10 |
| 12-19 16:01 | +5 | HYPE | DOWN | 0.64 | 0.78 | 1.10 |
| 12-19 16:01 | +10 stop | BNB | DOWN | 0.60 | 0.75 | 1.19 |
| 12-19 16:01 | +20 | BNB | DOWN | 0.60 | open |  |
| 12-19 16:01 | +15 | BNB | DOWN | 0.60 | 0.75 | 1.19 |
| 12-19 16:01 | +10 | BNB | DOWN | 0.60 | 0.75 | 1.19 |
| 12-19 16:01 | +5 | BNB | DOWN | 0.60 | 0.65 | 0.17 |
| 12-19 16:01 | +10 stop | BTC | DOWN | 0.70 | open |  |
| 12-19 16:01 | +20 | BTC | DOWN | 0.70 | open |  |
| 12-19 16:01 | +15 | BTC | DOWN | 0.69 | open |  |
| 12-19 16:01 | +10 | BTC | DOWN | 0.69 | 0.79 | 0.73 |
| 12-19 16:01 | +5 | BTC | DOWN | 0.69 | 0.74 | 0.21 |
| 12-19 16:01 | +10 stop | DOGE | UP | 0.43 | 0.58 | 1.14 |
| 12-19 16:01 | +20 | DOGE | UP | 0.43 | open |  |
| 12-19 16:01 | +15 | DOGE | UP | 0.46 | open |  |
| 12-19 16:01 | +10 | DOGE | UP | 0.46 | 0.58 | 0.84 |
| 12-19 16:01 | +5 | DOGE | UP | 0.46 | 0.58 | 0.84 |
| 12-19 16:01 | +10 stop | ZEC | UP | 0.58 | 0.39 | -2.25 |
| 12-19 16:01 | +20 | ZEC | UP | 0.58 | open |  |
| 12-19 16:01 | +15 | ZEC | UP | 0.58 | open |  |
| 12-19 16:01 | +10 | ZEC | UP | 0.58 | open |  |
| 12-19 16:01 | +5 | ZEC | UP | 0.58 | open |  |
| 12-19 16:01 | +10 stop | HYPE | UP | 0.43 | 0.60 | 1.35 |

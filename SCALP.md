# Range-Scalp Bot

*Updated Sun Dec 20 17:33 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 93520 | 81564 | 11956 (246) | 5 | $-25174.97 | -4.3% |
| **+10¢** | 69332 | 55339 | 13993 (303) | 3 | $-23838.15 | -5.5% |
| **+15¢** | 58026 | 42973 | 15053 (385) | 5 | $-21391.83 | -5.9% |
| **+20¢** | 51608 | 35789 | 15819 (470) | 8 | $-19245.09 | -5.9% |
| **+10¢ (15¢ stop)** | 113051 | 112724 | 327 (197) | 2 | $-40895.38 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-20 17:33 | +5 | DOGE | DOWN | 0.67 | open |  |
| 12-20 17:33 | +5 | BTC | DOWN | 0.65 | open |  |
| 12-20 17:32 | +5 | DOGE | DOWN | 0.56 | 0.63 | 0.35 |
| 12-20 17:32 | +10 stop | HYPE | DOWN | 0.66 | open |  |
| 12-20 17:32 | +5 | NEAR | DOWN | 0.61 | open |  |
| 12-20 17:32 | +5 | HYPE | DOWN | 0.66 | open |  |
| 12-20 17:32 | +10 stop | ETH | UP | 0.59 | 0.44 | -1.85 |
| 12-20 17:32 | +10 | ETH | UP | 0.61 | open |  |
| 12-20 17:32 | +5 | ETH | UP | 0.61 | open |  |
| 12-20 17:31 | +5 | XRP | DOWN | 0.61 | 0.68 | 0.37 |
| 12-20 17:31 | +15 | XRP | DOWN | 0.60 | 0.75 | 1.19 |
| 12-20 17:31 | +10 stop | BTC | DOWN | 0.55 | 0.68 | 0.96 |
| 12-20 17:31 | +20 | BTC | DOWN | 0.55 | open |  |
| 12-20 17:31 | +15 | BTC | DOWN | 0.55 | open |  |
| 12-20 17:31 | +10 | BTC | DOWN | 0.55 | 0.68 | 0.96 |
| 12-20 17:31 | +5 | BTC | DOWN | 0.55 | 0.60 | 0.15 |
| 12-20 17:31 | +10 stop | XRP | DOWN | 0.58 | 0.68 | 0.66 |
| 12-20 17:31 | +10 | XRP | DOWN | 0.58 | 0.68 | 0.66 |
| 12-20 17:31 | +10 stop | ZEC | DOWN | 0.63 | 0.81 | 1.52 |
| 12-20 17:31 | +20 | ZEC | DOWN | 0.63 | open |  |
| 12-20 17:31 | +15 | ZEC | DOWN | 0.63 | 0.81 | 1.52 |
| 12-20 17:31 | +10 | ZEC | DOWN | 0.63 | 0.81 | 1.52 |
| 12-20 17:31 | +5 | ZEC | DOWN | 0.63 | 0.70 | 0.38 |
| 12-20 17:31 | +10 stop | BNB | DOWN | 0.61 | 0.71 | 0.68 |
| 12-20 17:31 | +20 | BNB | DOWN | 0.60 | open |  |
| 12-20 17:31 | +15 | BNB | DOWN | 0.60 | open |  |
| 12-20 17:31 | +10 | BNB | DOWN | 0.60 | 0.71 | 0.78 |
| 12-20 17:31 | +5 | BNB | DOWN | 0.60 | 0.71 | 0.78 |
| 12-20 17:31 | +10 stop | DOGE | DOWN | 0.59 | open |  |
| 12-20 17:31 | +20 | DOGE | DOWN | 0.59 | open |  |
| 12-20 17:31 | +15 | DOGE | DOWN | 0.60 | open |  |
| 12-20 17:31 | +10 | DOGE | DOWN | 0.60 | open |  |
| 12-20 17:31 | +5 | DOGE | DOWN | 0.59 | 0.64 | 0.16 |
| 12-20 17:31 | +5 | XRP | DOWN | 0.57 | 0.63 | 0.26 |
| 12-20 17:31 | +10 stop | NEAR | DOWN | 0.53 | 0.63 | 0.65 |
| 12-20 17:31 | +20 | NEAR | DOWN | 0.53 | open |  |
| 12-20 17:31 | +15 | NEAR | DOWN | 0.53 | open |  |
| 12-20 17:31 | +10 | NEAR | DOWN | 0.53 | 0.63 | 0.65 |
| 12-20 17:31 | +5 | NEAR | DOWN | 0.53 | 0.59 | 0.25 |
| 12-20 17:31 | +10 stop | ETH | DOWN | 0.47 | 0.57 | 0.64 |

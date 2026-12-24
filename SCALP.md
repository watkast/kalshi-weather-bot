# Range-Scalp Bot

*Updated Thu Dec 24 18:24 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 98919 | 86304 | 12615 (253) | 1 | $-26559.25 | -4.3% |
| **+10¢** | 73204 | 58425 | 14779 (309) | 1 | $-25283.29 | -5.5% |
| **+15¢** | 61279 | 45393 | 15886 (393) | 2 | $-22587.52 | -5.9% |
| **+20¢** | 54493 | 37777 | 16716 (488) | 2 | $-20396.87 | -6.0% |
| **+10¢ (15¢ stop)** | 119257 | 118914 | 343 (203) | 0 | $-42819.03 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-24 18:16 | +10 stop | BTC | DOWN | 0.60 | 0.72 | 0.88 |
| 12-24 18:16 | +20 | BTC | DOWN | 0.60 | 0.81 | 1.82 |
| 12-24 18:16 | +15 | BTC | DOWN | 0.60 | 0.81 | 1.82 |
| 12-24 18:16 | +10 | BTC | DOWN | 0.60 | 0.72 | 0.88 |
| 12-24 18:16 | +5 | BTC | DOWN | 0.60 | 0.68 | 0.47 |
| 12-24 18:16 | +10 stop | DOGE | DOWN | 0.58 | 0.73 | 1.18 |
| 12-24 18:16 | +20 | DOGE | DOWN | 0.58 | 0.88 | 2.74 |
| 12-24 18:16 | +15 | DOGE | DOWN | 0.58 | 0.73 | 1.18 |
| 12-24 18:16 | +10 | DOGE | DOWN | 0.58 | 0.73 | 1.18 |
| 12-24 18:16 | +5 | DOGE | DOWN | 0.58 | 0.64 | 0.25 |
| 12-24 18:16 | +10 stop | HYPE | DOWN | 0.62 | 0.80 | 1.51 |
| 12-24 18:16 | +20 | HYPE | DOWN | 0.62 | 0.88 | 2.35 |
| 12-24 18:16 | +15 | HYPE | DOWN | 0.62 | 0.80 | 1.51 |
| 12-24 18:16 | +10 | HYPE | DOWN | 0.62 | 0.80 | 1.51 |
| 12-24 18:16 | +5 | HYPE | DOWN | 0.61 | 0.67 | 0.27 |
| 12-24 18:16 | +10 stop | BNB | DOWN | 0.55 | 0.69 | 1.07 |
| 12-24 18:16 | +20 | BNB | DOWN | 0.55 | 0.78 | 1.99 |
| 12-24 18:16 | +15 | BNB | DOWN | 0.55 | 0.78 | 1.99 |
| 12-24 18:16 | +10 | BNB | DOWN | 0.55 | 0.69 | 1.07 |
| 12-24 18:16 | +5 | BNB | DOWN | 0.55 | 0.69 | 1.07 |
| 12-24 18:15 | +10 stop | ZEC | DOWN | 0.71 | 0.85 | 1.16 |
| 12-24 18:15 | +20 | ZEC | DOWN | 0.71 | 0.91 | 1.80 |
| 12-24 18:15 | +15 | ZEC | DOWN | 0.71 | 0.86 | 1.26 |
| 12-24 18:15 | +10 | ZEC | DOWN | 0.71 | 0.85 | 1.16 |
| 12-24 18:15 | +5 | ZEC | DOWN | 0.70 | 0.76 | 0.32 |
| 12-24 18:15 | +10 stop | NEAR | DOWN | 0.64 | 0.74 | 0.69 |
| 12-24 18:15 | +20 | NEAR | DOWN | 0.64 | 0.91 | 2.47 |
| 12-24 18:15 | +15 | NEAR | DOWN | 0.65 | 0.91 | 2.38 |
| 12-24 18:15 | +10 | NEAR | DOWN | 0.65 | 0.79 | 1.12 |
| 12-24 18:15 | +5 | NEAR | DOWN | 0.65 | 0.74 | 0.60 |
| 12-24 18:15 | +10 stop | ETH | UP | 0.55 | 0.65 | 0.66 |
| 12-24 18:15 | +20 | ETH | UP | 0.55 | open |  |
| 12-24 18:15 | +15 | ETH | UP | 0.55 | open |  |
| 12-24 18:15 | +10 | ETH | UP | 0.55 | 0.65 | 0.66 |
| 12-24 18:15 | +5 | ETH | UP | 0.55 | 0.65 | 0.66 |
| 12-24 18:15 | +10 stop | XRP | UP | 0.55 | 0.35 | -2.34 |
| 12-24 18:15 | +20 | XRP | UP | 0.55 | open |  |
| 12-24 18:15 | +15 | XRP | UP | 0.55 | open |  |
| 12-24 18:15 | +10 | XRP | UP | 0.55 | open |  |
| 12-24 18:15 | +5 | XRP | UP | 0.55 | open |  |

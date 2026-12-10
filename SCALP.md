# Range-Scalp Bot

*Updated Thu Dec 10 00:43 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 83554 | 72865 | 10689 (200) | 0 | $-22739.26 | -4.3% |
| **+10¢** | 62046 | 49532 | 12514 (252) | 0 | $-21544.96 | -5.5% |
| **+15¢** | 51965 | 38494 | 13471 (316) | 2 | $-19474.12 | -6.0% |
| **+20¢** | 46263 | 32094 | 14169 (391) | 2 | $-17603.16 | -6.1% |
| **+10¢ (15¢ stop)** | 101425 | 101155 | 270 (162) | 0 | $-37525.39 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-10 00:42 | +10 stop | ZEC | UP | 0.42 | 0.61 | 1.55 |
| 12-10 00:42 | +10 | ZEC | UP | 0.42 | 0.61 | 1.55 |
| 12-10 00:42 | +5 | ZEC | UP | 0.44 | 0.61 | 1.35 |
| 12-10 00:42 | +10 stop | NEAR | UP | 0.51 | 0.66 | 1.16 |
| 12-10 00:42 | +10 | NEAR | UP | 0.50 | 0.66 | 1.26 |
| 12-10 00:42 | +5 | NEAR | UP | 0.50 | 0.66 | 1.26 |
| 12-10 00:40 | +10 stop | ZEC | DOWN | 0.48 | 0.60 | 0.85 |
| 12-10 00:40 | +20 | ZEC | DOWN | 0.48 | open |  |
| 12-10 00:40 | +15 | ZEC | DOWN | 0.48 | open |  |
| 12-10 00:40 | +10 | ZEC | DOWN | 0.47 | 0.60 | 0.95 |
| 12-10 00:40 | +5 | ZEC | DOWN | 0.47 | 0.60 | 0.95 |
| 12-10 00:40 | +10 stop | NEAR | UP | 0.66 | 0.80 | 1.12 |
| 12-10 00:40 | +20 | NEAR | UP | 0.66 | open |  |
| 12-10 00:40 | +15 | NEAR | UP | 0.66 | open |  |
| 12-10 00:40 | +10 | NEAR | UP | 0.66 | 0.80 | 1.12 |
| 12-10 00:40 | +5 | NEAR | UP | 0.66 | 0.80 | 1.12 |
| 12-10 00:39 | +10 stop | ETH | DOWN | 0.65 | 0.88 | 2.06 |
| 12-10 00:39 | +10 | ETH | DOWN | 0.65 | 0.88 | 2.06 |
| 12-10 00:38 | +5 | ETH | DOWN | 0.68 | 0.88 | 1.76 |
| 12-10 00:38 | +5 | HYPE | UP | 0.60 | 0.68 | 0.47 |
| 12-10 00:37 | +10 stop | ZEC | DOWN | 0.59 | 0.71 | 0.88 |
| 12-10 00:37 | +5 | DOGE | DOWN | 0.69 | 0.83 | 1.15 |
| 12-10 00:37 | +10 stop | BTC | DOWN | 0.61 | 0.76 | 1.20 |
| 12-10 00:37 | +20 | BTC | DOWN | 0.61 | 0.85 | 2.14 |
| 12-10 00:37 | +15 | BTC | DOWN | 0.59 | 0.76 | 1.40 |
| 12-10 00:37 | +10 | BTC | DOWN | 0.60 | 0.76 | 1.30 |
| 12-10 00:37 | +5 | BTC | DOWN | 0.60 | 0.76 | 1.30 |
| 12-10 00:37 | +10 stop | DOGE | DOWN | 0.57 | 0.68 | 0.76 |
| 12-10 00:37 | +20 | DOGE | DOWN | 0.57 | 0.83 | 2.28 |
| 12-10 00:37 | +10 | DOGE | DOWN | 0.57 | 0.68 | 0.76 |
| 12-10 00:37 | +5 | DOGE | DOWN | 0.57 | 0.62 | 0.15 |
| 12-10 00:37 | +10 stop | ETH | DOWN | 0.52 | 0.63 | 0.75 |
| 12-10 00:37 | +20 | ETH | DOWN | 0.52 | 0.88 | 3.34 |
| 12-10 00:37 | +15 | ETH | DOWN | 0.52 | 0.70 | 1.47 |
| 12-10 00:37 | +10 | ETH | DOWN | 0.52 | 0.63 | 0.75 |
| 12-10 00:37 | +5 | ETH | DOWN | 0.52 | 0.60 | 0.45 |
| 12-10 00:36 | +10 stop | HYPE | UP | 0.59 | 0.72 | 0.98 |
| 12-10 00:36 | +20 | HYPE | UP | 0.59 | 0.86 | 2.44 |
| 12-10 00:36 | +15 | HYPE | UP | 0.59 | 0.74 | 1.19 |
| 12-10 00:36 | +10 | HYPE | UP | 0.59 | 0.72 | 0.98 |

# Range-Scalp Bot

*Updated Sun Dec 20 17:43 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 93528 | 81572 | 11956 (246) | 0 | $-25170.95 | -4.3% |
| **+10¢** | 69338 | 55345 | 13993 (303) | 1 | $-23830.80 | -5.5% |
| **+15¢** | 58032 | 42979 | 15053 (385) | 2 | $-21383.75 | -5.9% |
| **+20¢** | 51615 | 35796 | 15819 (470) | 3 | $-19229.71 | -5.9% |
| **+10¢ (15¢ stop)** | 113059 | 112732 | 327 (197) | 0 | $-40887.50 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-20 17:42 | +10 stop | ETH | DOWN | 0.44 | 0.54 | 0.64 |
| 12-20 17:42 | +20 | ETH | DOWN | 0.44 | open |  |
| 12-20 17:42 | +15 | ETH | DOWN | 0.43 | open |  |
| 12-20 17:38 | +10 stop | BTC | DOWN | 0.65 | 0.79 | 1.12 |
| 12-20 17:38 | +20 | BTC | DOWN | 0.65 | open |  |
| 12-20 17:38 | +15 | BTC | DOWN | 0.65 | 0.82 | 1.43 |
| 12-20 17:38 | +10 | BTC | DOWN | 0.65 | 0.79 | 1.12 |
| 12-20 17:38 | +5 | BTC | DOWN | 0.65 | 0.70 | 0.19 |
| 12-20 17:38 | +10 stop | DOGE | DOWN | 0.58 | 0.74 | 1.28 |
| 12-20 17:38 | +10 | DOGE | DOWN | 0.58 | 0.74 | 1.28 |
| 12-20 17:38 | +5 | DOGE | DOWN | 0.58 | 0.66 | 0.46 |
| 12-20 17:35 | +5 | NEAR | DOWN | 0.64 | 0.69 | 0.18 |
| 12-20 17:34 | +15 | ETH | DOWN | 0.62 | 0.77 | 1.20 |
| 12-20 17:33 | +10 stop | BTC | DOWN | 0.69 | 0.80 | 0.83 |
| 12-20 17:33 | +10 | BTC | DOWN | 0.69 | 0.80 | 0.83 |
| 12-20 17:33 | +10 stop | NEAR | DOWN | 0.63 | 0.77 | 1.10 |
| 12-20 17:33 | +10 | NEAR | DOWN | 0.63 | 0.77 | 1.10 |
| 12-20 17:33 | +10 stop | ETH | DOWN | 0.65 | 0.77 | 0.91 |
| 12-20 17:33 | +5 | DOGE | DOWN | 0.67 | 0.74 | 0.40 |
| 12-20 17:33 | +5 | BTC | DOWN | 0.65 | 0.70 | 0.19 |
| 12-20 17:32 | +5 | DOGE | DOWN | 0.56 | 0.63 | 0.35 |
| 12-20 17:32 | +10 stop | HYPE | DOWN | 0.66 | 0.80 | 1.12 |
| 12-20 17:32 | +5 | NEAR | DOWN | 0.61 | 0.66 | 0.17 |
| 12-20 17:32 | +5 | HYPE | DOWN | 0.66 | 0.71 | 0.19 |
| 12-20 17:32 | +10 stop | ETH | UP | 0.59 | 0.44 | -1.85 |
| 12-20 17:32 | +10 | ETH | UP | 0.61 | 0.86 | 2.24 |
| 12-20 17:32 | +5 | ETH | UP | 0.61 | 0.86 | 2.24 |
| 12-20 17:31 | +5 | XRP | DOWN | 0.61 | 0.68 | 0.37 |
| 12-20 17:31 | +15 | XRP | DOWN | 0.60 | 0.75 | 1.19 |
| 12-20 17:31 | +10 stop | BTC | DOWN | 0.55 | 0.68 | 0.96 |
| 12-20 17:31 | +20 | BTC | DOWN | 0.55 | 0.80 | 2.20 |
| 12-20 17:31 | +15 | BTC | DOWN | 0.55 | 0.70 | 1.17 |
| 12-20 17:31 | +10 | BTC | DOWN | 0.55 | 0.68 | 0.96 |
| 12-20 17:31 | +5 | BTC | DOWN | 0.55 | 0.60 | 0.15 |
| 12-20 17:31 | +10 stop | XRP | DOWN | 0.58 | 0.68 | 0.66 |
| 12-20 17:31 | +10 | XRP | DOWN | 0.58 | 0.68 | 0.66 |
| 12-20 17:31 | +10 stop | ZEC | DOWN | 0.63 | 0.81 | 1.52 |
| 12-20 17:31 | +20 | ZEC | DOWN | 0.63 | 0.86 | 2.04 |
| 12-20 17:31 | +15 | ZEC | DOWN | 0.63 | 0.81 | 1.52 |
| 12-20 17:31 | +10 | ZEC | DOWN | 0.63 | 0.81 | 1.52 |

# Range-Scalp Bot

*Updated Sun Dec 13 08:14 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 85531 | 74597 | 10934 (214) | 2 | $-23134.50 | -4.3% |
| **+10¢** | 63511 | 50717 | 12794 (267) | 3 | $-21832.75 | -5.5% |
| **+15¢** | 53150 | 39374 | 13776 (336) | 3 | $-19755.91 | -5.9% |
| **+20¢** | 47289 | 32797 | 14492 (411) | 3 | $-17904.80 | -6.0% |
| **+10¢ (15¢ stop)** | 103727 | 103441 | 286 (174) | 0 | $-38106.76 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-13 08:12 | +5 | XRP | DOWN | 0.35 | 0.54 | 1.56 |
| 12-13 08:12 | +10 | DOGE | DOWN | 0.63 | open |  |
| 12-13 08:12 | +5 | DOGE | DOWN | 0.63 | open |  |
| 12-13 08:12 | +5 | XRP | DOWN | 0.59 | 0.65 | 0.27 |
| 12-13 08:12 | +10 stop | XRP | DOWN | 0.60 | 0.33 | -3.03 |
| 12-13 08:12 | +20 | XRP | DOWN | 0.61 | open |  |
| 12-13 08:12 | +15 | XRP | DOWN | 0.61 | open |  |
| 12-13 08:12 | +10 | XRP | DOWN | 0.61 | open |  |
| 12-13 08:11 | +10 stop | NEAR | DOWN | 0.55 | 0.38 | -2.05 |
| 12-13 08:11 | +10 stop | DOGE | DOWN | 0.69 | 0.50 | -2.23 |
| 12-13 08:10 | +10 stop | NEAR | UP | 0.50 | 0.62 | 0.85 |
| 12-13 08:10 | +10 stop | HYPE | DOWN | 0.55 | 0.69 | 1.07 |
| 12-13 08:10 | +10 stop | ZEC | DOWN | 0.69 | 0.87 | 1.57 |
| 12-13 08:10 | +20 | ZEC | DOWN | 0.69 | 0.96 | 2.49 |
| 12-13 08:10 | +15 | ZEC | DOWN | 0.69 | 0.87 | 1.57 |
| 12-13 08:10 | +10 | ZEC | DOWN | 0.69 | 0.87 | 1.57 |
| 12-13 08:10 | +5 | ZEC | DOWN | 0.69 | 0.78 | 0.62 |
| 12-13 08:10 | +10 stop | HYPE | DOWN | 0.49 | 0.65 | 1.26 |
| 12-13 08:08 | +10 stop | NEAR | UP | 0.69 | 0.89 | 1.73 |
| 12-13 08:08 | +10 stop | SOL | UP | 0.62 | 0.75 | 0.99 |
| 12-13 08:08 | +10 stop | XRP | UP | 0.67 | 0.77 | 0.71 |
| 12-13 08:07 | +10 stop | BNB | UP | 0.63 | 0.23 | -4.30 |
| 12-13 08:07 | +10 stop | DOGE | DOWN | 0.54 | 0.28 | -2.93 |
| 12-13 08:07 | +10 stop | HYPE | DOWN | 0.64 | 0.77 | 1.00 |
| 12-13 08:07 | +10 stop | NEAR | UP | 0.58 | 0.68 | 0.66 |
| 12-13 08:06 | +5 | ETH | DOWN | 0.68 | 0.93 | 2.31 |
| 12-13 08:06 | +15 | XRP | UP | 0.71 | 0.87 | 1.37 |
| 12-13 08:06 | +10 | XRP | UP | 0.71 | 0.87 | 1.37 |
| 12-13 08:06 | +10 stop | DOGE | UP | 0.67 | 0.47 | -2.34 |
| 12-13 08:06 | +10 stop | ZEC | DOWN | 0.71 | 0.83 | 0.98 |
| 12-13 08:05 | +10 stop | BNB | UP | 0.60 | 0.70 | 0.68 |
| 12-13 08:05 | +5 | ETH | DOWN | 0.64 | 0.74 | 0.69 |
| 12-13 08:05 | +10 stop | HYPE | DOWN | 0.64 | 0.84 | 1.73 |
| 12-13 08:04 | +10 stop | NEAR | DOWN | 0.59 | 0.40 | -2.20 |
| 12-13 08:04 | +10 stop | SOL | UP | 0.61 | 0.43 | -2.15 |
| 12-13 08:03 | +10 stop | NEAR | DOWN | 0.68 | 0.52 | -1.91 |
| 12-13 08:03 | +10 stop | XRP | UP | 0.65 | 0.75 | 0.70 |
| 12-13 08:03 | +5 | ETH | DOWN | 0.64 | 0.69 | 0.18 |
| 12-13 08:03 | +10 stop | DOGE | DOWN | 0.63 | 0.39 | -2.78 |
| 12-13 08:03 | +20 | DOGE | DOWN | 0.63 | open |  |

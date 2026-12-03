# Range-Scalp Bot

*Updated Thu Dec 03 22:24 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 78100 | 68111 | 9989 (176) | 5 | $-21252.17 | -4.3% |
| **+10¢** | 58102 | 46418 | 11684 (223) | 6 | $-20024.80 | -5.5% |
| **+15¢** | 48666 | 36084 | 12582 (284) | 6 | $-18040.49 | -5.9% |
| **+20¢** | 43305 | 30064 | 13241 (355) | 6 | $-16372.26 | -6.0% |
| **+10¢ (15¢ stop)** | 95099 | 94866 | 233 (138) | 5 | $-35409.72 | -6.0% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-03 22:24 | +10 stop | DOGE | UP | 0.62 | open |  |
| 12-03 22:24 | +20 | DOGE | UP | 0.62 | open |  |
| 12-03 22:24 | +15 | DOGE | UP | 0.62 | open |  |
| 12-03 22:24 | +10 | DOGE | UP | 0.64 | open |  |
| 12-03 22:24 | +5 | DOGE | UP | 0.64 | open |  |
| 12-03 22:24 | +10 stop | ETH | UP | 0.65 | open |  |
| 12-03 22:24 | +10 | ETH | UP | 0.65 | open |  |
| 12-03 22:24 | +5 | ETH | UP | 0.65 | open |  |
| 12-03 22:24 | +10 stop | BNB | UP | 0.67 | open |  |
| 12-03 22:24 | +20 | BNB | UP | 0.67 | open |  |
| 12-03 22:24 | +15 | BNB | UP | 0.67 | open |  |
| 12-03 22:24 | +10 | BNB | UP | 0.67 | open |  |
| 12-03 22:24 | +5 | BNB | UP | 0.67 | open |  |
| 12-03 22:24 | +10 stop | ZEC | DOWN | 0.63 | open |  |
| 12-03 22:23 | +10 stop | HYPE | UP | 0.70 | 0.54 | -1.93 |
| 12-03 22:23 | +20 | HYPE | UP | 0.70 | open |  |
| 12-03 22:23 | +10 | HYPE | UP | 0.70 | open |  |
| 12-03 22:22 | +15 | HYPE | UP | 0.67 | open |  |
| 12-03 22:22 | +10 stop | NEAR | UP | 0.68 | open |  |
| 12-03 22:21 | +10 stop | NEAR | DOWN | 0.55 | 0.40 | -1.85 |
| 12-03 22:19 | +10 stop | ETH | UP | 0.71 | 0.81 | 0.74 |
| 12-03 22:19 | +20 | ETH | UP | 0.71 | open |  |
| 12-03 22:19 | +15 | ETH | UP | 0.71 | open |  |
| 12-03 22:19 | +10 | ETH | UP | 0.71 | 0.81 | 0.74 |
| 12-03 22:19 | +5 | ETH | UP | 0.71 | 0.77 | 0.32 |
| 12-03 22:19 | +10 stop | BTC | UP | 0.65 | 0.82 | 1.43 |
| 12-03 22:19 | +10 | BTC | UP | 0.64 | 0.82 | 1.52 |
| 12-03 22:19 | +5 | BTC | UP | 0.64 | 0.69 | 0.18 |
| 12-03 22:19 | +5 | SOL | UP | 0.67 | 0.72 | 0.19 |
| 12-03 22:18 | +10 stop | XRP | UP | 0.64 | 0.81 | 1.42 |
| 12-03 22:18 | +20 | XRP | UP | 0.64 | 0.84 | 1.73 |
| 12-03 22:18 | +15 | XRP | UP | 0.64 | 0.81 | 1.42 |
| 12-03 22:18 | +10 | XRP | UP | 0.64 | 0.81 | 1.42 |
| 12-03 22:18 | +5 | XRP | UP | 0.64 | 0.71 | 0.38 |
| 12-03 22:18 | +10 stop | HYPE | UP | 0.56 | 0.67 | 0.79 |
| 12-03 22:18 | +10 | HYPE | UP | 0.56 | 0.67 | 0.79 |
| 12-03 22:18 | +10 stop | BNB | UP | 0.67 | 0.79 | 0.97 |
| 12-03 22:18 | +10 | BNB | UP | 0.66 | 0.79 | 1.03 |
| 12-03 22:18 | +10 stop | NEAR | UP | 0.62 | 0.46 | -1.95 |
| 12-03 22:18 | +10 stop | DOGE | UP | 0.64 | 0.77 | 1.00 |

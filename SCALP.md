# Range-Scalp Bot

*Updated Thu Dec 31 13:23 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 108224 | 94424 | 13800 (284) | 7 | $-29031.18 | -4.3% |
| **+10¢** | 80001 | 63822 | 16179 (354) | 8 | $-27668.92 | -5.5% |
| **+15¢** | 66899 | 49508 | 17391 (446) | 8 | $-24811.02 | -5.9% |
| **+20¢** | 59524 | 41233 | 18291 (548) | 8 | $-22306.22 | -6.0% |
| **+10¢ (15¢ stop)** | 130085 | 129695 | 390 (235) | 4 | $-45924.35 | -5.6% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-31 13:22 | +5 | SOL | DOWN | 0.69 | open |  |
| 12-31 13:22 | +10 stop | ETH | DOWN | 0.65 | open |  |
| 12-31 13:22 | +10 stop | SOL | DOWN | 0.64 | open |  |
| 12-31 13:22 | +20 | SOL | DOWN | 0.64 | open |  |
| 12-31 13:22 | +15 | SOL | DOWN | 0.63 | open |  |
| 12-31 13:22 | +10 | SOL | DOWN | 0.63 | open |  |
| 12-31 13:22 | +5 | SOL | DOWN | 0.63 | 0.69 | 0.28 |
| 12-31 13:21 | +10 stop | DOGE | DOWN | 0.70 | open |  |
| 12-31 13:21 | +10 stop | BTC | UP | 0.53 | open |  |
| 12-31 13:21 | +10 stop | NEAR | DOWN | 0.65 | 0.76 | 0.81 |
| 12-31 13:21 | +10 stop | ETH | DOWN | 0.55 | 0.65 | 0.66 |
| 12-31 13:21 | +5 | HYPE | DOWN | 0.64 | 0.73 | 0.59 |
| 12-31 13:20 | +10 stop | DOGE | DOWN | 0.70 | 0.55 | -1.83 |
| 12-31 13:20 | +10 stop | ZEC | DOWN | 0.62 | 0.46 | -1.95 |
| 12-31 13:20 | +10 stop | BTC | DOWN | 0.61 | 0.45 | -1.95 |
| 12-31 13:19 | +10 stop | HYPE | DOWN | 0.55 | 0.68 | 0.96 |
| 12-31 13:19 | +5 | HYPE | DOWN | 0.56 | 0.62 | 0.25 |
| 12-31 13:19 | +10 stop | DOGE | DOWN | 0.57 | 0.70 | 0.97 |
| 12-31 13:19 | +10 stop | ETH | DOWN | 0.61 | 0.73 | 0.89 |
| 12-31 13:19 | +10 stop | NEAR | DOWN | 0.70 | 0.80 | 0.73 |
| 12-31 13:18 | +10 stop | ZEC | DOWN | 0.60 | 0.70 | 0.68 |
| 12-31 13:18 | +10 stop | XRP | UP | 0.70 | 0.54 | -1.93 |
| 12-31 13:18 | +20 | XRP | UP | 0.70 | open |  |
| 12-31 13:18 | +15 | XRP | UP | 0.70 | open |  |
| 12-31 13:18 | +10 | XRP | UP | 0.70 | open |  |
| 12-31 13:18 | +5 | XRP | UP | 0.70 | open |  |
| 12-31 13:17 | +10 stop | BNB | DOWN | 0.61 | 0.72 | 0.78 |
| 12-31 13:17 | +20 | BNB | DOWN | 0.61 | 0.82 | 1.82 |
| 12-31 13:17 | +15 | BNB | DOWN | 0.61 | 0.77 | 1.30 |
| 12-31 13:17 | +10 | BNB | DOWN | 0.61 | 0.72 | 0.78 |
| 12-31 13:17 | +5 | BNB | DOWN | 0.61 | 0.66 | 0.17 |
| 12-31 13:17 | +10 stop | NEAR | UP | 0.60 | 0.35 | -2.83 |
| 12-31 13:17 | +20 | NEAR | UP | 0.60 | open |  |
| 12-31 13:17 | +15 | NEAR | UP | 0.60 | open |  |
| 12-31 13:17 | +10 | NEAR | UP | 0.60 | open |  |
| 12-31 13:17 | +5 | NEAR | UP | 0.60 | open |  |
| 12-31 13:17 | +10 stop | BTC | UP | 0.61 | 0.39 | -2.54 |
| 12-31 13:17 | +10 | BTC | UP | 0.61 | open |  |
| 12-31 13:17 | +5 | BTC | UP | 0.61 | open |  |
| 12-31 13:17 | +5 | DOGE | UP | 0.63 | open |  |

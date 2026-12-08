# Range-Scalp Bot

*Updated Tue Dec 08 23:16 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 82822 | 72219 | 10603 (197) | 1 | $-22581.72 | -4.3% |
| **+10¢** | 61539 | 49121 | 12418 (245) | 2 | $-21453.78 | -5.5% |
| **+15¢** | 51538 | 38175 | 13363 (310) | 2 | $-19374.89 | -6.0% |
| **+20¢** | 45882 | 31825 | 14057 (385) | 2 | $-17536.88 | -6.1% |
| **+10¢ (15¢ stop)** | 100589 | 100326 | 263 (157) | 2 | $-37247.01 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-08 23:16 | +10 stop | SOL | DOWN | 0.57 | open |  |
| 12-08 23:16 | +20 | SOL | DOWN | 0.57 | open |  |
| 12-08 23:16 | +15 | SOL | DOWN | 0.57 | open |  |
| 12-08 23:16 | +10 | SOL | DOWN | 0.57 | open |  |
| 12-08 23:16 | +5 | SOL | DOWN | 0.57 | open |  |
| 12-08 23:15 | +10 stop | DOGE | DOWN | 0.49 | open |  |
| 12-08 23:15 | +20 | DOGE | DOWN | 0.48 | open |  |
| 12-08 23:15 | +15 | DOGE | DOWN | 0.48 | open |  |
| 12-08 23:15 | +10 | DOGE | DOWN | 0.48 | open |  |
| 12-08 23:15 | +5 | DOGE | DOWN | 0.48 | 0.55 | 0.34 |
| 12-08 23:12 | +10 stop | XRP | DOWN | 0.68 | 0.80 | 0.92 |
| 12-08 23:12 | +20 | XRP | DOWN | 0.67 | 0.88 | 1.86 |
| 12-08 23:12 | +15 | XRP | DOWN | 0.68 | 0.88 | 1.76 |
| 12-08 23:12 | +10 | XRP | DOWN | 0.70 | 0.80 | 0.73 |
| 12-08 23:12 | +5 | XRP | DOWN | 0.70 | 0.80 | 0.73 |
| 12-08 23:10 | +5 | ZEC | UP | 0.70 | 0.80 | 0.73 |
| 12-08 23:10 | +10 stop | HYPE | DOWN | 0.50 | 0.31 | -2.22 |
| 12-08 23:10 | +10 | HYPE | DOWN | 0.50 | yes | -5.17 |
| 12-08 23:10 | +10 stop | ZEC | UP | 0.53 | 0.69 | 1.27 |
| 12-08 23:10 | +20 | ZEC | UP | 0.53 | 0.80 | 2.40 |
| 12-08 23:10 | +15 | ZEC | UP | 0.53 | 0.69 | 1.27 |
| 12-08 23:10 | +10 | ZEC | UP | 0.53 | 0.69 | 1.27 |
| 12-08 23:10 | +5 | ZEC | UP | 0.53 | 0.62 | 0.55 |
| 12-08 23:09 | +10 stop | NEAR | DOWN | 0.69 | 0.37 | -3.55 |
| 12-08 23:06 | +10 stop | ZEC | DOWN | 0.69 | 0.84 | 1.25 |
| 12-08 23:06 | +10 stop | NEAR | UP | 0.58 | 0.39 | -2.25 |
| 12-08 23:06 | +15 | NEAR | UP | 0.58 | 0.78 | 1.69 |
| 12-08 23:06 | +10 | NEAR | UP | 0.58 | 0.70 | 0.87 |
| 12-08 23:06 | +5 | NEAR | UP | 0.58 | 0.70 | 0.87 |
| 12-08 23:05 | +10 stop | ZEC | UP | 0.58 | 0.42 | -1.96 |
| 12-08 23:05 | +10 stop | BNB | DOWN | 0.56 | 0.78 | 1.94 |
| 12-08 23:04 | +10 stop | SOL | UP | 0.53 | 0.32 | -2.44 |
| 12-08 23:04 | +10 stop | BTC | UP | 0.63 | 0.47 | -1.95 |
| 12-08 23:04 | +5 | NEAR | UP | 0.66 | 0.77 | 0.81 |
| 12-08 23:04 | +5 | HYPE | UP | 0.68 | 0.85 | 1.45 |
| 12-08 23:04 | +10 stop | ETH | UP | 0.70 | 0.30 | -4.30 |
| 12-08 23:02 | +10 stop | BNB | DOWN | 0.65 | 0.44 | -2.44 |
| 12-08 23:02 | +20 | BNB | DOWN | 0.65 | 0.88 | 2.06 |
| 12-08 23:02 | +15 | BNB | DOWN | 0.65 | 0.84 | 1.64 |
| 12-08 23:02 | +10 | BNB | DOWN | 0.65 | 0.78 | 1.01 |

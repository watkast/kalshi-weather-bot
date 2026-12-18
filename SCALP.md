# Range-Scalp Bot

*Updated Fri Dec 18 17:04 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 90209 | 78696 | 11513 (233) | 2 | $-24187.97 | -4.3% |
| **+10¢** | 66905 | 53444 | 13461 (289) | 5 | $-22705.84 | -5.4% |
| **+15¢** | 56018 | 41537 | 14481 (366) | 4 | $-20332.53 | -5.8% |
| **+20¢** | 49843 | 34616 | 15227 (449) | 6 | $-18240.90 | -5.8% |
| **+10¢ (15¢ stop)** | 109119 | 108812 | 307 (187) | 5 | $-39542.25 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-18 17:04 | +10 stop | HYPE | UP | 0.55 | open |  |
| 12-18 17:03 | +10 stop | BNB | UP | 0.66 | open |  |
| 12-18 17:03 | +10 | BNB | UP | 0.66 | open |  |
| 12-18 17:03 | +5 | BNB | UP | 0.66 | 0.72 | 0.30 |
| 12-18 17:03 | +10 stop | BTC | UP | 0.63 | open |  |
| 12-18 17:03 | +10 | BTC | UP | 0.62 | open |  |
| 12-18 17:03 | +5 | ETH | UP | 0.69 | open |  |
| 12-18 17:03 | +10 stop | SOL | UP | 0.68 | open |  |
| 12-18 17:03 | +20 | SOL | UP | 0.68 | open |  |
| 12-18 17:03 | +15 | SOL | UP | 0.68 | open |  |
| 12-18 17:03 | +10 | SOL | UP | 0.68 | open |  |
| 12-18 17:03 | +5 | SOL | UP | 0.68 | 0.74 | 0.30 |
| 12-18 17:02 | +5 | BTC | UP | 0.58 | 0.65 | 0.36 |
| 12-18 17:02 | +10 stop | HYPE | DOWN | 0.67 | 0.51 | -1.89 |
| 12-18 17:02 | +20 | HYPE | DOWN | 0.66 | open |  |
| 12-18 17:02 | +15 | HYPE | DOWN | 0.66 | open |  |
| 12-18 17:02 | +10 | HYPE | DOWN | 0.66 | open |  |
| 12-18 17:02 | +5 | HYPE | DOWN | 0.66 | open |  |
| 12-18 17:02 | +20 | DOGE | UP | 0.69 | open |  |
| 12-18 17:02 | +15 | DOGE | UP | 0.69 | open |  |
| 12-18 17:02 | +10 | DOGE | UP | 0.69 | open |  |
| 12-18 17:02 | +5 | DOGE | UP | 0.69 | 0.74 | 0.21 |
| 12-18 17:01 | +10 stop | BNB | UP | 0.51 | 0.61 | 0.65 |
| 12-18 17:01 | +20 | BNB | UP | 0.51 | 0.72 | 1.77 |
| 12-18 17:01 | +15 | BNB | UP | 0.51 | 0.68 | 1.36 |
| 12-18 17:01 | +10 | BNB | UP | 0.51 | 0.61 | 0.65 |
| 12-18 17:01 | +5 | BNB | UP | 0.51 | 0.61 | 0.65 |
| 12-18 17:01 | +10 stop | BTC | UP | 0.50 | 0.61 | 0.75 |
| 12-18 17:01 | +20 | BTC | UP | 0.50 | 0.71 | 1.77 |
| 12-18 17:01 | +15 | BTC | UP | 0.49 | 0.65 | 1.26 |
| 12-18 17:01 | +10 | BTC | UP | 0.49 | 0.61 | 0.85 |
| 12-18 17:01 | +5 | BTC | UP | 0.49 | 0.56 | 0.34 |
| 12-18 17:01 | +10 stop | ZEC | UP | 0.61 | 0.72 | 0.78 |
| 12-18 17:01 | +20 | ZEC | UP | 0.61 | open |  |
| 12-18 17:01 | +15 | ZEC | UP | 0.61 | 0.77 | 1.30 |
| 12-18 17:01 | +10 | ZEC | UP | 0.61 | 0.72 | 0.78 |
| 12-18 17:01 | +5 | ZEC | UP | 0.61 | 0.67 | 0.27 |
| 12-18 17:01 | +10 stop | XRP | UP | 0.61 | 0.71 | 0.68 |
| 12-18 17:01 | +20 | XRP | UP | 0.64 | open |  |
| 12-18 17:01 | +15 | XRP | UP | 0.64 | 0.79 | 1.21 |

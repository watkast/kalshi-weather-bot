# Range-Scalp Bot

*Updated Wed Dec 30 16:10 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 107060 | 93413 | 13647 (282) | 5 | $-28667.04 | -4.3% |
| **+10¢** | 79142 | 63140 | 16002 (351) | 6 | $-27339.49 | -5.5% |
| **+15¢** | 66184 | 48982 | 17202 (441) | 4 | $-24516.19 | -5.9% |
| **+20¢** | 58898 | 40809 | 18089 (543) | 5 | $-22015.93 | -6.0% |
| **+10¢ (15¢ stop)** | 128741 | 128354 | 387 (232) | 2 | $-45496.96 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-30 16:09 | +5 | BNB | UP | 0.60 | open |  |
| 12-30 16:09 | +5 | BNB | UP | 0.58 | 0.63 | 0.15 |
| 12-30 16:08 | +10 | BTC | DOWN | 0.68 | open |  |
| 12-30 16:08 | +10 stop | BTC | DOWN | 0.63 | open |  |
| 12-30 16:08 | +10 stop | HYPE | UP | 0.65 | 0.50 | -1.84 |
| 12-30 16:08 | +20 | HYPE | UP | 0.65 | open |  |
| 12-30 16:08 | +15 | HYPE | UP | 0.65 | open |  |
| 12-30 16:08 | +10 | HYPE | UP | 0.66 | open |  |
| 12-30 16:08 | +5 | HYPE | UP | 0.66 | open |  |
| 12-30 16:08 | +10 | ETH | DOWN | 0.68 | open |  |
| 12-30 16:08 | +5 | ZEC | UP | 0.50 | 0.61 | 0.75 |
| 12-30 16:07 | +10 stop | ETH | DOWN | 0.62 | 0.73 | 0.79 |
| 12-30 16:07 | +10 stop | BNB | UP | 0.58 | open |  |
| 12-30 16:07 | +10 | BNB | UP | 0.58 | open |  |
| 12-30 16:07 | +5 | BNB | UP | 0.58 | 0.63 | 0.15 |
| 12-30 16:06 | +10 stop | XRP | UP | 0.53 | 0.34 | -2.24 |
| 12-30 16:06 | +5 | NEAR | UP | 0.65 | open |  |
| 12-30 16:06 | +10 stop | ZEC | UP | 0.68 | 0.40 | -3.12 |
| 12-30 16:06 | +15 | ZEC | UP | 0.68 | open |  |
| 12-30 16:06 | +10 | ZEC | UP | 0.67 | open |  |
| 12-30 16:06 | +5 | ZEC | UP | 0.68 | 0.74 | 0.31 |
| 12-30 16:06 | +5 | SOL | DOWN | 0.66 | 0.78 | 0.91 |
| 12-30 16:06 | +10 stop | NEAR | UP | 0.60 | 0.39 | -2.44 |
| 12-30 16:06 | +5 | NEAR | UP | 0.60 | 0.65 | 0.17 |
| 12-30 16:06 | +5 | BTC | UP | 0.63 | open |  |
| 12-30 16:05 | +10 stop | DOGE | UP | 0.45 | 0.29 | -1.93 |
| 12-30 16:05 | +10 stop | BTC | UP | 0.59 | 0.37 | -2.54 |
| 12-30 16:05 | +5 | BTC | UP | 0.59 | 0.64 | 0.16 |
| 12-30 16:05 | +10 stop | ETH | UP | 0.58 | 0.40 | -2.15 |
| 12-30 16:05 | +10 stop | SOL | UP | 0.38 | 0.21 | -1.99 |
| 12-30 16:05 | +5 | ETH | UP | 0.64 | open |  |
| 12-30 16:05 | +10 stop | NEAR | UP | 0.65 | 0.79 | 1.12 |
| 12-30 16:04 | +5 | DOGE | DOWN | 0.53 | 0.70 | 1.37 |
| 12-30 16:04 | +10 stop | XRP | DOWN | 0.54 | 0.39 | -1.85 |
| 12-30 16:04 | +5 | ETH | DOWN | 0.51 | 0.60 | 0.55 |
| 12-30 16:04 | +10 stop | SOL | DOWN | 0.65 | 0.42 | -2.64 |
| 12-30 16:04 | +5 | ZEC | UP | 0.65 | 0.73 | 0.50 |
| 12-30 16:04 | +10 stop | BTC | UP | 0.51 | 0.67 | 1.26 |
| 12-30 16:04 | +10 stop | HYPE | UP | 0.64 | 0.76 | 0.90 |
| 12-30 16:04 | +10 | HYPE | UP | 0.64 | 0.76 | 0.90 |

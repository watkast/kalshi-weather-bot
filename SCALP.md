# Range-Scalp Bot

*Updated Sat Dec 12 00:10 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 84579 | 73772 | 10807 (212) | 6 | $-22845.22 | -4.3% |
| **+10¢** | 62805 | 50154 | 12651 (265) | 6 | $-21579.96 | -5.5% |
| **+15¢** | 52572 | 38944 | 13628 (331) | 6 | $-19577.30 | -5.9% |
| **+20¢** | 46791 | 32460 | 14331 (408) | 6 | $-17653.67 | -6.0% |
| **+10¢ (15¢ stop)** | 102605 | 102322 | 283 (172) | 0 | $-37755.47 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-12 00:05 | +5 | SOL | UP | 0.61 | 0.86 | 2.24 |
| 12-12 00:05 | +10 stop | NEAR | UP | 0.64 | 0.85 | 1.84 |
| 12-12 00:05 | +10 stop | HYPE | UP | 0.62 | 0.87 | 2.25 |
| 12-12 00:04 | +10 stop | ETH | UP | 0.58 | 0.90 | 2.96 |
| 12-12 00:04 | +5 | SOL | UP | 0.60 | 0.66 | 0.27 |
| 12-12 00:04 | +5 | ZEC | DOWN | 0.66 | open |  |
| 12-12 00:04 | +5 | DOGE | UP | 0.63 | 0.73 | 0.69 |
| 12-12 00:04 | +10 stop | BTC | UP | 0.67 | 0.91 | 2.20 |
| 12-12 00:04 | +10 stop | XRP | UP | 0.52 | 0.62 | 0.65 |
| 12-12 00:04 | +5 | NEAR | DOWN | 0.57 | open |  |
| 12-12 00:03 | +5 | HYPE | DOWN | 0.65 | open |  |
| 12-12 00:02 | +5 | NEAR | DOWN | 0.50 | 0.58 | 0.44 |
| 12-12 00:02 | +10 stop | ETH | DOWN | 0.56 | 0.38 | -2.15 |
| 12-12 00:02 | +20 | ETH | DOWN | 0.56 | open |  |
| 12-12 00:02 | +15 | ETH | DOWN | 0.56 | open |  |
| 12-12 00:02 | +10 | ETH | DOWN | 0.56 | open |  |
| 12-12 00:02 | +5 | ETH | DOWN | 0.56 | open |  |
| 12-12 00:02 | +10 stop | XRP | DOWN | 0.56 | 0.40 | -1.95 |
| 12-12 00:02 | +10 stop | HYPE | DOWN | 0.63 | 0.45 | -2.15 |
| 12-12 00:02 | +20 | HYPE | DOWN | 0.63 | open |  |
| 12-12 00:02 | +15 | HYPE | DOWN | 0.63 | open |  |
| 12-12 00:02 | +10 | HYPE | DOWN | 0.64 | open |  |
| 12-12 00:02 | +5 | HYPE | DOWN | 0.64 | 0.69 | 0.18 |
| 12-12 00:01 | +10 stop | SOL | UP | 0.63 | 0.86 | 2.04 |
| 12-12 00:01 | +20 | SOL | UP | 0.63 | 0.86 | 2.04 |
| 12-12 00:01 | +15 | SOL | UP | 0.63 | 0.86 | 2.04 |
| 12-12 00:01 | +10 | SOL | UP | 0.63 | 0.86 | 2.04 |
| 12-12 00:01 | +5 | SOL | UP | 0.62 | 0.68 | 0.27 |
| 12-12 00:01 | +10 stop | ZEC | DOWN | 0.61 | 0.23 | -4.10 |
| 12-12 00:01 | +20 | ZEC | DOWN | 0.61 | open |  |
| 12-12 00:01 | +15 | ZEC | DOWN | 0.61 | open |  |
| 12-12 00:01 | +10 | ZEC | DOWN | 0.61 | open |  |
| 12-12 00:01 | +5 | ZEC | DOWN | 0.60 | 0.66 | 0.23 |
| 12-12 00:01 | +10 stop | DOGE | UP | 0.60 | 0.73 | 0.99 |
| 12-12 00:01 | +20 | DOGE | UP | 0.60 | 0.92 | 2.97 |
| 12-12 00:01 | +15 | DOGE | UP | 0.60 | 0.92 | 2.97 |
| 12-12 00:01 | +10 | DOGE | UP | 0.60 | 0.73 | 1.00 |
| 12-12 00:01 | +5 | DOGE | UP | 0.60 | 0.66 | 0.28 |
| 12-12 00:01 | +10 stop | BTC | DOWN | 0.63 | 0.45 | -2.15 |
| 12-12 00:01 | +20 | BTC | DOWN | 0.63 | open |  |

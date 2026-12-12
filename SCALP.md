# Range-Scalp Bot

*Updated Sat Dec 12 15:20 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 85004 | 74140 | 10864 (212) | 6 | $-22992.07 | -4.3% |
| **+10¢** | 63116 | 50400 | 12716 (265) | 6 | $-21721.10 | -5.5% |
| **+15¢** | 52827 | 39135 | 13692 (331) | 7 | $-19662.14 | -5.9% |
| **+20¢** | 47012 | 32611 | 14401 (408) | 8 | $-17768.28 | -6.0% |
| **+10¢ (15¢ stop)** | 103087 | 102804 | 283 (172) | 4 | $-37861.49 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-12 15:20 | +5 | ETH | DOWN | 0.58 | open |  |
| 12-12 15:19 | +10 stop | ETH | DOWN | 0.64 | open |  |
| 12-12 15:19 | +15 | ETH | DOWN | 0.64 | open |  |
| 12-12 15:19 | +10 | ETH | DOWN | 0.64 | open |  |
| 12-12 15:19 | +5 | ETH | DOWN | 0.64 | 0.69 | 0.18 |
| 12-12 15:18 | +15 | BTC | DOWN | 0.65 | open |  |
| 12-12 15:18 | +10 stop | BNB | DOWN | 0.68 | open |  |
| 12-12 15:18 | +10 | BNB | DOWN | 0.70 | open |  |
| 12-12 15:18 | +10 stop | BTC | DOWN | 0.64 | open |  |
| 12-12 15:18 | +10 | BTC | DOWN | 0.64 | open |  |
| 12-12 15:18 | +5 | BTC | DOWN | 0.70 | open |  |
| 12-12 15:18 | +5 | BNB | DOWN | 0.71 | open |  |
| 12-12 15:17 | +10 stop | SOL | DOWN | 0.66 | 0.77 | 0.81 |
| 12-12 15:17 | +5 | SOL | DOWN | 0.66 | 0.71 | 0.19 |
| 12-12 15:17 | +5 | ETH | DOWN | 0.62 | 0.72 | 0.68 |
| 12-12 15:16 | +5 | BTC | DOWN | 0.57 | 0.62 | 0.15 |
| 12-12 15:16 | +10 stop | HYPE | DOWN | 0.63 | 0.73 | 0.69 |
| 12-12 15:16 | +20 | HYPE | DOWN | 0.63 | 0.84 | 1.83 |
| 12-12 15:16 | +15 | HYPE | DOWN | 0.63 | 0.78 | 1.20 |
| 12-12 15:16 | +10 | HYPE | DOWN | 0.63 | 0.73 | 0.69 |
| 12-12 15:16 | +5 | HYPE | DOWN | 0.63 | 0.68 | 0.17 |
| 12-12 15:15 | +10 stop | XRP | DOWN | 0.63 | open |  |
| 12-12 15:15 | +20 | XRP | DOWN | 0.63 | open |  |
| 12-12 15:15 | +15 | XRP | DOWN | 0.63 | open |  |
| 12-12 15:15 | +10 | XRP | DOWN | 0.63 | open |  |
| 12-12 15:15 | +5 | XRP | DOWN | 0.64 | open |  |
| 12-12 15:15 | +10 stop | NEAR | DOWN | 0.65 | 0.50 | -1.84 |
| 12-12 15:15 | +20 | NEAR | DOWN | 0.65 | open |  |
| 12-12 15:15 | +15 | NEAR | DOWN | 0.65 | open |  |
| 12-12 15:15 | +10 | NEAR | DOWN | 0.65 | open |  |
| 12-12 15:15 | +5 | NEAR | DOWN | 0.65 | open |  |
| 12-12 15:15 | +10 stop | ETH | DOWN | 0.56 | 0.66 | 0.66 |
| 12-12 15:15 | +20 | ETH | DOWN | 0.56 | open |  |
| 12-12 15:15 | +15 | ETH | DOWN | 0.56 | 0.72 | 1.27 |
| 12-12 15:15 | +10 | ETH | DOWN | 0.56 | 0.66 | 0.66 |
| 12-12 15:15 | +5 | ETH | DOWN | 0.56 | 0.65 | 0.56 |
| 12-12 15:15 | +10 stop | BTC | DOWN | 0.55 | 0.67 | 0.86 |
| 12-12 15:15 | +20 | BTC | DOWN | 0.53 | open |  |
| 12-12 15:15 | +15 | BTC | DOWN | 0.53 | 0.69 | 1.27 |
| 12-12 15:15 | +10 | BTC | DOWN | 0.53 | 0.67 | 1.06 |

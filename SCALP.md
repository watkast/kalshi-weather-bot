# Range-Scalp Bot

*Updated Sat Dec 12 03:04 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 84806 | 73967 | 10839 (212) | 7 | $-22930.71 | -4.3% |
| **+10¢** | 62976 | 50291 | 12685 (265) | 7 | $-21644.47 | -5.5% |
| **+15¢** | 52712 | 39053 | 13659 (331) | 7 | $-19591.90 | -5.9% |
| **+20¢** | 46912 | 32548 | 14364 (408) | 7 | $-17666.40 | -6.0% |
| **+10¢ (15¢ stop)** | 102867 | 102584 | 283 (172) | 7 | $-37801.42 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-12 03:03 | +5 | BTC | UP | 0.65 | open |  |
| 12-12 03:03 | +10 stop | ETH | UP | 0.64 | open |  |
| 12-12 03:03 | +10 | ETH | UP | 0.64 | open |  |
| 12-12 03:03 | +10 stop | NEAR | DOWN | 0.65 | open |  |
| 12-12 03:03 | +5 | BNB | UP | 0.58 | open |  |
| 12-12 03:03 | +10 stop | XRP | UP | 0.66 | open |  |
| 12-12 03:03 | +10 | XRP | UP | 0.66 | open |  |
| 12-12 03:03 | +5 | XRP | UP | 0.66 | open |  |
| 12-12 03:03 | +10 stop | BNB | UP | 0.59 | open |  |
| 12-12 03:03 | +10 stop | DOGE | UP | 0.66 | open |  |
| 12-12 03:02 | +10 stop | SOL | UP | 0.62 | open |  |
| 12-12 03:02 | +10 | SOL | UP | 0.62 | open |  |
| 12-12 03:02 | +10 | DOGE | UP | 0.64 | open |  |
| 12-12 03:02 | +5 | DOGE | UP | 0.64 | open |  |
| 12-12 03:02 | +10 stop | BTC | UP | 0.61 | open |  |
| 12-12 03:02 | +20 | BTC | UP | 0.61 | open |  |
| 12-12 03:02 | +15 | BTC | UP | 0.61 | open |  |
| 12-12 03:02 | +10 | BTC | UP | 0.59 | open |  |
| 12-12 03:02 | +5 | BTC | UP | 0.59 | 0.66 | 0.37 |
| 12-12 03:02 | +5 | BNB | UP | 0.54 | 0.63 | 0.55 |
| 12-12 03:02 | +5 | ETH | UP | 0.66 | open |  |
| 12-12 03:02 | +5 | SOL | UP | 0.69 | open |  |
| 12-12 03:02 | +10 stop | ZEC | DOWN | 0.59 | 0.74 | 1.19 |
| 12-12 03:02 | +20 | ZEC | DOWN | 0.59 | 0.79 | 1.71 |
| 12-12 03:02 | +15 | ZEC | DOWN | 0.59 | 0.74 | 1.19 |
| 12-12 03:02 | +10 | ZEC | DOWN | 0.59 | 0.74 | 1.19 |
| 12-12 03:02 | +5 | ZEC | DOWN | 0.60 | 0.74 | 1.12 |
| 12-12 03:01 | +10 stop | XRP | UP | 0.57 | 0.67 | 0.66 |
| 12-12 03:01 | +20 | XRP | UP | 0.57 | open |  |
| 12-12 03:01 | +15 | XRP | UP | 0.58 | open |  |
| 12-12 03:01 | +10 | XRP | UP | 0.57 | 0.67 | 0.66 |
| 12-12 03:01 | +5 | XRP | UP | 0.58 | 0.67 | 0.56 |
| 12-12 03:01 | +10 stop | DOGE | UP | 0.57 | 0.68 | 0.76 |
| 12-12 03:01 | +20 | DOGE | UP | 0.57 | open |  |
| 12-12 03:01 | +15 | DOGE | UP | 0.56 | open |  |
| 12-12 03:01 | +10 | DOGE | UP | 0.56 | 0.66 | 0.66 |
| 12-12 03:01 | +5 | DOGE | UP | 0.56 | 0.66 | 0.66 |
| 12-12 03:01 | +10 stop | ETH | UP | 0.57 | 0.68 | 0.76 |
| 12-12 03:01 | +20 | ETH | UP | 0.57 | open |  |
| 12-12 03:01 | +15 | ETH | UP | 0.57 | open |  |

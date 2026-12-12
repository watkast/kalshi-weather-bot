# Range-Scalp Bot

*Updated Sat Dec 12 04:05 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 84899 | 74050 | 10849 (212) | 6 | $-22948.72 | -4.3% |
| **+10¢** | 63039 | 50344 | 12695 (265) | 7 | $-21653.39 | -5.5% |
| **+15¢** | 52764 | 39092 | 13672 (331) | 7 | $-19606.77 | -5.9% |
| **+20¢** | 46958 | 32580 | 14378 (408) | 7 | $-17684.21 | -6.0% |
| **+10¢ (15¢ stop)** | 102968 | 102685 | 283 (172) | 6 | $-37830.17 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-12 04:05 | +5 | BNB | UP | 0.67 | open |  |
| 12-12 04:04 | +5 | NEAR | UP | 0.68 | open |  |
| 12-12 04:04 | +10 stop | BNB | UP | 0.64 | open |  |
| 12-12 04:04 | +10 | BNB | UP | 0.64 | open |  |
| 12-12 04:04 | +5 | BNB | UP | 0.64 | 0.70 | 0.28 |
| 12-12 04:04 | +10 stop | NEAR | UP | 0.67 | open |  |
| 12-12 04:04 | +5 | HYPE | UP | 0.58 | 0.68 | 0.66 |
| 12-12 04:03 | +5 | ETH | UP | 0.61 | open |  |
| 12-12 04:03 | +10 stop | XRP | UP | 0.67 | open |  |
| 12-12 04:03 | +5 | NEAR | UP | 0.61 | 0.66 | 0.17 |
| 12-12 04:03 | +5 | HYPE | UP | 0.66 | 0.71 | 0.19 |
| 12-12 04:02 | +5 | BNB | UP | 0.65 | 0.74 | 0.64 |
| 12-12 04:02 | +10 stop | BTC | UP | 0.56 | open |  |
| 12-12 04:02 | +20 | BTC | UP | 0.56 | open |  |
| 12-12 04:02 | +15 | BTC | UP | 0.56 | open |  |
| 12-12 04:02 | +10 | BTC | UP | 0.56 | open |  |
| 12-12 04:02 | +5 | BTC | UP | 0.56 | open |  |
| 12-12 04:02 | +10 stop | HYPE | UP | 0.65 | open |  |
| 12-12 04:02 | +20 | HYPE | UP | 0.65 | open |  |
| 12-12 04:02 | +15 | HYPE | UP | 0.65 | open |  |
| 12-12 04:02 | +10 | HYPE | UP | 0.65 | open |  |
| 12-12 04:02 | +5 | HYPE | UP | 0.64 | 0.69 | 0.18 |
| 12-12 04:02 | +5 | ETH | UP | 0.55 | 0.60 | 0.15 |
| 12-12 04:02 | +10 stop | SOL | UP | 0.56 | 0.66 | 0.66 |
| 12-12 04:02 | +20 | SOL | UP | 0.56 | 0.76 | 1.69 |
| 12-12 04:02 | +15 | SOL | UP | 0.56 | 0.71 | 1.17 |
| 12-12 04:02 | +10 | SOL | UP | 0.56 | 0.66 | 0.66 |
| 12-12 04:02 | +5 | SOL | UP | 0.56 | 0.63 | 0.35 |
| 12-12 04:02 | +10 stop | XRP | DOWN | 0.68 | 0.35 | -3.58 |
| 12-12 04:02 | +20 | XRP | DOWN | 0.67 | open |  |
| 12-12 04:02 | +15 | XRP | DOWN | 0.67 | open |  |
| 12-12 04:02 | +10 | XRP | DOWN | 0.67 | open |  |
| 12-12 04:02 | +5 | XRP | DOWN | 0.68 | open |  |
| 12-12 04:01 | +10 stop | ZEC | UP | 0.54 | 0.67 | 0.99 |
| 12-12 04:01 | +20 | ZEC | UP | 0.53 | 0.77 | 2.09 |
| 12-12 04:01 | +15 | ZEC | UP | 0.54 | 0.71 | 1.41 |
| 12-12 04:01 | +10 | ZEC | UP | 0.53 | 0.67 | 1.06 |
| 12-12 04:01 | +5 | ZEC | UP | 0.53 | 0.67 | 1.06 |
| 12-12 04:01 | +10 stop | DOGE | DOWN | 0.66 | 0.46 | -2.34 |
| 12-12 04:01 | +20 | DOGE | DOWN | 0.66 | open |  |

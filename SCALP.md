# Range-Scalp Bot

*Updated Sat Dec 12 05:06 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 84968 | 74110 | 10858 (212) | 3 | $-22966.79 | -4.3% |
| **+10¢** | 63088 | 50380 | 12708 (265) | 3 | $-21694.47 | -5.5% |
| **+15¢** | 52804 | 39119 | 13685 (331) | 4 | $-19644.87 | -5.9% |
| **+20¢** | 46996 | 32605 | 14391 (408) | 5 | $-17717.31 | -6.0% |
| **+10¢ (15¢ stop)** | 103040 | 102757 | 283 (172) | 3 | $-37846.23 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-12 05:06 | +10 stop | XRP | UP | 0.69 | open |  |
| 12-12 05:06 | +5 | XRP | UP | 0.68 | open |  |
| 12-12 05:05 | +10 stop | BTC | UP | 0.70 | open |  |
| 12-12 05:05 | +10 stop | ETH | UP | 0.59 | open |  |
| 12-12 05:05 | +5 | BTC | UP | 0.68 | open |  |
| 12-12 05:04 | +5 | BTC | UP | 0.51 | 0.58 | 0.34 |
| 12-12 05:03 | +10 stop | NEAR | UP | 0.65 | 0.78 | 1.01 |
| 12-12 05:03 | +10 | NEAR | UP | 0.65 | 0.78 | 1.01 |
| 12-12 05:03 | +5 | NEAR | UP | 0.65 | 0.70 | 0.19 |
| 12-12 05:03 | +10 stop | SOL | UP | 0.70 | 0.80 | 0.73 |
| 12-12 05:03 | +10 | SOL | UP | 0.70 | 0.80 | 0.73 |
| 12-12 05:03 | +5 | SOL | UP | 0.70 | 0.78 | 0.52 |
| 12-12 05:03 | +10 stop | XRP | UP | 0.67 | 0.84 | 1.44 |
| 12-12 05:02 | +10 stop | BTC | DOWN | 0.51 | 0.32 | -2.24 |
| 12-12 05:02 | +20 | BTC | DOWN | 0.51 | open |  |
| 12-12 05:02 | +15 | BTC | DOWN | 0.51 | open |  |
| 12-12 05:02 | +10 | BTC | DOWN | 0.51 | open |  |
| 12-12 05:02 | +5 | BTC | DOWN | 0.51 | 0.59 | 0.45 |
| 12-12 05:02 | +5 | XRP | UP | 0.66 | 0.73 | 0.40 |
| 12-12 05:02 | +10 stop | XRP | UP | 0.58 | 0.70 | 0.87 |
| 12-12 05:02 | +5 | XRP | UP | 0.55 | 0.61 | 0.25 |
| 12-12 05:01 | +10 stop | DOGE | UP | 0.69 | 0.79 | 0.73 |
| 12-12 05:01 | +20 | DOGE | UP | 0.69 | open |  |
| 12-12 05:01 | +15 | DOGE | UP | 0.69 | 0.84 | 1.25 |
| 12-12 05:01 | +10 | DOGE | UP | 0.69 | 0.79 | 0.73 |
| 12-12 05:01 | +5 | DOGE | UP | 0.69 | 0.76 | 0.42 |
| 12-12 05:01 | +10 stop | SOL | UP | 0.59 | 0.71 | 0.88 |
| 12-12 05:01 | +20 | SOL | UP | 0.59 | 0.80 | 1.81 |
| 12-12 05:01 | +15 | SOL | UP | 0.59 | 0.78 | 1.60 |
| 12-12 05:01 | +10 | SOL | UP | 0.59 | 0.71 | 0.88 |
| 12-12 05:01 | +5 | SOL | UP | 0.59 | 0.66 | 0.37 |
| 12-12 05:01 | +10 stop | NEAR | UP | 0.67 | 0.77 | 0.71 |
| 12-12 05:01 | +20 | NEAR | UP | 0.67 | open |  |
| 12-12 05:01 | +15 | NEAR | UP | 0.67 | open |  |
| 12-12 05:01 | +10 | NEAR | UP | 0.67 | 0.77 | 0.71 |
| 12-12 05:01 | +5 | NEAR | UP | 0.67 | 0.75 | 0.50 |
| 12-12 05:01 | +10 stop | ETH | DOWN | 0.57 | 0.40 | -2.06 |
| 12-12 05:01 | +20 | ETH | DOWN | 0.57 | open |  |
| 12-12 05:01 | +15 | ETH | DOWN | 0.57 | open |  |
| 12-12 05:01 | +10 | ETH | DOWN | 0.57 | open |  |

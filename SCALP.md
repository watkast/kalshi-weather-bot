# Range-Scalp Bot

*Updated Sat Dec 12 02:02 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 84719 | 73889 | 10830 (212) | 1 | $-22920.23 | -4.3% |
| **+10¢** | 62905 | 50231 | 12674 (265) | 3 | $-21638.67 | -5.5% |
| **+15¢** | 52658 | 39008 | 13650 (331) | 3 | $-19612.27 | -5.9% |
| **+20¢** | 46864 | 32511 | 14353 (408) | 3 | $-17678.36 | -6.0% |
| **+10¢ (15¢ stop)** | 102759 | 102476 | 283 (172) | 2 | $-37803.09 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-12 02:02 | +10 stop | ZEC | UP | 0.63 | open |  |
| 12-12 02:02 | +20 | ZEC | UP | 0.63 | open |  |
| 12-12 02:02 | +15 | ZEC | UP | 0.63 | open |  |
| 12-12 02:02 | +10 | ZEC | UP | 0.63 | open |  |
| 12-12 02:02 | +5 | ZEC | UP | 0.63 | 0.71 | 0.48 |
| 12-12 02:02 | +10 stop | HYPE | UP | 0.64 | open |  |
| 12-12 02:02 | +20 | HYPE | UP | 0.64 | open |  |
| 12-12 02:02 | +15 | HYPE | UP | 0.65 | open |  |
| 12-12 02:02 | +10 | HYPE | UP | 0.65 | open |  |
| 12-12 02:02 | +5 | HYPE | UP | 0.64 | 0.69 | 0.18 |
| 12-12 02:01 | +10 stop | NEAR | UP | 0.69 | 0.51 | -2.13 |
| 12-12 02:01 | +20 | NEAR | UP | 0.69 | open |  |
| 12-12 02:01 | +15 | NEAR | UP | 0.69 | open |  |
| 12-12 02:01 | +10 | NEAR | UP | 0.71 | open |  |
| 12-12 02:01 | +5 | NEAR | UP | 0.71 | open |  |
| 12-12 01:58 | +10 stop | DOGE | DOWN | 0.68 | 0.82 | 1.13 |
| 12-12 01:58 | +10 | DOGE | DOWN | 0.68 | 0.82 | 1.13 |
| 12-12 01:58 | +5 | DOGE | DOWN | 0.68 | 0.82 | 1.13 |
| 12-12 01:58 | +5 | NEAR | DOWN | 0.68 | 0.73 | 0.20 |
| 12-12 01:57 | +10 stop | NEAR | DOWN | 0.56 | 0.73 | 1.38 |
| 12-12 01:57 | +5 | BTC | DOWN | 0.61 | yes | -6.27 |
| 12-12 01:57 | +10 stop | XRP | UP | 0.55 | 0.84 | 2.62 |
| 12-12 01:57 | +5 | XRP | UP | 0.55 | 0.61 | 0.25 |
| 12-12 01:56 | +10 stop | BTC | DOWN | 0.57 | 0.22 | -3.81 |
| 12-12 01:56 | +15 | BTC | DOWN | 0.57 | yes | -5.88 |
| 12-12 01:56 | +10 | BTC | DOWN | 0.58 | yes | -5.98 |
| 12-12 01:56 | +5 | BTC | DOWN | 0.59 | 0.64 | 0.16 |
| 12-12 01:56 | +10 stop | HYPE | DOWN | 0.69 | 0.84 | 1.25 |
| 12-12 01:56 | +20 | HYPE | DOWN | 0.69 | 0.90 | 1.90 |
| 12-12 01:56 | +15 | HYPE | DOWN | 0.69 | 0.84 | 1.25 |
| 12-12 01:56 | +10 | HYPE | DOWN | 0.68 | 0.84 | 1.31 |
| 12-12 01:56 | +5 | HYPE | DOWN | 0.68 | 0.75 | 0.37 |
| 12-12 01:56 | +10 stop | DOGE | DOWN | 0.64 | 0.80 | 1.31 |
| 12-12 01:56 | +10 | DOGE | DOWN | 0.65 | 0.80 | 1.22 |
| 12-12 01:56 | +5 | DOGE | DOWN | 0.65 | 0.80 | 1.22 |
| 12-12 01:56 | +10 stop | NEAR | UP | 0.66 | 0.47 | -2.24 |
| 12-12 01:55 | +15 | ETH | UP | 0.69 | 0.87 | 1.57 |
| 12-12 01:55 | +10 | ETH | UP | 0.69 | 0.87 | 1.57 |
| 12-12 01:55 | +5 | ETH | UP | 0.69 | 0.78 | 0.62 |
| 12-12 01:55 | +10 stop | BTC | UP | 0.49 | 0.68 | 1.56 |

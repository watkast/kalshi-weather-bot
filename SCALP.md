# Range-Scalp Bot

*Updated Wed Dec 30 07:04 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 106653 | 93058 | 13595 (281) | 3 | $-28552.04 | -4.3% |
| **+10¢** | 78854 | 62915 | 15939 (350) | 4 | $-27199.72 | -5.5% |
| **+15¢** | 65937 | 48804 | 17133 (440) | 4 | $-24388.19 | -5.9% |
| **+20¢** | 58679 | 40658 | 18021 (542) | 5 | $-21928.73 | -6.0% |
| **+10¢ (15¢ stop)** | 128294 | 127913 | 381 (229) | 4 | $-45303.44 | -5.6% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-30 07:03 | +10 stop | NEAR | DOWN | 0.66 | open |  |
| 12-30 07:03 | +10 | NEAR | DOWN | 0.65 | open |  |
| 12-30 07:03 | +5 | NEAR | DOWN | 0.65 | 0.70 | 0.19 |
| 12-30 07:03 | +10 | DOGE | DOWN | 0.67 | open |  |
| 12-30 07:02 | +10 stop | DOGE | DOWN | 0.69 | open |  |
| 12-30 07:02 | +5 | XRP | DOWN | 0.71 | open |  |
| 12-30 07:02 | +5 | DOGE | DOWN | 0.71 | open |  |
| 12-30 07:01 | +10 stop | BTC | DOWN | 0.66 | 0.76 | 0.71 |
| 12-30 07:01 | +20 | BTC | DOWN | 0.66 | open |  |
| 12-30 07:01 | +15 | BTC | DOWN | 0.66 | 0.82 | 1.33 |
| 12-30 07:01 | +10 | BTC | DOWN | 0.66 | 0.76 | 0.71 |
| 12-30 07:01 | +5 | BTC | DOWN | 0.66 | 0.76 | 0.71 |
| 12-30 07:01 | +10 stop | DOGE | DOWN | 0.59 | 0.69 | 0.68 |
| 12-30 07:01 | +20 | DOGE | DOWN | 0.59 | open |  |
| 12-30 07:01 | +15 | DOGE | DOWN | 0.59 | open |  |
| 12-30 07:01 | +10 | DOGE | DOWN | 0.60 | 0.70 | 0.68 |
| 12-30 07:01 | +5 | DOGE | DOWN | 0.60 | 0.68 | 0.47 |
| 12-30 07:01 | +10 stop | NEAR | DOWN | 0.58 | 0.73 | 1.18 |
| 12-30 07:01 | +20 | NEAR | DOWN | 0.58 | open |  |
| 12-30 07:01 | +15 | NEAR | DOWN | 0.59 | open |  |
| 12-30 07:01 | +10 | NEAR | DOWN | 0.59 | 0.73 | 1.09 |
| 12-30 07:01 | +5 | NEAR | DOWN | 0.59 | 0.65 | 0.27 |
| 12-30 07:01 | +10 stop | XRP | DOWN | 0.66 | open |  |
| 12-30 07:01 | +20 | XRP | DOWN | 0.66 | open |  |
| 12-30 07:01 | +15 | XRP | DOWN | 0.66 | open |  |
| 12-30 07:01 | +10 | XRP | DOWN | 0.66 | open |  |
| 12-30 07:01 | +5 | XRP | DOWN | 0.66 | 0.72 | 0.29 |
| 12-30 07:01 | +10 stop | ZEC | DOWN | 0.65 | open |  |
| 12-30 07:01 | +20 | ZEC | DOWN | 0.65 | open |  |
| 12-30 07:01 | +15 | ZEC | DOWN | 0.65 | open |  |
| 12-30 07:01 | +10 | ZEC | DOWN | 0.65 | open |  |
| 12-30 07:01 | +5 | ZEC | DOWN | 0.65 | open |  |
| 12-30 06:57 | +10 stop | HYPE | DOWN | 0.53 | 0.75 | 1.88 |
| 12-30 06:57 | +10 stop | ETH | UP | 0.61 | 0.73 | 0.89 |
| 12-30 06:56 | +10 stop | NEAR | UP | 0.59 | 0.43 | -1.93 |
| 12-30 06:55 | +10 stop | HYPE | UP | 0.68 | 0.36 | -3.53 |
| 12-30 06:55 | +15 | HYPE | UP | 0.68 | no | -6.96 |
| 12-30 06:55 | +10 | HYPE | UP | 0.68 | no | -6.96 |
| 12-30 06:55 | +5 | HYPE | UP | 0.68 | no | -6.96 |
| 12-30 06:55 | +10 | SOL | UP | 0.68 | 0.78 | 0.71 |

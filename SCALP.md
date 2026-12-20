# Range-Scalp Bot

*Updated Sun Dec 20 13:48 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 93236 | 81318 | 11918 (246) | 7 | $-25080.18 | -4.3% |
| **+10¢** | 69116 | 55172 | 13944 (303) | 8 | $-23711.80 | -5.5% |
| **+15¢** | 57852 | 42846 | 15006 (385) | 8 | $-21300.59 | -5.9% |
| **+20¢** | 51459 | 35684 | 15775 (470) | 9 | $-19186.67 | -5.9% |
| **+10¢ (15¢ stop)** | 112707 | 112380 | 327 (197) | 8 | $-40793.33 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-20 13:48 | +5 | HYPE | DOWN | 0.59 | open |  |
| 12-20 13:48 | +5 | XRP | UP | 0.59 | open |  |
| 12-20 13:47 | +5 | XRP | UP | 0.55 | 0.60 | 0.15 |
| 12-20 13:47 | +5 | DOGE | DOWN | 0.57 | open |  |
| 12-20 13:46 | +10 stop | XRP | UP | 0.53 | open |  |
| 12-20 13:46 | +20 | XRP | UP | 0.53 | open |  |
| 12-20 13:46 | +15 | XRP | UP | 0.53 | open |  |
| 12-20 13:46 | +10 | XRP | UP | 0.53 | open |  |
| 12-20 13:46 | +5 | XRP | UP | 0.53 | 0.59 | 0.25 |
| 12-20 13:46 | +10 stop | NEAR | UP | 0.56 | 0.72 | 1.31 |
| 12-20 13:46 | +20 | NEAR | UP | 0.55 | open |  |
| 12-20 13:46 | +15 | NEAR | UP | 0.55 | 0.72 | 1.37 |
| 12-20 13:46 | +10 | NEAR | UP | 0.55 | 0.72 | 1.37 |
| 12-20 13:46 | +5 | NEAR | UP | 0.55 | 0.72 | 1.37 |
| 12-20 13:46 | +10 stop | BNB | UP | 0.63 | open |  |
| 12-20 13:46 | +20 | BNB | UP | 0.63 | open |  |
| 12-20 13:46 | +15 | BNB | UP | 0.63 | open |  |
| 12-20 13:46 | +10 | BNB | UP | 0.63 | open |  |
| 12-20 13:46 | +5 | BNB | UP | 0.63 | open |  |
| 12-20 13:46 | +10 stop | ZEC | UP | 0.65 | open |  |
| 12-20 13:46 | +20 | ZEC | UP | 0.65 | open |  |
| 12-20 13:46 | +15 | ZEC | UP | 0.65 | open |  |
| 12-20 13:46 | +10 | ZEC | UP | 0.65 | open |  |
| 12-20 13:46 | +5 | ZEC | UP | 0.65 | open |  |
| 12-20 13:46 | +10 stop | BTC | UP | 0.63 | open |  |
| 12-20 13:46 | +20 | BTC | UP | 0.63 | open |  |
| 12-20 13:46 | +15 | BTC | UP | 0.63 | open |  |
| 12-20 13:46 | +10 | BTC | UP | 0.63 | open |  |
| 12-20 13:46 | +5 | BTC | UP | 0.63 | open |  |
| 12-20 13:46 | +10 stop | SOL | UP | 0.68 | open |  |
| 12-20 13:46 | +20 | SOL | UP | 0.68 | open |  |
| 12-20 13:46 | +15 | SOL | UP | 0.68 | open |  |
| 12-20 13:46 | +10 | SOL | UP | 0.68 | open |  |
| 12-20 13:46 | +5 | SOL | UP | 0.68 | 0.74 | 0.30 |
| 12-20 13:46 | +10 stop | ETH | UP | 0.68 | open |  |
| 12-20 13:46 | +20 | ETH | UP | 0.68 | open |  |
| 12-20 13:46 | +15 | ETH | UP | 0.68 | open |  |
| 12-20 13:46 | +10 | ETH | UP | 0.68 | open |  |
| 12-20 13:46 | +5 | ETH | UP | 0.68 | open |  |
| 12-20 13:45 | +10 stop | HYPE | DOWN | 0.52 | open |  |

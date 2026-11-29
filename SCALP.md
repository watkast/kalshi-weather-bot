# Range-Scalp Bot

*Updated Sun Nov 29 20:27 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 75842 | 66144 | 9698 (172) | 5 | $-20583.75 | -4.3% |
| **+10¢** | 56486 | 45171 | 11315 (219) | 6 | $-19156.93 | -5.4% |
| **+15¢** | 47297 | 35115 | 12182 (278) | 6 | $-17171.29 | -5.8% |
| **+20¢** | 42086 | 29270 | 12816 (347) | 6 | $-15481.34 | -5.9% |
| **+10¢ (15¢ stop)** | 92353 | 92129 | 224 (136) | 0 | $-34215.13 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 11-29 20:19 | +10 stop | ETH | DOWN | 0.59 | 0.76 | 1.40 |
| 11-29 20:19 | +10 stop | NEAR | DOWN | 0.54 | 0.66 | 0.90 |
| 11-29 20:19 | +5 | SOL | DOWN | 0.56 | 0.69 | 0.97 |
| 11-29 20:19 | +10 stop | ZEC | DOWN | 0.70 | 0.82 | 0.94 |
| 11-29 20:19 | +10 stop | HYPE | DOWN | 0.57 | 0.71 | 1.07 |
| 11-29 20:19 | +10 stop | BTC | DOWN | 0.71 | 0.86 | 1.26 |
| 11-29 20:18 | +10 stop | DOGE | DOWN | 0.68 | 0.79 | 0.82 |
| 11-29 20:18 | +15 | DOGE | DOWN | 0.68 | 0.91 | 2.04 |
| 11-29 20:18 | +10 | DOGE | DOWN | 0.69 | 0.79 | 0.73 |
| 11-29 20:18 | +10 stop | BNB | DOWN | 0.67 | 0.85 | 1.55 |
| 11-29 20:18 | +5 | DOGE | DOWN | 0.66 | 0.74 | 0.50 |
| 11-29 20:18 | +5 | BTC | DOWN | 0.62 | 0.67 | 0.17 |
| 11-29 20:17 | +5 | ETH | UP | 0.61 | open |  |
| 11-29 20:17 | +5 | BNB | UP | 0.59 | open |  |
| 11-29 20:17 | +10 stop | ZEC | UP | 0.58 | 0.40 | -2.15 |
| 11-29 20:17 | +20 | ZEC | UP | 0.58 | open |  |
| 11-29 20:17 | +15 | ZEC | UP | 0.58 | open |  |
| 11-29 20:17 | +10 | ZEC | UP | 0.58 | open |  |
| 11-29 20:17 | +5 | ZEC | UP | 0.58 | open |  |
| 11-29 20:17 | +5 | XRP | DOWN | 0.60 | 0.67 | 0.37 |
| 11-29 20:16 | +10 stop | ETH | UP | 0.56 | 0.36 | -2.35 |
| 11-29 20:16 | +20 | ETH | UP | 0.56 | open |  |
| 11-29 20:16 | +15 | ETH | UP | 0.56 | open |  |
| 11-29 20:16 | +10 | ETH | UP | 0.56 | open |  |
| 11-29 20:16 | +5 | ETH | UP | 0.56 | 0.62 | 0.25 |
| 11-29 20:16 | +10 stop | SOL | UP | 0.56 | 0.40 | -1.95 |
| 11-29 20:16 | +20 | SOL | UP | 0.56 | open |  |
| 11-29 20:16 | +15 | SOL | UP | 0.56 | open |  |
| 11-29 20:16 | +10 | SOL | UP | 0.56 | open |  |
| 11-29 20:16 | +5 | SOL | UP | 0.56 | 0.61 | 0.15 |
| 11-29 20:16 | +10 stop | HYPE | UP | 0.58 | 0.43 | -1.86 |
| 11-29 20:16 | +20 | HYPE | UP | 0.60 | open |  |
| 11-29 20:16 | +15 | HYPE | UP | 0.60 | open |  |
| 11-29 20:16 | +10 | HYPE | UP | 0.60 | open |  |
| 11-29 20:16 | +5 | HYPE | UP | 0.60 | open |  |
| 11-29 20:16 | +10 stop | NEAR | UP | 0.65 | 0.44 | -2.44 |
| 11-29 20:16 | +20 | NEAR | UP | 0.66 | open |  |
| 11-29 20:16 | +15 | NEAR | UP | 0.66 | open |  |
| 11-29 20:16 | +10 | NEAR | UP | 0.66 | open |  |
| 11-29 20:16 | +5 | NEAR | UP | 0.65 | open |  |

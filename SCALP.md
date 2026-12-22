# Range-Scalp Bot

*Updated Tue Dec 22 17:47 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 96176 | 83894 | 12282 (251) | 3 | $-25859.84 | -4.3% |
| **+10¢** | 71203 | 56835 | 14368 (307) | 6 | $-24490.07 | -5.5% |
| **+15¢** | 59596 | 44140 | 15456 (391) | 7 | $-21960.45 | -5.9% |
| **+20¢** | 52988 | 36732 | 16256 (481) | 8 | $-19825.98 | -6.0% |
| **+10¢ (15¢ stop)** | 116081 | 115739 | 342 (203) | 5 | $-41901.02 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-22 17:46 | +10 stop | BNB | UP | 0.62 | open |  |
| 12-22 17:46 | +20 | BNB | UP | 0.62 | open |  |
| 12-22 17:46 | +15 | BNB | UP | 0.62 | open |  |
| 12-22 17:46 | +10 | BNB | UP | 0.62 | open |  |
| 12-22 17:46 | +5 | BNB | UP | 0.62 | 0.67 | 0.17 |
| 12-22 17:46 | +10 stop | SOL | UP | 0.70 | open |  |
| 12-22 17:46 | +20 | SOL | UP | 0.70 | open |  |
| 12-22 17:45 | +10 stop | DOGE | UP | 0.66 | open |  |
| 12-22 17:45 | +20 | DOGE | UP | 0.66 | open |  |
| 12-22 17:45 | +15 | DOGE | UP | 0.66 | open |  |
| 12-22 17:45 | +10 | DOGE | UP | 0.66 | open |  |
| 12-22 17:45 | +5 | DOGE | UP | 0.66 | 0.72 | 0.29 |
| 12-22 17:45 | +10 stop | NEAR | UP | 0.58 | 0.41 | -2.05 |
| 12-22 17:45 | +20 | NEAR | UP | 0.58 | open |  |
| 12-22 17:45 | +15 | NEAR | UP | 0.59 | open |  |
| 12-22 17:45 | +10 | NEAR | UP | 0.58 | open |  |
| 12-22 17:45 | +5 | NEAR | UP | 0.58 | open |  |
| 12-22 17:45 | +10 stop | ZEC | UP | 0.59 | 0.38 | -2.44 |
| 12-22 17:45 | +20 | ZEC | UP | 0.59 | open |  |
| 12-22 17:45 | +15 | ZEC | UP | 0.59 | open |  |
| 12-22 17:45 | +10 | ZEC | UP | 0.59 | open |  |
| 12-22 17:45 | +5 | ZEC | UP | 0.59 | open |  |
| 12-22 17:45 | +10 stop | HYPE | UP | 0.61 | open |  |
| 12-22 17:45 | +20 | HYPE | UP | 0.61 | open |  |
| 12-22 17:45 | +15 | HYPE | UP | 0.61 | open |  |
| 12-22 17:45 | +10 | HYPE | UP | 0.61 | open |  |
| 12-22 17:45 | +5 | HYPE | UP | 0.61 | open |  |
| 12-22 17:45 | +10 stop | ETH | UP | 0.64 | open |  |
| 12-22 17:45 | +20 | ETH | UP | 0.64 | open |  |
| 12-22 17:45 | +15 | ETH | UP | 0.64 | open |  |
| 12-22 17:45 | +10 | ETH | UP | 0.64 | open |  |
| 12-22 17:45 | +5 | ETH | UP | 0.64 | 0.70 | 0.24 |
| 12-22 17:45 | +10 stop | BTC | UP | 0.65 | 0.75 | 0.70 |
| 12-22 17:45 | +20 | BTC | UP | 0.65 | open |  |
| 12-22 17:45 | +15 | BTC | UP | 0.66 | open |  |
| 12-22 17:45 | +10 | BTC | UP | 0.66 | 0.77 | 0.81 |
| 12-22 17:45 | +5 | BTC | UP | 0.66 | 0.73 | 0.40 |
| 12-22 17:42 | +10 stop | XRP | DOWN | 0.66 | 0.44 | -2.54 |
| 12-22 17:41 | +10 stop | XRP | UP | 0.68 | 0.53 | -1.84 |
| 12-22 17:41 | +5 | XRP | UP | 0.68 | 0.99 | 2.95 |

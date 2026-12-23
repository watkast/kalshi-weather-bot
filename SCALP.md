# Range-Scalp Bot

*Updated Wed Dec 23 17:04 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 97617 | 85155 | 12462 (251) | 5 | $-26291.12 | -4.3% |
| **+10¢** | 72257 | 57671 | 14586 (307) | 4 | $-24947.24 | -5.5% |
| **+15¢** | 60493 | 44810 | 15683 (391) | 4 | $-22303.84 | -5.9% |
| **+20¢** | 53793 | 37298 | 16495 (483) | 4 | $-20089.82 | -6.0% |
| **+10¢ (15¢ stop)** | 117761 | 117419 | 342 (203) | 4 | $-42408.18 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-23 17:04 | +10 stop | BTC | UP | 0.70 | open |  |
| 12-23 17:04 | +10 | BTC | UP | 0.70 | open |  |
| 12-23 17:04 | +5 | SOL | UP | 0.70 | open |  |
| 12-23 17:04 | +5 | BTC | UP | 0.67 | open |  |
| 12-23 17:04 | +10 stop | XRP | UP | 0.59 | open |  |
| 12-23 17:04 | +20 | XRP | UP | 0.59 | open |  |
| 12-23 17:04 | +15 | XRP | UP | 0.59 | open |  |
| 12-23 17:04 | +10 | XRP | UP | 0.59 | open |  |
| 12-23 17:04 | +5 | XRP | UP | 0.59 | open |  |
| 12-23 17:03 | +5 | DOGE | DOWN | 0.54 | open |  |
| 12-23 17:03 | +10 stop | HYPE | UP | 0.69 | open |  |
| 12-23 17:03 | +20 | HYPE | UP | 0.69 | open |  |
| 12-23 17:03 | +15 | HYPE | UP | 0.69 | open |  |
| 12-23 17:03 | +10 | HYPE | UP | 0.68 | open |  |
| 12-23 17:03 | +5 | HYPE | UP | 0.68 | open |  |
| 12-23 17:02 | +10 stop | BTC | UP | 0.50 | 0.62 | 0.85 |
| 12-23 17:02 | +20 | BTC | UP | 0.50 | 0.70 | 1.67 |
| 12-23 17:02 | +15 | BTC | UP | 0.50 | 0.70 | 1.67 |
| 12-23 17:02 | +10 | BTC | UP | 0.50 | 0.62 | 0.85 |
| 12-23 17:02 | +5 | BTC | UP | 0.50 | 0.55 | 0.14 |
| 12-23 17:02 | +5 | NEAR | UP | 0.70 | 0.77 | 0.42 |
| 12-23 17:02 | +10 stop | DOGE | DOWN | 0.57 | open |  |
| 12-23 17:02 | +20 | DOGE | DOWN | 0.57 | open |  |
| 12-23 17:02 | +15 | DOGE | DOWN | 0.57 | open |  |
| 12-23 17:02 | +10 | DOGE | DOWN | 0.57 | open |  |
| 12-23 17:02 | +5 | DOGE | DOWN | 0.57 | 0.62 | 0.15 |
| 12-23 17:02 | +5 | ETH | UP | 0.62 | 0.67 | 0.17 |
| 12-23 17:02 | +10 stop | BNB | UP | 0.66 | 0.76 | 0.71 |
| 12-23 17:02 | +10 | BNB | UP | 0.66 | 0.76 | 0.71 |
| 12-23 17:02 | +5 | BNB | UP | 0.66 | 0.71 | 0.19 |
| 12-23 17:02 | +5 | ZEC | UP | 0.61 | 0.67 | 0.27 |
| 12-23 17:02 | +10 stop | SOL | UP | 0.59 | 0.69 | 0.71 |
| 12-23 17:02 | +20 | SOL | UP | 0.59 | open |  |
| 12-23 17:02 | +15 | SOL | UP | 0.59 | open |  |
| 12-23 17:02 | +10 | SOL | UP | 0.59 | 0.69 | 0.71 |
| 12-23 17:02 | +5 | SOL | UP | 0.59 | 0.65 | 0.30 |
| 12-23 17:01 | +10 stop | ETH | UP | 0.54 | 0.67 | 0.96 |
| 12-23 17:01 | +20 | ETH | UP | 0.54 | 0.75 | 1.78 |
| 12-23 17:01 | +15 | ETH | UP | 0.54 | 0.70 | 1.27 |
| 12-23 17:01 | +10 | ETH | UP | 0.54 | 0.67 | 0.96 |

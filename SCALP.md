# Range-Scalp Bot

*Updated Fri Dec 25 07:34 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 99729 | 86988 | 12741 (262) | 2 | $-26857.84 | -4.3% |
| **+10¢** | 73796 | 58881 | 14915 (319) | 4 | $-25538.54 | -5.5% |
| **+15¢** | 61756 | 45729 | 16027 (402) | 4 | $-22825.72 | -5.9% |
| **+20¢** | 54925 | 38061 | 16864 (498) | 6 | $-20615.40 | -6.0% |
| **+10¢ (15¢ stop)** | 120168 | 119813 | 355 (212) | 3 | $-43069.44 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-25 07:33 | +5 | BTC | UP | 0.59 | 0.69 | 0.68 |
| 12-25 07:32 | +5 | NEAR | UP | 0.61 | 0.71 | 0.68 |
| 12-25 07:32 | +5 | SOL | UP | 0.60 | 0.65 | 0.17 |
| 12-25 07:31 | +10 stop | ZEC | DOWN | 0.59 | open |  |
| 12-25 07:31 | +20 | ZEC | DOWN | 0.59 | open |  |
| 12-25 07:31 | +15 | ZEC | DOWN | 0.59 | open |  |
| 12-25 07:31 | +10 | ZEC | DOWN | 0.59 | open |  |
| 12-25 07:31 | +5 | ZEC | DOWN | 0.59 | open |  |
| 12-25 07:31 | +5 | DOGE | UP | 0.57 | 0.62 | 0.15 |
| 12-25 07:31 | +5 | NEAR | UP | 0.63 | 0.68 | 0.17 |
| 12-25 07:31 | +5 | XRP | UP | 0.64 | 0.69 | 0.18 |
| 12-25 07:31 | +10 stop | BNB | UP | 0.66 | 0.82 | 1.33 |
| 12-25 07:31 | +20 | BNB | UP | 0.66 | open |  |
| 12-25 07:31 | +15 | BNB | UP | 0.66 | 0.82 | 1.33 |
| 12-25 07:31 | +10 | BNB | UP | 0.66 | 0.82 | 1.33 |
| 12-25 07:31 | +5 | BNB | UP | 0.66 | 0.82 | 1.33 |
| 12-25 07:31 | +10 stop | BTC | UP | 0.62 | 0.78 | 1.30 |
| 12-25 07:31 | +20 | BTC | UP | 0.62 | 0.85 | 2.04 |
| 12-25 07:31 | +15 | BTC | UP | 0.62 | 0.78 | 1.30 |
| 12-25 07:31 | +10 | BTC | UP | 0.62 | 0.78 | 1.30 |
| 12-25 07:31 | +5 | BTC | UP | 0.62 | 0.69 | 0.38 |
| 12-25 07:31 | +10 stop | ETH | UP | 0.67 | 0.50 | -2.04 |
| 12-25 07:31 | +20 | ETH | UP | 0.66 | open |  |
| 12-25 07:31 | +15 | ETH | UP | 0.66 | open |  |
| 12-25 07:31 | +10 | ETH | UP | 0.66 | open |  |
| 12-25 07:31 | +5 | ETH | UP | 0.67 | open |  |
| 12-25 07:31 | +10 stop | HYPE | DOWN | 0.70 | 0.82 | 0.93 |
| 12-25 07:31 | +20 | HYPE | DOWN | 0.70 | open |  |
| 12-25 07:31 | +15 | HYPE | DOWN | 0.70 | 0.87 | 1.47 |
| 12-25 07:31 | +10 | HYPE | DOWN | 0.70 | 0.82 | 0.94 |
| 12-25 07:31 | +5 | HYPE | DOWN | 0.71 | 0.82 | 0.84 |
| 12-25 07:31 | +10 stop | SOL | UP | 0.58 | 0.69 | 0.77 |
| 12-25 07:31 | +20 | SOL | UP | 0.58 | 0.79 | 1.80 |
| 12-25 07:31 | +15 | SOL | UP | 0.58 | 0.79 | 1.80 |
| 12-25 07:31 | +10 | SOL | UP | 0.58 | 0.69 | 0.77 |
| 12-25 07:31 | +5 | SOL | UP | 0.58 | 0.65 | 0.36 |
| 12-25 07:31 | +10 stop | DOGE | UP | 0.60 | open |  |
| 12-25 07:31 | +20 | DOGE | UP | 0.60 | open |  |
| 12-25 07:31 | +15 | DOGE | UP | 0.60 | open |  |
| 12-25 07:31 | +10 | DOGE | UP | 0.60 | open |  |

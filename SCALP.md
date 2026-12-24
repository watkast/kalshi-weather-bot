# Range-Scalp Bot

*Updated Thu Dec 24 11:41 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 98624 | 86057 | 12567 (253) | 4 | $-26412.14 | -4.3% |
| **+10¢** | 72975 | 58256 | 14719 (309) | 4 | $-25099.08 | -5.5% |
| **+15¢** | 61096 | 45269 | 15827 (393) | 5 | $-22426.71 | -5.9% |
| **+20¢** | 54327 | 37676 | 16651 (487) | 6 | $-20218.37 | -5.9% |
| **+10¢ (15¢ stop)** | 118915 | 118572 | 343 (203) | 1 | $-42739.10 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-24 11:41 | +10 stop | ETH | UP | 0.65 | open |  |
| 12-24 11:41 | +20 | ETH | UP | 0.65 | open |  |
| 12-24 11:41 | +15 | ETH | UP | 0.65 | open |  |
| 12-24 11:41 | +10 | ETH | UP | 0.65 | open |  |
| 12-24 11:41 | +5 | ETH | UP | 0.65 | open |  |
| 12-24 11:40 | +5 | NEAR | UP | 0.65 | 0.80 | 1.22 |
| 12-24 11:39 | +10 stop | HYPE | UP | 0.65 | 0.50 | -1.84 |
| 12-24 11:39 | +20 | HYPE | UP | 0.65 | open |  |
| 12-24 11:39 | +15 | HYPE | UP | 0.65 | open |  |
| 12-24 11:39 | +10 | HYPE | UP | 0.66 | open |  |
| 12-24 11:39 | +5 | HYPE | UP | 0.66 | open |  |
| 12-24 11:39 | +10 stop | NEAR | UP | 0.67 | 0.80 | 1.02 |
| 12-24 11:39 | +20 | NEAR | UP | 0.67 | open |  |
| 12-24 11:39 | +15 | NEAR | UP | 0.67 | open |  |
| 12-24 11:39 | +10 | NEAR | UP | 0.67 | 0.80 | 1.02 |
| 12-24 11:39 | +5 | NEAR | UP | 0.67 | 0.74 | 0.40 |
| 12-24 11:38 | +20 | DOGE | UP | 0.68 | open |  |
| 12-24 11:38 | +15 | DOGE | UP | 0.68 | open |  |
| 12-24 11:38 | +10 | DOGE | UP | 0.68 | open |  |
| 12-24 11:38 | +5 | DOGE | UP | 0.68 | open |  |
| 12-24 11:36 | +10 stop | SOL | UP | 0.63 | 0.45 | -2.15 |
| 12-24 11:36 | +10 stop | XRP | UP | 0.60 | 0.73 | 0.99 |
| 12-24 11:36 | +10 stop | DOGE | UP | 0.69 | 0.44 | -2.83 |
| 12-24 11:33 | +10 stop | SOL | DOWN | 0.57 | 0.37 | -2.35 |
| 12-24 11:33 | +20 | SOL | DOWN | 0.57 | open |  |
| 12-24 11:33 | +15 | SOL | DOWN | 0.57 | 0.73 | 1.28 |
| 12-24 11:33 | +10 | SOL | DOWN | 0.57 | 0.70 | 0.97 |
| 12-24 11:33 | +5 | SOL | DOWN | 0.57 | 0.70 | 0.97 |
| 12-24 11:33 | +10 stop | XRP | DOWN | 0.61 | 0.44 | -2.05 |
| 12-24 11:33 | +20 | XRP | DOWN | 0.61 | open |  |
| 12-24 11:33 | +15 | XRP | DOWN | 0.61 | open |  |
| 12-24 11:33 | +10 | XRP | DOWN | 0.61 | open |  |
| 12-24 11:33 | +5 | XRP | DOWN | 0.61 | open |  |
| 12-24 11:33 | +10 stop | DOGE | DOWN | 0.54 | 0.39 | -1.85 |
| 12-24 11:33 | +10 stop | ETH | UP | 0.61 | 0.74 | 0.99 |
| 12-24 11:33 | +10 stop | NEAR | DOWN | 0.55 | 0.34 | -2.44 |
| 12-24 11:33 | +10 stop | BNB | UP | 0.68 | 0.79 | 0.82 |
| 12-24 11:33 | +20 | BNB | UP | 0.68 | 0.92 | 2.18 |
| 12-24 11:33 | +15 | BNB | UP | 0.68 | 0.83 | 1.24 |
| 12-24 11:33 | +10 | BNB | UP | 0.68 | 0.79 | 0.82 |

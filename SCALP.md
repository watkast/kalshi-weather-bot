# Range-Scalp Bot

*Updated Mon Nov 30 16:49 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 76700 | 66876 | 9824 (172) | 4 | $-20964.43 | -4.3% |
| **+10¢** | 57105 | 45628 | 11477 (219) | 4 | $-19654.28 | -5.5% |
| **+15¢** | 47821 | 35467 | 12354 (279) | 6 | $-17659.77 | -5.9% |
| **+20¢** | 42554 | 29559 | 12995 (348) | 7 | $-15976.81 | -6.0% |
| **+10¢ (15¢ stop)** | 93447 | 93218 | 229 (138) | 3 | $-34794.94 | -6.0% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 11-30 16:48 | +10 stop | BNB | UP | 0.62 | open |  |
| 11-30 16:48 | +10 stop | HYPE | UP | 0.65 | open |  |
| 11-30 16:48 | +20 | HYPE | UP | 0.66 | open |  |
| 11-30 16:48 | +15 | HYPE | UP | 0.66 | open |  |
| 11-30 16:48 | +10 | HYPE | UP | 0.65 | open |  |
| 11-30 16:48 | +5 | HYPE | UP | 0.66 | open |  |
| 11-30 16:48 | +5 | BTC | UP | 0.71 | open |  |
| 11-30 16:47 | +10 stop | XRP | UP | 0.69 | open |  |
| 11-30 16:47 | +5 | NEAR | DOWN | 0.53 | open |  |
| 11-30 16:47 | +10 stop | DOGE | DOWN | 0.48 | 0.28 | -2.33 |
| 11-30 16:47 | +20 | DOGE | DOWN | 0.48 | open |  |
| 11-30 16:47 | +15 | DOGE | DOWN | 0.48 | open |  |
| 11-30 16:47 | +10 | DOGE | DOWN | 0.48 | open |  |
| 11-30 16:47 | +5 | DOGE | DOWN | 0.48 | 0.54 | 0.24 |
| 11-30 16:47 | +5 | BTC | UP | 0.53 | 0.58 | 0.14 |
| 11-30 16:47 | +10 stop | ZEC | UP | 0.63 | 0.74 | 0.79 |
| 11-30 16:47 | +20 | ZEC | UP | 0.63 | 0.84 | 1.83 |
| 11-30 16:47 | +15 | ZEC | UP | 0.63 | 0.82 | 1.62 |
| 11-30 16:47 | +10 | ZEC | UP | 0.63 | 0.74 | 0.79 |
| 11-30 16:47 | +5 | ZEC | UP | 0.63 | 0.74 | 0.79 |
| 11-30 16:46 | +10 stop | NEAR | DOWN | 0.53 | 0.29 | -2.73 |
| 11-30 16:46 | +20 | NEAR | DOWN | 0.53 | open |  |
| 11-30 16:46 | +15 | NEAR | DOWN | 0.53 | open |  |
| 11-30 16:46 | +10 | NEAR | DOWN | 0.53 | open |  |
| 11-30 16:46 | +5 | NEAR | DOWN | 0.53 | 0.60 | 0.35 |
| 11-30 16:46 | +10 stop | XRP | UP | 0.67 | 0.52 | -1.84 |
| 11-30 16:46 | +20 | XRP | UP | 0.67 | open |  |
| 11-30 16:46 | +15 | XRP | UP | 0.67 | open |  |
| 11-30 16:46 | +10 | XRP | UP | 0.67 | 0.77 | 0.71 |
| 11-30 16:46 | +5 | XRP | UP | 0.67 | 0.77 | 0.71 |
| 11-30 16:46 | +10 | ETH | UP | 0.67 | 0.78 | 0.81 |
| 11-30 16:46 | +5 | ETH | UP | 0.67 | 0.72 | 0.19 |
| 11-30 16:45 | +10 stop | SOL | UP | 0.56 | 0.66 | 0.66 |
| 11-30 16:45 | +20 | SOL | UP | 0.57 | open |  |
| 11-30 16:45 | +15 | SOL | UP | 0.57 | open |  |
| 11-30 16:45 | +10 | SOL | UP | 0.56 | 0.66 | 0.66 |
| 11-30 16:45 | +5 | SOL | UP | 0.57 | 0.65 | 0.46 |
| 11-30 16:45 | +10 stop | BTC | UP | 0.59 | 0.69 | 0.68 |
| 11-30 16:45 | +20 | BTC | UP | 0.58 | open |  |
| 11-30 16:45 | +15 | BTC | UP | 0.58 | 0.75 | 1.38 |

# Range-Scalp Bot

*Updated Thu Dec 31 20:10 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 108579 | 94736 | 13843 (284) | 2 | $-29112.34 | -4.3% |
| **+10¢** | 80259 | 64026 | 16233 (355) | 2 | $-27769.27 | -5.5% |
| **+15¢** | 67103 | 49652 | 17451 (447) | 3 | $-24946.08 | -5.9% |
| **+20¢** | 59703 | 41355 | 18348 (550) | 3 | $-22385.53 | -6.0% |
| **+10¢ (15¢ stop)** | 130494 | 130104 | 390 (235) | 1 | $-46107.01 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-31 20:10 | +5 | ZEC | UP | 0.60 | 0.67 | 0.37 |
| 12-31 20:08 | +10 stop | XRP | DOWN | 0.58 | 0.77 | 1.59 |
| 12-31 20:08 | +5 | XRP | DOWN | 0.59 | 0.66 | 0.37 |
| 12-31 20:08 | +10 stop | ZEC | UP | 0.60 | open |  |
| 12-31 20:06 | +10 stop | HYPE | DOWN | 0.59 | 0.71 | 0.88 |
| 12-31 20:06 | +10 | HYPE | DOWN | 0.59 | 0.71 | 0.88 |
| 12-31 20:05 | +10 stop | DOGE | DOWN | 0.67 | 0.77 | 0.71 |
| 12-31 20:05 | +10 stop | ZEC | DOWN | 0.57 | 0.38 | -2.25 |
| 12-31 20:05 | +10 stop | XRP | UP | 0.60 | 0.42 | -2.15 |
| 12-31 20:05 | +20 | XRP | UP | 0.60 | open |  |
| 12-31 20:05 | +15 | XRP | UP | 0.60 | open |  |
| 12-31 20:05 | +10 | XRP | UP | 0.60 | open |  |
| 12-31 20:05 | +5 | XRP | UP | 0.60 | 0.66 | 0.27 |
| 12-31 20:04 | +10 stop | DOGE | UP | 0.60 | 0.36 | -2.74 |
| 12-31 20:04 | +10 | DOGE | UP | 0.60 | open |  |
| 12-31 20:04 | +5 | DOGE | UP | 0.59 | open |  |
| 12-31 20:04 | +10 stop | BNB | DOWN | 0.65 | 0.81 | 1.33 |
| 12-31 20:04 | +15 | BNB | DOWN | 0.65 | 0.81 | 1.33 |
| 12-31 20:04 | +10 | BNB | DOWN | 0.64 | 0.81 | 1.42 |
| 12-31 20:04 | +5 | BNB | DOWN | 0.64 | 0.73 | 0.59 |
| 12-31 20:04 | +5 | NEAR | DOWN | 0.71 | 0.76 | 0.22 |
| 12-31 20:04 | +5 | SOL | UP | 0.63 | open |  |
| 12-31 20:03 | +10 stop | HYPE | DOWN | 0.57 | 0.70 | 0.98 |
| 12-31 20:03 | +15 | HYPE | DOWN | 0.56 | 0.71 | 1.17 |
| 12-31 20:03 | +10 | HYPE | DOWN | 0.56 | 0.70 | 1.07 |
| 12-31 20:03 | +10 stop | ZEC | DOWN | 0.49 | 0.61 | 0.85 |
| 12-31 20:03 | +5 | BTC | DOWN | 0.61 | 0.78 | 1.40 |
| 12-31 20:03 | +5 | HYPE | DOWN | 0.66 | 0.71 | 0.19 |
| 12-31 20:03 | +10 stop | SOL | DOWN | 0.51 | 0.62 | 0.75 |
| 12-31 20:03 | +20 | SOL | DOWN | 0.51 | 0.72 | 1.77 |
| 12-31 20:03 | +15 | SOL | DOWN | 0.51 | 0.67 | 1.26 |
| 12-31 20:03 | +10 | SOL | DOWN | 0.51 | 0.62 | 0.75 |
| 12-31 20:03 | +5 | SOL | DOWN | 0.51 | 0.58 | 0.34 |
| 12-31 20:03 | +5 | ETH | DOWN | 0.70 | 0.75 | 0.21 |
| 12-31 20:03 | +10 stop | XRP | UP | 0.65 | 0.77 | 0.91 |
| 12-31 20:03 | +10 | XRP | UP | 0.65 | 0.77 | 0.91 |
| 12-31 20:03 | +5 | XRP | UP | 0.65 | 0.77 | 0.91 |
| 12-31 20:02 | +10 stop | DOGE | UP | 0.56 | 0.67 | 0.76 |
| 12-31 20:02 | +20 | DOGE | UP | 0.56 | open |  |
| 12-31 20:02 | +15 | DOGE | UP | 0.56 | open |  |

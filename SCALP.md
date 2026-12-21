# Range-Scalp Bot

*Updated Mon Dec 21 01:30 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 94079 | 82064 | 12015 (246) | 0 | $-25240.42 | -4.3% |
| **+10¢** | 69718 | 55655 | 14063 (303) | 2 | $-23906.05 | -5.5% |
| **+15¢** | 58342 | 43221 | 15121 (385) | 2 | $-21398.08 | -5.8% |
| **+20¢** | 51890 | 35994 | 15896 (470) | 2 | $-19259.13 | -5.9% |
| **+10¢ (15¢ stop)** | 113677 | 113349 | 328 (198) | 2 | $-41172.05 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-21 01:30 | +10 stop | NEAR | UP | 0.50 | open |  |
| 12-21 01:30 | +20 | NEAR | UP | 0.50 | open |  |
| 12-21 01:30 | +15 | NEAR | UP | 0.50 | open |  |
| 12-21 01:30 | +10 | NEAR | UP | 0.50 | open |  |
| 12-21 01:30 | +5 | NEAR | UP | 0.49 | 0.57 | 0.44 |
| 12-21 01:30 | +10 stop | HYPE | UP | 0.48 | open |  |
| 12-21 01:30 | +20 | HYPE | UP | 0.48 | open |  |
| 12-21 01:30 | +15 | HYPE | UP | 0.48 | open |  |
| 12-21 01:30 | +10 | HYPE | UP | 0.48 | open |  |
| 12-21 01:30 | +5 | HYPE | UP | 0.48 | 0.53 | 0.14 |
| 12-21 01:27 | +10 stop | SOL | DOWN | 0.41 | 0.64 | 1.96 |
| 12-21 01:27 | +10 | SOL | DOWN | 0.40 | 0.64 | 2.06 |
| 12-21 01:27 | +5 | SOL | DOWN | 0.41 | 0.64 | 1.96 |
| 12-21 01:27 | +5 | NEAR | DOWN | 0.58 | yes | -5.98 |
| 12-21 01:26 | +10 stop | HYPE | UP | 0.70 | 0.54 | -1.93 |
| 12-21 01:26 | +20 | HYPE | UP | 0.70 | 0.90 | 1.81 |
| 12-21 01:26 | +15 | HYPE | UP | 0.70 | 0.88 | 1.57 |
| 12-21 01:26 | +10 | HYPE | UP | 0.70 | 0.88 | 1.57 |
| 12-21 01:26 | +5 | HYPE | UP | 0.70 | 0.77 | 0.42 |
| 12-21 01:25 | +10 stop | XRP | DOWN | 0.61 | 0.75 | 1.09 |
| 12-21 01:25 | +20 | XRP | DOWN | 0.61 | yes | -6.27 |
| 12-21 01:25 | +15 | XRP | DOWN | 0.61 | yes | -6.27 |
| 12-21 01:25 | +10 | XRP | DOWN | 0.61 | 0.75 | 1.09 |
| 12-21 01:25 | +5 | XRP | DOWN | 0.61 | 0.66 | 0.17 |
| 12-21 01:25 | +10 stop | ETH | DOWN | 0.60 | 0.73 | 0.99 |
| 12-21 01:25 | +10 stop | ETH | DOWN | 0.59 | 0.69 | 0.68 |
| 12-21 01:25 | +10 stop | ZEC | UP | 0.56 | 0.76 | 1.69 |
| 12-21 01:25 | +10 stop | SOL | DOWN | 0.66 | 0.77 | 0.83 |
| 12-21 01:25 | +20 | SOL | DOWN | 0.67 | 0.90 | 2.13 |
| 12-21 01:25 | +15 | SOL | DOWN | 0.64 | 0.90 | 2.37 |
| 12-21 01:25 | +10 | SOL | DOWN | 0.64 | 0.77 | 1.00 |
| 12-21 01:25 | +5 | SOL | DOWN | 0.64 | 0.77 | 1.00 |
| 12-21 01:25 | +10 stop | BTC | DOWN | 0.52 | 0.36 | -1.95 |
| 12-21 01:24 | +10 stop | NEAR | DOWN | 0.61 | 0.37 | -2.74 |
| 12-21 01:24 | +15 | NEAR | DOWN | 0.61 | yes | -6.27 |
| 12-21 01:24 | +10 | NEAR | DOWN | 0.61 | yes | -6.27 |
| 12-21 01:24 | +5 | NEAR | DOWN | 0.61 | 0.66 | 0.17 |
| 12-21 01:24 | +10 stop | BTC | DOWN | 0.57 | 0.67 | 0.66 |
| 12-21 01:24 | +5 | ZEC | DOWN | 0.55 | yes | -5.68 |
| 12-21 01:24 | +5 | DOGE | DOWN | 0.60 | yes | -6.17 |

# Range-Scalp Bot

*Updated Wed Dec 23 08:05 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 97161 | 84753 | 12408 (251) | 6 | $-26176.05 | -4.3% |
| **+10¢** | 71923 | 57403 | 14520 (307) | 7 | $-24822.78 | -5.5% |
| **+15¢** | 60206 | 44586 | 15620 (391) | 8 | $-22272.78 | -5.9% |
| **+20¢** | 53536 | 37106 | 16430 (483) | 9 | $-20100.14 | -6.0% |
| **+10¢ (15¢ stop)** | 117226 | 116884 | 342 (203) | 5 | $-42257.77 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-23 08:05 | +5 | HYPE | UP | 0.59 | open |  |
| 12-23 08:04 | +10 stop | DOGE | DOWN | 0.58 | 0.71 | 0.97 |
| 12-23 08:03 | +10 stop | NEAR | DOWN | 0.68 | open |  |
| 12-23 08:03 | +10 stop | BTC | UP | 0.52 | 0.26 | -2.92 |
| 12-23 08:03 | +10 stop | ZEC | DOWN | 0.66 | 0.49 | -2.04 |
| 12-23 08:03 | +5 | ZEC | DOWN | 0.66 | open |  |
| 12-23 08:03 | +5 | XRP | UP | 0.57 | open |  |
| 12-23 08:03 | +10 stop | HYPE | UP | 0.61 | open |  |
| 12-23 08:03 | +20 | HYPE | UP | 0.61 | open |  |
| 12-23 08:03 | +15 | HYPE | UP | 0.61 | open |  |
| 12-23 08:03 | +10 | HYPE | UP | 0.61 | open |  |
| 12-23 08:03 | +5 | HYPE | UP | 0.61 | 0.67 | 0.27 |
| 12-23 08:03 | +10 stop | BNB | UP | 0.66 | open |  |
| 12-23 08:03 | +10 | BNB | UP | 0.66 | open |  |
| 12-23 08:03 | +10 stop | ZEC | DOWN | 0.59 | 0.69 | 0.68 |
| 12-23 08:03 | +20 | ZEC | DOWN | 0.59 | open |  |
| 12-23 08:03 | +15 | ZEC | DOWN | 0.59 | open |  |
| 12-23 08:03 | +5 | ZEC | DOWN | 0.59 | 0.69 | 0.68 |
| 12-23 08:03 | +10 stop | DOGE | UP | 0.63 | 0.44 | -2.24 |
| 12-23 08:03 | +10 | DOGE | UP | 0.63 | open |  |
| 12-23 08:03 | +5 | DOGE | UP | 0.63 | open |  |
| 12-23 08:03 | +5 | BNB | UP | 0.65 | open |  |
| 12-23 08:02 | +10 stop | ETH | DOWN | 0.58 | 0.75 | 1.38 |
| 12-23 08:02 | +20 | ETH | DOWN | 0.58 | open |  |
| 12-23 08:02 | +15 | ETH | DOWN | 0.58 | 0.75 | 1.38 |
| 12-23 08:02 | +10 | ETH | DOWN | 0.58 | 0.75 | 1.38 |
| 12-23 08:02 | +5 | ETH | DOWN | 0.58 | 0.67 | 0.56 |
| 12-23 08:02 | +10 | ZEC | DOWN | 0.71 | open |  |
| 12-23 08:02 | +5 | ZEC | DOWN | 0.71 | 0.76 | 0.22 |
| 12-23 08:01 | +5 | NEAR | UP | 0.58 | open |  |
| 12-23 08:01 | +5 | XRP | UP | 0.50 | 0.55 | 0.14 |
| 12-23 08:01 | +10 stop | DOGE | UP | 0.47 | 0.60 | 0.95 |
| 12-23 08:01 | +20 | DOGE | UP | 0.47 | open |  |
| 12-23 08:01 | +15 | DOGE | UP | 0.47 | open |  |
| 12-23 08:01 | +10 | DOGE | UP | 0.47 | 0.60 | 0.95 |
| 12-23 08:01 | +5 | DOGE | UP | 0.49 | 0.60 | 0.75 |
| 12-23 08:01 | +10 stop | BNB | UP | 0.53 | 0.63 | 0.65 |
| 12-23 08:01 | +20 | BNB | UP | 0.53 | open |  |
| 12-23 08:01 | +15 | BNB | UP | 0.53 | open |  |
| 12-23 08:01 | +10 | BNB | UP | 0.53 | 0.63 | 0.65 |

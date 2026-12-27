# Range-Scalp Bot

*Updated Sun Dec 27 17:22 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 103525 | 90371 | 13154 (270) | 6 | $-27433.99 | -4.2% |
| **+10¢** | 76512 | 61088 | 15424 (329) | 7 | $-26184.08 | -5.4% |
| **+15¢** | 63993 | 47421 | 16572 (413) | 7 | $-23348.96 | -5.8% |
| **+20¢** | 56928 | 39485 | 17443 (513) | 7 | $-21031.38 | -5.9% |
| **+10¢ (15¢ stop)** | 124530 | 124164 | 366 (219) | 7 | $-44186.96 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-27 17:22 | +10 stop | BNB | DOWN | 0.67 | open |  |
| 12-27 17:22 | +10 stop | ETH | UP | 0.68 | open |  |
| 12-27 17:22 | +10 | ETH | UP | 0.67 | open |  |
| 12-27 17:22 | +10 stop | ZEC | UP | 0.61 | open |  |
| 12-27 17:22 | +10 stop | HYPE | UP | 0.62 | open |  |
| 12-27 17:21 | +20 | ETH | UP | 0.71 | open |  |
| 12-27 17:21 | +5 | ETH | UP | 0.71 | open |  |
| 12-27 17:21 | +10 stop | NEAR | UP | 0.66 | open |  |
| 12-27 17:21 | +10 stop | SOL | UP | 0.67 | open |  |
| 12-27 17:21 | +15 | ETH | UP | 0.68 | open |  |
| 12-27 17:20 | +10 stop | ETH | UP | 0.61 | 0.71 | 0.68 |
| 12-27 17:20 | +10 | ETH | UP | 0.61 | 0.71 | 0.68 |
| 12-27 17:20 | +5 | ETH | UP | 0.61 | 0.69 | 0.48 |
| 12-27 17:20 | +10 stop | HYPE | DOWN | 0.58 | 0.42 | -1.96 |
| 12-27 17:20 | +15 | HYPE | DOWN | 0.58 | open |  |
| 12-27 17:20 | +10 | HYPE | DOWN | 0.57 | open |  |
| 12-27 17:20 | +5 | HYPE | DOWN | 0.58 | open |  |
| 12-27 17:20 | +5 | SOL | DOWN | 0.59 | open |  |
| 12-27 17:20 | +10 stop | DOGE | UP | 0.67 | 0.78 | 0.81 |
| 12-27 17:20 | +15 | ZEC | DOWN | 0.63 | open |  |
| 12-27 17:20 | +5 | SOL | DOWN | 0.60 | 0.68 | 0.47 |
| 12-27 17:19 | +5 | NEAR | DOWN | 0.66 | open |  |
| 12-27 17:19 | +10 stop | ZEC | DOWN | 0.70 | 0.43 | -3.03 |
| 12-27 17:19 | +10 | ZEC | DOWN | 0.70 | open |  |
| 12-27 17:19 | +10 stop | BTC | DOWN | 0.60 | open |  |
| 12-27 17:19 | +5 | ZEC | DOWN | 0.66 | open |  |
| 12-27 17:19 | +5 | BNB | DOWN | 0.61 | 0.66 | 0.17 |
| 12-27 17:19 | +10 stop | SOL | DOWN | 0.65 | 0.38 | -3.03 |
| 12-27 17:19 | +20 | SOL | DOWN | 0.65 | open |  |
| 12-27 17:19 | +15 | SOL | DOWN | 0.65 | open |  |
| 12-27 17:19 | +10 | SOL | DOWN | 0.65 | open |  |
| 12-27 17:19 | +5 | SOL | DOWN | 0.64 | 0.69 | 0.18 |
| 12-27 17:18 | +5 | DOGE | UP | 0.55 | 0.64 | 0.55 |
| 12-27 17:18 | +5 | BNB | UP | 0.40 | 0.56 | 1.25 |
| 12-27 17:18 | +10 stop | BTC | UP | 0.46 | 0.57 | 0.74 |
| 12-27 17:18 | +10 stop | ETH | UP | 0.44 | 0.54 | 0.64 |
| 12-27 17:18 | +20 | ETH | UP | 0.44 | 0.69 | 2.17 |
| 12-27 17:18 | +15 | ETH | UP | 0.44 | 0.61 | 1.35 |
| 12-27 17:18 | +10 | ETH | UP | 0.44 | 0.54 | 0.64 |
| 12-27 17:18 | +5 | ETH | UP | 0.44 | 0.54 | 0.64 |

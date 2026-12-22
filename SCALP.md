# Range-Scalp Bot

*Updated Tue Dec 22 23:44 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 96583 | 84253 | 12330 (251) | 3 | $-25957.86 | -4.3% |
| **+10¢** | 71508 | 57078 | 14430 (307) | 4 | $-24603.44 | -5.5% |
| **+15¢** | 59855 | 44329 | 15526 (391) | 4 | $-22102.02 | -5.9% |
| **+20¢** | 53212 | 36879 | 16333 (481) | 4 | $-19996.35 | -6.0% |
| **+10¢ (15¢ stop)** | 116572 | 116230 | 342 (203) | 0 | $-42079.50 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-22 23:39 | +10 stop | XRP | DOWN | 0.69 | 0.80 | 0.83 |
| 12-22 23:39 | +10 stop | BNB | DOWN | 0.55 | 0.73 | 1.53 |
| 12-22 23:38 | +10 stop | DOGE | DOWN | 0.68 | 0.85 | 1.45 |
| 12-22 23:38 | +10 stop | BNB | UP | 0.62 | 0.45 | -2.05 |
| 12-22 23:38 | +10 | BNB | UP | 0.63 | open |  |
| 12-22 23:37 | +10 stop | BTC | DOWN | 0.71 | 0.81 | 0.74 |
| 12-22 23:37 | +15 | BTC | DOWN | 0.70 | 0.86 | 1.36 |
| 12-22 23:37 | +5 | BTC | DOWN | 0.70 | 0.75 | 0.21 |
| 12-22 23:37 | +5 | XRP | UP | 0.64 | open |  |
| 12-22 23:37 | +10 stop | SOL | DOWN | 0.64 | 0.77 | 1.03 |
| 12-22 23:37 | +5 | SOL | DOWN | 0.63 | 0.68 | 0.17 |
| 12-22 23:37 | +5 | BNB | UP | 0.69 | open |  |
| 12-22 23:37 | +10 stop | ETH | DOWN | 0.58 | 0.77 | 1.59 |
| 12-22 23:37 | +10 stop | DOGE | DOWN | 0.63 | 0.44 | -2.25 |
| 12-22 23:36 | +15 | XRP | UP | 0.55 | open |  |
| 12-22 23:36 | +5 | XRP | UP | 0.55 | 0.60 | 0.15 |
| 12-22 23:36 | +10 stop | BNB | UP | 0.58 | 0.68 | 0.66 |
| 12-22 23:36 | +20 | BNB | UP | 0.58 | open |  |
| 12-22 23:36 | +15 | BNB | UP | 0.58 | open |  |
| 12-22 23:36 | +10 | BNB | UP | 0.58 | 0.68 | 0.66 |
| 12-22 23:36 | +5 | BNB | UP | 0.58 | 0.64 | 0.25 |
| 12-22 23:36 | +10 stop | ETH | UP | 0.54 | 0.39 | -1.85 |
| 12-22 23:36 | +10 | ETH | UP | 0.54 | open |  |
| 12-22 23:35 | +10 stop | ZEC | DOWN | 0.63 | 0.73 | 0.70 |
| 12-22 23:35 | +5 | ETH | UP | 0.61 | open |  |
| 12-22 23:35 | +10 stop | BTC | DOWN | 0.51 | 0.66 | 1.16 |
| 12-22 23:34 | +10 stop | XRP | UP | 0.69 | 0.47 | -2.53 |
| 12-22 23:34 | +10 | XRP | UP | 0.69 | open |  |
| 12-22 23:33 | +10 stop | DOGE | UP | 0.61 | 0.44 | -2.05 |
| 12-22 23:33 | +10 | DOGE | UP | 0.61 | 0.95 | 3.24 |
| 12-22 23:33 | +5 | SOL | DOWN | 0.57 | 0.64 | 0.35 |
| 12-22 23:33 | +5 | NEAR | DOWN | 0.58 | 0.70 | 0.87 |
| 12-22 23:33 | +10 stop | BNB | UP | 0.64 | 0.78 | 1.10 |
| 12-22 23:33 | +10 | BNB | UP | 0.64 | 0.78 | 1.10 |
| 12-22 23:33 | +5 | BNB | UP | 0.64 | 0.69 | 0.18 |
| 12-22 23:33 | +10 stop | ETH | UP | 0.48 | 0.61 | 0.95 |
| 12-22 23:33 | +20 | ETH | UP | 0.48 | open |  |
| 12-22 23:33 | +15 | ETH | UP | 0.48 | open |  |
| 12-22 23:33 | +10 | ETH | UP | 0.48 | 0.61 | 0.95 |
| 12-22 23:33 | +5 | ETH | UP | 0.48 | 0.57 | 0.54 |

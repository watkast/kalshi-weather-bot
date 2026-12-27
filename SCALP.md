# Range-Scalp Bot

*Updated Sun Dec 27 22:09 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 103845 | 90642 | 13203 (270) | 4 | $-27597.28 | -4.2% |
| **+10¢** | 76748 | 61265 | 15483 (329) | 4 | $-26365.64 | -5.5% |
| **+15¢** | 64183 | 47548 | 16635 (413) | 4 | $-23529.14 | -5.8% |
| **+20¢** | 57105 | 39600 | 17505 (513) | 4 | $-21178.42 | -5.9% |
| **+10¢ (15¢ stop)** | 124933 | 124566 | 367 (219) | 0 | $-44333.50 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-27 22:05 | +10 stop | BTC | UP | 0.68 | 0.80 | 0.92 |
| 12-27 22:04 | +10 stop | ETH | UP | 0.63 | 0.77 | 1.10 |
| 12-27 22:04 | +10 stop | SOL | UP | 0.62 | 0.72 | 0.68 |
| 12-27 22:04 | +10 stop | BNB | UP | 0.58 | 0.70 | 0.87 |
| 12-27 22:03 | +10 stop | SOL | DOWN | 0.56 | 0.41 | -1.85 |
| 12-27 22:03 | +20 | SOL | DOWN | 0.56 | open |  |
| 12-27 22:03 | +15 | SOL | DOWN | 0.56 | open |  |
| 12-27 22:03 | +10 | SOL | DOWN | 0.56 | open |  |
| 12-27 22:03 | +5 | SOL | DOWN | 0.56 | open |  |
| 12-27 22:02 | +5 | NEAR | UP | 0.64 | 0.69 | 0.18 |
| 12-27 22:02 | +10 stop | HYPE | UP | 0.52 | 0.70 | 1.47 |
| 12-27 22:02 | +10 stop | BTC | DOWN | 0.55 | 0.40 | -1.85 |
| 12-27 22:02 | +20 | BTC | DOWN | 0.55 | open |  |
| 12-27 22:02 | +15 | BTC | DOWN | 0.55 | open |  |
| 12-27 22:02 | +10 | BTC | DOWN | 0.55 | open |  |
| 12-27 22:02 | +5 | BTC | DOWN | 0.55 | open |  |
| 12-27 22:02 | +10 stop | BNB | DOWN | 0.62 | 0.45 | -2.05 |
| 12-27 22:02 | +10 | BNB | DOWN | 0.62 | open |  |
| 12-27 22:02 | +5 | BNB | DOWN | 0.62 | open |  |
| 12-27 22:02 | +10 stop | ETH | DOWN | 0.60 | 0.45 | -1.85 |
| 12-27 22:02 | +20 | ETH | DOWN | 0.60 | open |  |
| 12-27 22:02 | +15 | ETH | DOWN | 0.60 | open |  |
| 12-27 22:02 | +10 | ETH | DOWN | 0.60 | open |  |
| 12-27 22:02 | +5 | ETH | DOWN | 0.60 | open |  |
| 12-27 22:02 | +10 stop | NEAR | UP | 0.56 | 0.69 | 0.97 |
| 12-27 22:02 | +20 | NEAR | UP | 0.56 | 0.79 | 2.00 |
| 12-27 22:02 | +15 | NEAR | UP | 0.56 | 0.79 | 2.00 |
| 12-27 22:02 | +10 | NEAR | UP | 0.56 | 0.69 | 0.97 |
| 12-27 22:02 | +5 | NEAR | UP | 0.56 | 0.63 | 0.35 |
| 12-27 22:01 | +10 stop | ZEC | UP | 0.69 | 0.79 | 0.73 |
| 12-27 22:01 | +20 | ZEC | UP | 0.69 | 0.91 | 1.98 |
| 12-27 22:01 | +15 | ZEC | UP | 0.69 | 0.86 | 1.46 |
| 12-27 22:01 | +10 | ZEC | UP | 0.69 | 0.79 | 0.73 |
| 12-27 22:01 | +5 | ZEC | UP | 0.69 | 0.74 | 0.21 |
| 12-27 22:01 | +10 stop | BNB | DOWN | 0.55 | 0.65 | 0.66 |
| 12-27 22:01 | +20 | BNB | DOWN | 0.55 | open |  |
| 12-27 22:01 | +15 | BNB | DOWN | 0.55 | open |  |
| 12-27 22:01 | +10 | BNB | DOWN | 0.55 | 0.65 | 0.66 |
| 12-27 22:01 | +5 | BNB | DOWN | 0.55 | 0.65 | 0.66 |
| 12-27 22:01 | +10 stop | DOGE | UP | 0.68 | 0.78 | 0.71 |

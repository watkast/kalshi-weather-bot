# Range-Scalp Bot

*Updated Sat Dec 26 17:05 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 101820 | 88863 | 12957 (268) | 6 | $-27064.93 | -4.2% |
| **+10¢** | 75288 | 60101 | 15187 (327) | 7 | $-25803.71 | -5.5% |
| **+15¢** | 62967 | 46648 | 16319 (410) | 9 | $-23071.28 | -5.8% |
| **+20¢** | 56011 | 38831 | 17180 (509) | 9 | $-20813.40 | -5.9% |
| **+10¢ (15¢ stop)** | 122562 | 122196 | 366 (219) | 3 | $-43629.48 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-26 17:04 | +5 | BTC | UP | 0.55 | open |  |
| 12-26 17:04 | +10 stop | NEAR | DOWN | 0.61 | 0.73 | 0.92 |
| 12-26 17:04 | +5 | ZEC | UP | 0.71 | open |  |
| 12-26 17:03 | +10 stop | BTC | UP | 0.68 | open |  |
| 12-26 17:03 | +20 | BTC | UP | 0.68 | open |  |
| 12-26 17:03 | +15 | BTC | UP | 0.68 | open |  |
| 12-26 17:03 | +10 | BTC | UP | 0.68 | open |  |
| 12-26 17:03 | +5 | BTC | UP | 0.68 | 0.73 | 0.20 |
| 12-26 17:02 | +10 stop | HYPE | DOWN | 0.63 | 0.74 | 0.79 |
| 12-26 17:02 | +20 | HYPE | DOWN | 0.63 | open |  |
| 12-26 17:02 | +15 | HYPE | DOWN | 0.64 | open |  |
| 12-26 17:02 | +10 | HYPE | DOWN | 0.64 | 0.74 | 0.69 |
| 12-26 17:02 | +5 | HYPE | DOWN | 0.64 | 0.70 | 0.28 |
| 12-26 17:02 | +10 stop | XRP | UP | 0.66 | 0.43 | -2.64 |
| 12-26 17:02 | +20 | XRP | UP | 0.66 | open |  |
| 12-26 17:02 | +15 | XRP | UP | 0.66 | open |  |
| 12-26 17:02 | +10 | XRP | UP | 0.66 | open |  |
| 12-26 17:02 | +5 | XRP | UP | 0.66 | open |  |
| 12-26 17:02 | +10 stop | ZEC | UP | 0.65 | open |  |
| 12-26 17:02 | +20 | ZEC | UP | 0.65 | open |  |
| 12-26 17:02 | +15 | ZEC | UP | 0.65 | open |  |
| 12-26 17:02 | +10 | ZEC | UP | 0.65 | open |  |
| 12-26 17:02 | +5 | ZEC | UP | 0.65 | 0.70 | 0.19 |
| 12-26 17:01 | +10 stop | NEAR | UP | 0.62 | 0.45 | -2.05 |
| 12-26 17:01 | +20 | NEAR | UP | 0.61 | open |  |
| 12-26 17:01 | +15 | NEAR | UP | 0.61 | open |  |
| 12-26 17:01 | +10 | NEAR | UP | 0.61 | open |  |
| 12-26 17:01 | +5 | NEAR | UP | 0.61 | open |  |
| 12-26 17:01 | +10 stop | SOL | UP | 0.67 | 0.51 | -1.94 |
| 12-26 17:01 | +20 | SOL | UP | 0.67 | open |  |
| 12-26 17:01 | +15 | SOL | UP | 0.67 | open |  |
| 12-26 17:01 | +10 | SOL | UP | 0.67 | open |  |
| 12-26 17:01 | +5 | SOL | UP | 0.67 | open |  |
| 12-26 17:01 | +10 stop | ETH | UP | 0.69 | open |  |
| 12-26 17:01 | +20 | ETH | UP | 0.69 | open |  |
| 12-26 17:01 | +15 | ETH | UP | 0.69 | open |  |
| 12-26 17:01 | +10 | ETH | UP | 0.68 | open |  |
| 12-26 17:01 | +5 | ETH | UP | 0.68 | 0.74 | 0.30 |
| 12-26 17:00 | +10 stop | DOGE | UP | 0.69 | 0.50 | -2.23 |
| 12-26 17:00 | +20 | DOGE | UP | 0.70 | open |  |

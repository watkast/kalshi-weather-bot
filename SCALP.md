# Range-Scalp Bot

*Updated Sat Dec 26 23:32 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 102174 | 89164 | 13010 (268) | 6 | $-27226.97 | -4.2% |
| **+10¢** | 75559 | 60312 | 15247 (327) | 7 | $-25957.10 | -5.5% |
| **+15¢** | 63206 | 46827 | 16379 (410) | 7 | $-23166.08 | -5.8% |
| **+20¢** | 56229 | 38986 | 17243 (509) | 7 | $-20889.30 | -5.9% |
| **+10¢ (15¢ stop)** | 122984 | 122618 | 366 (219) | 4 | $-43745.54 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-26 23:32 | +5 | XRP | UP | 0.46 | 0.58 | 0.84 |
| 12-26 23:32 | +10 stop | DOGE | DOWN | 0.65 | open |  |
| 12-26 23:32 | +20 | DOGE | DOWN | 0.65 | open |  |
| 12-26 23:32 | +15 | DOGE | DOWN | 0.65 | open |  |
| 12-26 23:32 | +10 | DOGE | DOWN | 0.65 | open |  |
| 12-26 23:32 | +5 | DOGE | DOWN | 0.65 | open |  |
| 12-26 23:31 | +10 stop | XRP | UP | 0.51 | open |  |
| 12-26 23:31 | +20 | XRP | UP | 0.51 | open |  |
| 12-26 23:31 | +15 | XRP | UP | 0.51 | open |  |
| 12-26 23:31 | +10 | XRP | UP | 0.51 | open |  |
| 12-26 23:31 | +5 | XRP | UP | 0.51 | 0.57 | 0.24 |
| 12-26 23:31 | +10 stop | BNB | UP | 0.62 | 0.47 | -1.85 |
| 12-26 23:31 | +20 | BNB | UP | 0.62 | open |  |
| 12-26 23:31 | +15 | BNB | UP | 0.62 | open |  |
| 12-26 23:31 | +10 | BNB | UP | 0.62 | open |  |
| 12-26 23:31 | +5 | BNB | UP | 0.62 | open |  |
| 12-26 23:31 | +10 stop | HYPE | UP | 0.63 | open |  |
| 12-26 23:31 | +20 | HYPE | UP | 0.63 | open |  |
| 12-26 23:31 | +15 | HYPE | UP | 0.63 | open |  |
| 12-26 23:31 | +10 | HYPE | UP | 0.63 | open |  |
| 12-26 23:31 | +5 | HYPE | UP | 0.63 | open |  |
| 12-26 23:30 | +10 stop | BTC | UP | 0.59 | 0.39 | -2.34 |
| 12-26 23:30 | +20 | BTC | UP | 0.59 | open |  |
| 12-26 23:30 | +15 | BTC | UP | 0.59 | open |  |
| 12-26 23:30 | +10 | BTC | UP | 0.59 | open |  |
| 12-26 23:30 | +5 | BTC | UP | 0.59 | open |  |
| 12-26 23:30 | +10 stop | ETH | UP | 0.61 | open |  |
| 12-26 23:30 | +20 | ETH | UP | 0.61 | open |  |
| 12-26 23:30 | +15 | ETH | UP | 0.61 | open |  |
| 12-26 23:30 | +10 | ETH | UP | 0.61 | open |  |
| 12-26 23:30 | +5 | ETH | UP | 0.61 | open |  |
| 12-26 23:30 | +10 stop | SOL | UP | 0.57 | 0.35 | -2.54 |
| 12-26 23:30 | +20 | SOL | UP | 0.57 | open |  |
| 12-26 23:30 | +15 | SOL | UP | 0.57 | open |  |
| 12-26 23:30 | +10 | SOL | UP | 0.57 | open |  |
| 12-26 23:30 | +5 | SOL | UP | 0.57 | open |  |
| 12-26 23:27 | +10 stop | HYPE | DOWN | 0.32 | 0.59 | 2.37 |
| 12-26 23:25 | +10 stop | NEAR | UP | 0.52 | 0.62 | 0.65 |
| 12-26 23:23 | +10 stop | HYPE | DOWN | 0.69 | 0.51 | -2.13 |
| 12-26 23:22 | +10 stop | NEAR | DOWN | 0.67 | 0.78 | 0.83 |

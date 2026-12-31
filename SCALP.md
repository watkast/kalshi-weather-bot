# Range-Scalp Bot

*Updated Thu Dec 31 00:56 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 107552 | 93833 | 13719 (283) | 4 | $-28864.86 | -4.3% |
| **+10¢** | 79509 | 63428 | 16081 (352) | 4 | $-27504.69 | -5.5% |
| **+15¢** | 66496 | 49209 | 17287 (443) | 5 | $-24653.81 | -5.9% |
| **+20¢** | 59173 | 40993 | 18180 (545) | 6 | $-22161.46 | -6.0% |
| **+10¢ (15¢ stop)** | 129347 | 128959 | 388 (233) | 0 | $-45723.19 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-31 00:55 | +10 stop | XRP | UP | 0.58 | 0.69 | 0.77 |
| 12-31 00:54 | +10 stop | XRP | DOWN | 0.61 | 0.38 | -2.64 |
| 12-31 00:54 | +15 | XRP | DOWN | 0.61 | open |  |
| 12-31 00:54 | +10 | XRP | DOWN | 0.61 | open |  |
| 12-31 00:54 | +5 | XRP | DOWN | 0.60 | open |  |
| 12-31 00:53 | +15 | DOGE | DOWN | 0.58 | open |  |
| 12-31 00:52 | +10 stop | ETH | UP | 0.70 | 0.80 | 0.73 |
| 12-31 00:52 | +10 | ETH | UP | 0.70 | 0.80 | 0.73 |
| 12-31 00:52 | +5 | ETH | UP | 0.70 | 0.75 | 0.21 |
| 12-31 00:52 | +10 stop | HYPE | UP | 0.65 | 0.85 | 1.75 |
| 12-31 00:52 | +5 | SOL | DOWN | 0.68 | open |  |
| 12-31 00:52 | +10 stop | DOGE | DOWN | 0.61 | 0.22 | -4.20 |
| 12-31 00:52 | +10 | DOGE | DOWN | 0.61 | open |  |
| 12-31 00:51 | +5 | DOGE | DOWN | 0.67 | open |  |
| 12-31 00:51 | +10 stop | SOL | DOWN | 0.64 | 0.36 | -3.14 |
| 12-31 00:51 | +20 | SOL | DOWN | 0.64 | open |  |
| 12-31 00:51 | +15 | SOL | DOWN | 0.64 | open |  |
| 12-31 00:51 | +10 | SOL | DOWN | 0.64 | open |  |
| 12-31 00:51 | +5 | SOL | DOWN | 0.64 | 0.70 | 0.28 |
| 12-31 00:51 | +10 stop | XRP | DOWN | 0.54 | 0.66 | 0.86 |
| 12-31 00:51 | +15 | XRP | DOWN | 0.54 | 0.72 | 1.47 |
| 12-31 00:51 | +10 | XRP | DOWN | 0.55 | 0.66 | 0.76 |
| 12-31 00:51 | +5 | XRP | DOWN | 0.53 | 0.66 | 0.96 |
| 12-31 00:50 | +10 stop | BTC | DOWN | 0.61 | 0.78 | 1.40 |
| 12-31 00:50 | +10 | BTC | DOWN | 0.59 | 0.78 | 1.60 |
| 12-31 00:50 | +5 | BTC | DOWN | 0.58 | 0.67 | 0.56 |
| 12-31 00:50 | +10 stop | DOGE | DOWN | 0.52 | 0.65 | 0.96 |
| 12-31 00:50 | +20 | DOGE | DOWN | 0.52 | open |  |
| 12-31 00:50 | +15 | DOGE | DOWN | 0.52 | 0.67 | 1.16 |
| 12-31 00:50 | +10 | DOGE | DOWN | 0.52 | 0.65 | 0.96 |
| 12-31 00:50 | +5 | DOGE | DOWN | 0.48 | 0.59 | 0.75 |
| 12-31 00:50 | +10 stop | BNB | UP | 0.70 | 0.91 | 1.85 |
| 12-31 00:50 | +10 | BNB | UP | 0.70 | 0.91 | 1.85 |
| 12-31 00:50 | +5 | BNB | UP | 0.70 | 0.91 | 1.85 |
| 12-31 00:49 | +10 stop | HYPE | UP | 0.57 | 0.70 | 0.97 |
| 12-31 00:49 | +10 stop | BNB | DOWN | 0.52 | 0.65 | 0.96 |
| 12-31 00:49 | +10 | BNB | DOWN | 0.52 | 0.65 | 0.96 |
| 12-31 00:49 | +5 | BNB | DOWN | 0.51 | 0.65 | 1.06 |
| 12-31 00:48 | +10 stop | HYPE | DOWN | 0.63 | 0.46 | -2.05 |
| 12-31 00:48 | +20 | HYPE | DOWN | 0.63 | open |  |

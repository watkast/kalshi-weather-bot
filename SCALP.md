# Range-Scalp Bot

*Updated Sun Dec 27 02:56 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 102463 | 89419 | 13044 (268) | 3 | $-27312.27 | -4.2% |
| **+10¢** | 75752 | 60462 | 15290 (327) | 5 | $-26072.13 | -5.5% |
| **+15¢** | 63358 | 46931 | 16427 (410) | 5 | $-23293.26 | -5.9% |
| **+20¢** | 56365 | 39071 | 17294 (509) | 6 | $-21022.71 | -6.0% |
| **+10¢ (15¢ stop)** | 123347 | 122981 | 366 (219) | 1 | $-43917.93 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-27 02:56 | +5 | BTC | DOWN | 0.63 | open |  |
| 12-27 02:56 | +10 stop | XRP | UP | 0.50 | 0.66 | 1.26 |
| 12-27 02:56 | +5 | XRP | UP | 0.50 | 0.66 | 1.26 |
| 12-27 02:55 | +10 | DOGE | DOWN | 0.61 | open |  |
| 12-27 02:55 | +5 | DOGE | DOWN | 0.61 | open |  |
| 12-27 02:55 | +10 stop | XRP | DOWN | 0.39 | 0.59 | 1.66 |
| 12-27 02:55 | +5 | XRP | DOWN | 0.39 | 0.59 | 1.66 |
| 12-27 02:54 | +10 stop | BNB | UP | 0.65 | 0.79 | 1.12 |
| 12-27 02:54 | +5 | BNB | UP | 0.65 | 0.74 | 0.60 |
| 12-27 02:54 | +10 stop | BTC | DOWN | 0.57 | open |  |
| 12-27 02:54 | +5 | BTC | DOWN | 0.57 | 0.63 | 0.25 |
| 12-27 02:54 | +10 stop | DOGE | DOWN | 0.69 | 0.53 | -1.93 |
| 12-27 02:53 | +10 stop | NEAR | DOWN | 0.70 | 0.81 | 0.89 |
| 12-27 02:53 | +10 | NEAR | DOWN | 0.70 | 0.81 | 0.89 |
| 12-27 02:53 | +5 | NEAR | DOWN | 0.69 | 0.74 | 0.21 |
| 12-27 02:52 | +10 stop | SOL | DOWN | 0.60 | 0.76 | 1.30 |
| 12-27 02:52 | +15 | SOL | DOWN | 0.60 | 0.76 | 1.30 |
| 12-27 02:52 | +10 | SOL | DOWN | 0.60 | 0.76 | 1.30 |
| 12-27 02:52 | +5 | SOL | DOWN | 0.60 | 0.76 | 1.30 |
| 12-27 02:52 | +10 stop | ZEC | DOWN | 0.62 | 0.72 | 0.68 |
| 12-27 02:52 | +10 stop | BTC | UP | 0.64 | 0.37 | -3.04 |
| 12-27 02:52 | +20 | BTC | UP | 0.64 | open |  |
| 12-27 02:52 | +15 | BTC | UP | 0.64 | open |  |
| 12-27 02:52 | +10 | BTC | UP | 0.64 | open |  |
| 12-27 02:52 | +10 stop | XRP | UP | 0.68 | 0.42 | -2.94 |
| 12-27 02:52 | +10 | XRP | UP | 0.68 | open |  |
| 12-27 02:52 | +5 | XRP | UP | 0.68 | 0.74 | 0.30 |
| 12-27 02:52 | +5 | HYPE | UP | 0.57 | 0.62 | 0.15 |
| 12-27 02:52 | +10 stop | HYPE | UP | 0.58 | 0.35 | -2.68 |
| 12-27 02:51 | +10 stop | DOGE | UP | 0.56 | 0.32 | -2.74 |
| 12-27 02:51 | +10 stop | ETH | UP | 0.53 | 0.32 | -2.44 |
| 12-27 02:50 | +10 stop | DOGE | DOWN | 0.61 | 0.39 | -2.54 |
| 12-27 02:50 | +10 stop | HYPE | DOWN | 0.65 | 0.49 | -1.95 |
| 12-27 02:49 | +5 | NEAR | DOWN | 0.64 | 0.69 | 0.18 |
| 12-27 02:49 | +10 stop | ZEC | DOWN | 0.66 | 0.47 | -2.24 |
| 12-27 02:49 | +10 stop | ETH | DOWN | 0.64 | 0.41 | -2.64 |
| 12-27 02:49 | +10 | XRP | UP | 0.62 | 0.73 | 0.79 |
| 12-27 02:49 | +5 | XRP | UP | 0.62 | 0.73 | 0.79 |
| 12-27 02:48 | +10 stop | BTC | UP | 0.54 | 0.66 | 0.86 |
| 12-27 02:48 | +10 | BTC | UP | 0.54 | 0.66 | 0.86 |

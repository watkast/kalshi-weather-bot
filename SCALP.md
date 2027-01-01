# Range-Scalp Bot

*Updated Fri Jan 01 08:05 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 109266 | 95310 | 13956 (291) | 2 | $-29421.35 | -4.3% |
| **+10¢** | 80768 | 64412 | 16356 (362) | 3 | $-28054.38 | -5.5% |
| **+15¢** | 67519 | 49930 | 17589 (457) | 4 | $-25262.41 | -6.0% |
| **+20¢** | 60079 | 41592 | 18487 (560) | 5 | $-22650.87 | -6.0% |
| **+10¢ (15¢ stop)** | 131353 | 130957 | 396 (239) | 1 | $-46428.43 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 01-01 08:05 | +10 stop | BNB | UP | 0.47 | 0.59 | 0.85 |
| 01-01 08:03 | +10 stop | BNB | DOWN | 0.56 | 0.41 | -1.85 |
| 01-01 08:03 | +5 | BNB | DOWN | 0.58 | open |  |
| 01-01 08:03 | +5 | HYPE | UP | 0.50 | 0.55 | 0.14 |
| 01-01 08:02 | +5 | HYPE | UP | 0.57 | 0.63 | 0.25 |
| 01-01 08:02 | +5 | BNB | UP | 0.52 | 0.58 | 0.24 |
| 01-01 08:02 | +10 stop | SOL | UP | 0.70 | 0.80 | 0.73 |
| 01-01 08:02 | +20 | SOL | UP | 0.70 | open |  |
| 01-01 08:02 | +15 | SOL | UP | 0.70 | open |  |
| 01-01 08:02 | +10 | SOL | UP | 0.70 | 0.80 | 0.73 |
| 01-01 08:02 | +5 | SOL | UP | 0.70 | 0.79 | 0.63 |
| 01-01 08:01 | +10 stop | HYPE | UP | 0.55 | open |  |
| 01-01 08:01 | +20 | HYPE | UP | 0.55 | open |  |
| 01-01 08:01 | +15 | HYPE | UP | 0.55 | open |  |
| 01-01 08:01 | +10 | HYPE | UP | 0.55 | open |  |
| 01-01 08:01 | +5 | HYPE | UP | 0.55 | 0.63 | 0.45 |
| 01-01 08:01 | +10 stop | BNB | UP | 0.57 | 0.36 | -2.45 |
| 01-01 08:01 | +20 | BNB | UP | 0.57 | open |  |
| 01-01 08:01 | +15 | BNB | UP | 0.57 | open |  |
| 01-01 08:01 | +10 | BNB | UP | 0.57 | open |  |
| 01-01 08:01 | +5 | BNB | UP | 0.57 | 0.63 | 0.25 |
| 01-01 08:01 | +10 stop | BTC | UP | 0.53 | 0.38 | -1.85 |
| 01-01 08:01 | +20 | BTC | UP | 0.53 | open |  |
| 01-01 08:01 | +15 | BTC | UP | 0.53 | open |  |
| 01-01 08:01 | +10 | BTC | UP | 0.53 | open |  |
| 01-01 08:01 | +5 | BTC | UP | 0.53 | open |  |
| 01-01 08:01 | +10 stop | ETH | UP | 0.61 | 0.73 | 0.89 |
| 01-01 08:01 | +20 | ETH | UP | 0.61 | open |  |
| 01-01 08:01 | +15 | ETH | UP | 0.61 | 0.79 | 1.51 |
| 01-01 08:01 | +10 | ETH | UP | 0.61 | 0.73 | 0.89 |
| 01-01 08:01 | +5 | ETH | UP | 0.61 | 0.70 | 0.58 |
| 01-01 07:56 | +10 stop | HYPE | DOWN | 0.48 | 0.69 | 1.79 |
| 01-01 07:54 | +10 stop | HYPE | UP | 0.60 | 0.71 | 0.78 |
| 01-01 07:52 | +10 stop | HYPE | UP | 0.62 | 0.46 | -1.95 |
| 01-01 07:50 | +10 stop | ZEC | UP | 0.63 | 0.78 | 1.20 |
| 01-01 07:49 | +10 stop | NEAR | UP | 0.59 | 0.74 | 1.19 |
| 01-01 07:49 | +20 | NEAR | UP | 0.59 | 0.86 | 2.44 |
| 01-01 07:49 | +15 | NEAR | UP | 0.59 | 0.74 | 1.19 |
| 01-01 07:49 | +10 | NEAR | UP | 0.59 | 0.74 | 1.19 |
| 01-01 07:49 | +5 | NEAR | UP | 0.59 | 0.65 | 0.27 |

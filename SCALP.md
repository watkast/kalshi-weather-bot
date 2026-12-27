# Range-Scalp Bot

*Updated Sun Dec 27 05:59 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 102708 | 89638 | 13070 (269) | 1 | $-27335.20 | -4.2% |
| **+10¢** | 75929 | 60604 | 15325 (328) | 2 | $-26116.51 | -5.5% |
| **+15¢** | 63507 | 47043 | 16464 (411) | 2 | $-23323.65 | -5.9% |
| **+20¢** | 56496 | 39166 | 17330 (510) | 4 | $-21029.11 | -5.9% |
| **+10¢ (15¢ stop)** | 123607 | 123241 | 366 (219) | 0 | $-43966.43 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-27 05:56 | +10 stop | BTC | DOWN | 0.59 | 0.81 | 1.92 |
| 12-27 05:56 | +15 | BTC | DOWN | 0.59 | 0.81 | 1.92 |
| 12-27 05:56 | +10 | BTC | DOWN | 0.59 | 0.81 | 1.92 |
| 12-27 05:55 | +10 stop | BTC | UP | 0.43 | 0.69 | 2.27 |
| 12-27 05:55 | +10 | BTC | UP | 0.43 | 0.69 | 2.27 |
| 12-27 05:55 | +5 | BNB | UP | 0.67 | 0.73 | 0.30 |
| 12-27 05:54 | +10 stop | BTC | DOWN | 0.58 | 0.35 | -2.64 |
| 12-27 05:54 | +10 stop | NEAR | DOWN | 0.65 | 0.92 | 2.46 |
| 12-27 05:54 | +5 | BTC | DOWN | 0.61 | 0.81 | 1.72 |
| 12-27 05:54 | +10 stop | BNB | UP | 0.64 | 0.45 | -2.20 |
| 12-27 05:54 | +10 stop | BTC | DOWN | 0.50 | 0.61 | 0.75 |
| 12-27 05:54 | +5 | BTC | DOWN | 0.51 | 0.59 | 0.45 |
| 12-27 05:53 | +10 stop | DOGE | DOWN | 0.68 | 0.91 | 2.09 |
| 12-27 05:53 | +10 stop | BNB | DOWN | 0.59 | 0.34 | -2.83 |
| 12-27 05:52 | +10 stop | NEAR | DOWN | 0.64 | 0.48 | -1.95 |
| 12-27 05:52 | +5 | NEAR | DOWN | 0.64 | 0.92 | 2.55 |
| 12-27 05:52 | +5 | NEAR | UP | 0.50 | 0.65 | 1.16 |
| 12-27 05:51 | +10 stop | HYPE | DOWN | 0.57 | 0.67 | 0.66 |
| 12-27 05:51 | +10 | HYPE | DOWN | 0.57 | 0.67 | 0.66 |
| 12-27 05:51 | +5 | BNB | UP | 0.63 | 0.68 | 0.17 |
| 12-27 05:51 | +5 | HYPE | DOWN | 0.63 | 0.81 | 1.48 |
| 12-27 05:51 | +5 | NEAR | UP | 0.62 | 0.69 | 0.38 |
| 12-27 05:49 | +5 | XRP | DOWN | 0.57 | 0.66 | 0.56 |
| 12-27 05:49 | +10 stop | NEAR | UP | 0.66 | 0.46 | -2.34 |
| 12-27 05:49 | +20 | NEAR | UP | 0.66 | open |  |
| 12-27 05:49 | +15 | NEAR | UP | 0.66 | open |  |
| 12-27 05:49 | +10 | NEAR | UP | 0.66 | open |  |
| 12-27 05:49 | +5 | NEAR | UP | 0.66 | 0.71 | 0.19 |
| 12-27 05:49 | +10 stop | ZEC | DOWN | 0.60 | 0.71 | 0.78 |
| 12-27 05:49 | +10 stop | SOL | DOWN | 0.54 | 0.66 | 0.86 |
| 12-27 05:49 | +20 | SOL | DOWN | 0.54 | 0.75 | 1.78 |
| 12-27 05:49 | +15 | SOL | DOWN | 0.54 | 0.75 | 1.78 |
| 12-27 05:49 | +10 | SOL | DOWN | 0.54 | 0.66 | 0.86 |
| 12-27 05:49 | +5 | SOL | DOWN | 0.54 | 0.66 | 0.86 |
| 12-27 05:49 | +10 stop | DOGE | UP | 0.54 | 0.33 | -2.44 |
| 12-27 05:49 | +10 | DOGE | UP | 0.54 | open |  |
| 12-27 05:48 | +10 stop | BTC | UP | 0.52 | 0.29 | -2.63 |
| 12-27 05:48 | +20 | BTC | UP | 0.52 | open |  |
| 12-27 05:48 | +15 | BTC | UP | 0.52 | 0.69 | 1.37 |
| 12-27 05:48 | +10 | BTC | UP | 0.52 | 0.64 | 0.85 |

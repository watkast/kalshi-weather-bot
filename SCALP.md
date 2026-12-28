# Range-Scalp Bot

*Updated Mon Dec 28 08:52 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 104520 | 91217 | 13303 (271) | 3 | $-27865.68 | -4.2% |
| **+10¢** | 77261 | 61667 | 15594 (331) | 6 | $-26600.69 | -5.5% |
| **+15¢** | 64622 | 47865 | 16757 (415) | 7 | $-23759.70 | -5.9% |
| **+20¢** | 57513 | 39881 | 17632 (515) | 7 | $-21366.01 | -5.9% |
| **+10¢ (15¢ stop)** | 125765 | 125398 | 367 (219) | 3 | $-44550.40 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-28 08:52 | +10 stop | SOL | DOWN | 0.62 | open |  |
| 12-28 08:51 | +10 stop | ETH | DOWN | 0.64 | 0.78 | 1.10 |
| 12-28 08:51 | +5 | ETH | DOWN | 0.64 | 0.78 | 1.10 |
| 12-28 08:51 | +5 | SOL | DOWN | 0.55 | 0.60 | 0.15 |
| 12-28 08:50 | +10 stop | BNB | UP | 0.71 | open |  |
| 12-28 08:50 | +10 stop | XRP | DOWN | 0.57 | 0.68 | 0.76 |
| 12-28 08:50 | +10 | XRP | DOWN | 0.56 | 0.68 | 0.86 |
| 12-28 08:50 | +5 | XRP | DOWN | 0.61 | 0.68 | 0.37 |
| 12-28 08:50 | +10 stop | ETH | DOWN | 0.66 | 0.78 | 0.91 |
| 12-28 08:50 | +5 | ETH | DOWN | 0.66 | 0.78 | 0.91 |
| 12-28 08:50 | +10 stop | XRP | UP | 0.55 | 0.66 | 0.76 |
| 12-28 08:50 | +15 | XRP | UP | 0.55 | open |  |
| 12-28 08:50 | +10 | XRP | UP | 0.55 | 0.66 | 0.76 |
| 12-28 08:50 | +5 | XRP | UP | 0.55 | 0.66 | 0.76 |
| 12-28 08:49 | +10 stop | HYPE | UP | 0.67 | open |  |
| 12-28 08:49 | +20 | HYPE | UP | 0.67 | open |  |
| 12-28 08:49 | +15 | HYPE | UP | 0.67 | open |  |
| 12-28 08:49 | +10 | HYPE | UP | 0.67 | open |  |
| 12-28 08:49 | +5 | HYPE | UP | 0.67 | 0.76 | 0.61 |
| 12-28 08:49 | +10 stop | DOGE | DOWN | 0.66 | 0.77 | 0.81 |
| 12-28 08:49 | +10 stop | BTC | UP | 0.60 | 0.74 | 1.09 |
| 12-28 08:49 | +20 | BTC | UP | 0.60 | 0.81 | 1.82 |
| 12-28 08:49 | +15 | BTC | UP | 0.60 | 0.81 | 1.82 |
| 12-28 08:49 | +10 | BTC | UP | 0.59 | 0.74 | 1.19 |
| 12-28 08:49 | +5 | BTC | UP | 0.59 | 0.74 | 1.19 |
| 12-28 08:49 | +10 stop | SOL | DOWN | 0.62 | 0.45 | -2.05 |
| 12-28 08:49 | +10 | SOL | DOWN | 0.62 | open |  |
| 12-28 08:49 | +5 | SOL | DOWN | 0.62 | 0.70 | 0.48 |
| 12-28 08:48 | +10 stop | BNB | UP | 0.68 | 0.52 | -1.94 |
| 12-28 08:48 | +20 | BNB | UP | 0.68 | open |  |
| 12-28 08:48 | +15 | BNB | UP | 0.69 | open |  |
| 12-28 08:48 | +10 | BNB | UP | 0.69 | open |  |
| 12-28 08:48 | +5 | BNB | UP | 0.69 | open |  |
| 12-28 08:48 | +10 stop | DOGE | DOWN | 0.56 | 0.68 | 0.86 |
| 12-28 08:47 | +10 stop | NEAR | UP | 0.52 | 0.34 | -2.14 |
| 12-28 08:47 | +10 stop | SOL | UP | 0.56 | 0.68 | 0.86 |
| 12-28 08:47 | +15 | SOL | UP | 0.56 | open |  |
| 12-28 08:47 | +10 | SOL | UP | 0.56 | 0.68 | 0.86 |
| 12-28 08:47 | +5 | SOL | UP | 0.56 | 0.68 | 0.86 |
| 12-28 08:47 | +10 stop | DOGE | UP | 0.67 | 0.45 | -2.54 |

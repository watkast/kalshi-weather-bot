# Range-Scalp Bot

*Updated Sun Dec 20 00:40 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 92396 | 80595 | 11801 (241) | 2 | $-24818.22 | -4.3% |
| **+10¢** | 68500 | 54693 | 13807 (298) | 2 | $-23424.41 | -5.4% |
| **+15¢** | 57344 | 42486 | 14858 (381) | 2 | $-21006.71 | -5.8% |
| **+20¢** | 51011 | 35389 | 15622 (465) | 3 | $-18908.99 | -5.9% |
| **+10¢ (15¢ stop)** | 111717 | 111394 | 323 (194) | 0 | $-40526.52 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-20 00:37 | +10 stop | XRP | UP | 0.68 | 0.89 | 1.87 |
| 12-20 00:37 | +20 | XRP | UP | 0.68 | 0.89 | 1.87 |
| 12-20 00:37 | +15 | XRP | UP | 0.68 | 0.89 | 1.87 |
| 12-20 00:37 | +10 | XRP | UP | 0.68 | 0.89 | 1.87 |
| 12-20 00:37 | +5 | XRP | UP | 0.68 | 0.75 | 0.40 |
| 12-20 00:37 | +10 stop | SOL | UP | 0.64 | 0.81 | 1.42 |
| 12-20 00:36 | +5 | DOGE | UP | 0.71 | 0.81 | 0.76 |
| 12-20 00:36 | +10 stop | ZEC | UP | 0.70 | 0.80 | 0.74 |
| 12-20 00:36 | +5 | ZEC | UP | 0.69 | 0.74 | 0.21 |
| 12-20 00:35 | +10 stop | DOGE | UP | 0.71 | 0.81 | 0.74 |
| 12-20 00:34 | +10 stop | HYPE | UP | 0.68 | 0.80 | 0.92 |
| 12-20 00:34 | +10 stop | BNB | UP | 0.68 | 0.80 | 0.92 |
| 12-20 00:34 | +10 stop | DOGE | UP | 0.56 | 0.67 | 0.76 |
| 12-20 00:33 | +10 stop | ZEC | UP | 0.61 | 0.71 | 0.68 |
| 12-20 00:33 | +10 stop | SOL | UP | 0.64 | 0.81 | 1.42 |
| 12-20 00:33 | +5 | HYPE | DOWN | 0.56 | open |  |
| 12-20 00:32 | +10 stop | BTC | UP | 0.60 | 0.70 | 0.68 |
| 12-20 00:32 | +10 stop | BNB | UP | 0.55 | 0.65 | 0.66 |
| 12-20 00:32 | +10 stop | ETH | UP | 0.67 | 0.79 | 0.92 |
| 12-20 00:32 | +10 stop | XRP | DOWN | 0.58 | 0.39 | -2.25 |
| 12-20 00:32 | +10 stop | SOL | DOWN | 0.59 | 0.42 | -2.05 |
| 12-20 00:32 | +20 | SOL | DOWN | 0.59 | open |  |
| 12-20 00:32 | +15 | SOL | DOWN | 0.59 | open |  |
| 12-20 00:32 | +10 | SOL | DOWN | 0.59 | open |  |
| 12-20 00:32 | +5 | SOL | DOWN | 0.59 | open |  |
| 12-20 00:32 | +10 stop | ZEC | DOWN | 0.67 | 0.51 | -1.94 |
| 12-20 00:31 | +10 stop | HYPE | DOWN | 0.61 | 0.46 | -1.85 |
| 12-20 00:31 | +20 | HYPE | DOWN | 0.60 | open |  |
| 12-20 00:31 | +15 | HYPE | DOWN | 0.60 | open |  |
| 12-20 00:31 | +10 | HYPE | DOWN | 0.60 | open |  |
| 12-20 00:31 | +5 | HYPE | DOWN | 0.60 | 0.67 | 0.37 |
| 12-20 00:31 | +10 stop | DOGE | UP | 0.64 | 0.48 | -1.95 |
| 12-20 00:31 | +20 | DOGE | UP | 0.64 | open |  |
| 12-20 00:31 | +15 | DOGE | UP | 0.64 | 0.81 | 1.42 |
| 12-20 00:31 | +10 | DOGE | UP | 0.64 | 0.74 | 0.69 |
| 12-20 00:31 | +5 | DOGE | UP | 0.64 | 0.69 | 0.18 |
| 12-20 00:31 | +10 stop | BTC | UP | 0.66 | 0.49 | -2.04 |
| 12-20 00:31 | +20 | BTC | UP | 0.66 | 0.89 | 2.07 |
| 12-20 00:31 | +15 | BTC | UP | 0.66 | 0.82 | 1.33 |
| 12-20 00:31 | +10 | BTC | UP | 0.66 | 0.78 | 0.91 |

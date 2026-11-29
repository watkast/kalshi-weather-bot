# Range-Scalp Bot

*Updated Sun Nov 29 20:57 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 75878 | 66173 | 9705 (172) | 3 | $-20610.74 | -4.3% |
| **+10¢** | 56517 | 45194 | 11323 (219) | 2 | $-19180.30 | -5.4% |
| **+15¢** | 47322 | 35132 | 12190 (278) | 2 | $-17192.87 | -5.8% |
| **+20¢** | 42107 | 29283 | 12824 (347) | 3 | $-15503.69 | -5.9% |
| **+10¢ (15¢ stop)** | 92393 | 92169 | 224 (136) | 0 | $-34222.77 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 11-29 20:56 | +10 | ZEC | DOWN | 0.64 | 0.92 | 2.56 |
| 11-29 20:55 | +10 stop | DOGE | DOWN | 0.66 | 0.32 | -3.72 |
| 11-29 20:55 | +10 stop | BTC | UP | 0.65 | 0.75 | 0.70 |
| 11-29 20:55 | +15 | BTC | UP | 0.65 | 0.80 | 1.22 |
| 11-29 20:55 | +10 | BTC | UP | 0.65 | 0.75 | 0.70 |
| 11-29 20:55 | +5 | BTC | UP | 0.65 | 0.75 | 0.70 |
| 11-29 20:54 | +10 stop | BNB | UP | 0.69 | 0.82 | 1.04 |
| 11-29 20:54 | +10 stop | SOL | DOWN | 0.56 | 0.80 | 2.10 |
| 11-29 20:54 | +10 | SOL | DOWN | 0.56 | 0.80 | 2.10 |
| 11-29 20:54 | +5 | SOL | DOWN | 0.56 | 0.80 | 2.10 |
| 11-29 20:54 | +20 | ZEC | DOWN | 0.64 | 0.92 | 2.56 |
| 11-29 20:54 | +15 | ZEC | DOWN | 0.64 | 0.92 | 2.56 |
| 11-29 20:54 | +10 | ZEC | DOWN | 0.64 | 0.74 | 0.69 |
| 11-29 20:53 | +10 stop | BNB | DOWN | 0.55 | 0.37 | -2.15 |
| 11-29 20:53 | +10 | BNB | DOWN | 0.55 | 0.74 | 1.63 |
| 11-29 20:53 | +5 | BNB | DOWN | 0.55 | 0.74 | 1.63 |
| 11-29 20:52 | +10 stop | XRP | UP | 0.69 | 0.79 | 0.73 |
| 11-29 20:52 | +10 stop | DOGE | DOWN | 0.66 | 0.49 | -2.04 |
| 11-29 20:52 | +15 | DOGE | DOWN | 0.66 | open |  |
| 11-29 20:52 | +10 | DOGE | DOWN | 0.67 | open |  |
| 11-29 20:52 | +5 | DOGE | DOWN | 0.67 | open |  |
| 11-29 20:52 | +10 stop | BNB | DOWN | 0.53 | 0.64 | 0.75 |
| 11-29 20:52 | +15 | BNB | DOWN | 0.53 | 0.74 | 1.78 |
| 11-29 20:52 | +10 | BNB | DOWN | 0.53 | 0.64 | 0.75 |
| 11-29 20:52 | +5 | BNB | DOWN | 0.53 | 0.64 | 0.75 |
| 11-29 20:51 | +10 stop | ETH | DOWN | 0.58 | 0.34 | -2.74 |
| 11-29 20:51 | +10 stop | XRP | DOWN | 0.65 | 0.45 | -2.34 |
| 11-29 20:51 | +10 stop | ZEC | DOWN | 0.68 | 0.92 | 2.17 |
| 11-29 20:50 | +10 stop | SOL | DOWN | 0.62 | 0.74 | 0.89 |
| 11-29 20:50 | +5 | BTC | UP | 0.59 | 0.70 | 0.78 |
| 11-29 20:49 | +10 stop | BNB | UP | 0.54 | 0.28 | -2.93 |
| 11-29 20:49 | +10 stop | ZEC | UP | 0.60 | 0.42 | -2.15 |
| 11-29 20:49 | +10 stop | ETH | UP | 0.58 | 0.42 | -1.96 |
| 11-29 20:49 | +10 | ETH | UP | 0.58 | 0.70 | 0.87 |
| 11-29 20:48 | +5 | ETH | UP | 0.62 | 0.70 | 0.48 |
| 11-29 20:48 | +5 | ZEC | UP | 0.64 | open |  |
| 11-29 20:48 | +10 stop | BTC | UP | 0.54 | 0.70 | 1.27 |
| 11-29 20:48 | +20 | BTC | UP | 0.54 | 0.75 | 1.78 |
| 11-29 20:48 | +15 | BTC | UP | 0.54 | 0.70 | 1.27 |
| 11-29 20:48 | +10 | BTC | UP | 0.54 | 0.70 | 1.27 |

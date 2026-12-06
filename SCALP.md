# Range-Scalp Bot

*Updated Sun Dec 06 23:30 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 81037 | 70684 | 10353 (187) | 1 | $-21957.69 | -4.3% |
| **+10¢** | 60250 | 48128 | 12122 (233) | 1 | $-20814.47 | -5.5% |
| **+15¢** | 50478 | 37430 | 13048 (295) | 3 | $-18747.03 | -5.9% |
| **+20¢** | 44928 | 31202 | 13726 (369) | 4 | $-16940.22 | -6.0% |
| **+10¢ (15¢ stop)** | 98410 | 98161 | 249 (149) | 0 | $-36276.45 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-06 23:28 | +10 stop | SOL | DOWN | 0.19 | 0.68 | 4.63 |
| 12-06 23:28 | +20 | SOL | DOWN | 0.20 | 0.68 | 4.52 |
| 12-06 23:28 | +15 | SOL | DOWN | 0.17 | 0.68 | 4.84 |
| 12-06 23:28 | +10 | SOL | DOWN | 0.17 | 0.68 | 4.84 |
| 12-06 23:28 | +5 | SOL | DOWN | 0.16 | 0.68 | 4.94 |
| 12-06 23:27 | +10 stop | DOGE | DOWN | 0.53 | 0.23 | -3.29 |
| 12-06 23:27 | +20 | DOGE | DOWN | 0.49 | open |  |
| 12-06 23:27 | +15 | DOGE | DOWN | 0.49 | open |  |
| 12-06 23:27 | +10 | DOGE | DOWN | 0.49 | 0.59 | 0.69 |
| 12-06 23:27 | +5 | DOGE | DOWN | 0.49 | 0.54 | 0.14 |
| 12-06 23:27 | +10 stop | ETH | DOWN | 0.65 | 0.75 | 0.70 |
| 12-06 23:27 | +20 | ETH | DOWN | 0.65 | open |  |
| 12-06 23:27 | +15 | ETH | DOWN | 0.65 | open |  |
| 12-06 23:27 | +10 | ETH | DOWN | 0.65 | 0.75 | 0.70 |
| 12-06 23:27 | +5 | ETH | DOWN | 0.65 | 0.75 | 0.70 |
| 12-06 23:26 | +10 stop | BNB | DOWN | 0.64 | 0.74 | 0.69 |
| 12-06 23:26 | +20 | BNB | DOWN | 0.64 | open |  |
| 12-06 23:26 | +15 | BNB | DOWN | 0.64 | 0.80 | 1.36 |
| 12-06 23:26 | +10 | BNB | DOWN | 0.64 | 0.74 | 0.69 |
| 12-06 23:26 | +5 | BNB | DOWN | 0.64 | 0.74 | 0.69 |
| 12-06 23:25 | +10 stop | BTC | UP | 0.66 | 0.84 | 1.54 |
| 12-06 23:21 | +10 stop | HYPE | DOWN | 0.50 | 0.21 | -3.20 |
| 12-06 23:21 | +10 stop | BTC | DOWN | 0.59 | 0.42 | -2.05 |
| 12-06 23:20 | +10 stop | HYPE | UP | 0.64 | 0.45 | -2.30 |
| 12-06 23:20 | +10 | HYPE | UP | 0.64 | 0.78 | 1.05 |
| 12-06 23:20 | +5 | HYPE | UP | 0.65 | 0.78 | 1.05 |
| 12-06 23:20 | +10 stop | DOGE | DOWN | 0.70 | 0.83 | 1.03 |
| 12-06 23:20 | +10 stop | NEAR | DOWN | 0.67 | 0.81 | 1.09 |
| 12-06 23:19 | +10 stop | BNB | DOWN | 0.62 | 0.72 | 0.68 |
| 12-06 23:19 | +10 stop | ETH | DOWN | 0.58 | 0.74 | 1.28 |
| 12-06 23:19 | +10 stop | SOL | DOWN | 0.59 | 0.73 | 1.09 |
| 12-06 23:18 | +10 stop | BTC | UP | 0.62 | 0.42 | -2.35 |
| 12-06 23:17 | +10 stop | NEAR | UP | 0.63 | 0.45 | -2.14 |
| 12-06 23:17 | +20 | NEAR | UP | 0.62 | 0.90 | 2.58 |
| 12-06 23:17 | +15 | NEAR | UP | 0.63 | 0.90 | 2.49 |
| 12-06 23:17 | +10 | NEAR | UP | 0.63 | 0.90 | 2.45 |
| 12-06 23:17 | +5 | NEAR | UP | 0.63 | 0.90 | 2.45 |
| 12-06 23:17 | +10 stop | BTC | DOWN | 0.64 | 0.48 | -1.95 |
| 12-06 23:17 | +10 | BTC | DOWN | 0.68 | open |  |
| 12-06 23:17 | +5 | XRP | DOWN | 0.69 | 0.77 | 0.52 |

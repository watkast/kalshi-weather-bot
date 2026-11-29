# Range-Scalp Bot

*Updated Sun Nov 29 17:54 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 75694 | 66026 | 9668 (172) | 6 | $-20453.96 | -4.3% |
| **+10¢** | 56381 | 45099 | 11282 (218) | 6 | $-19037.01 | -5.4% |
| **+15¢** | 47205 | 35058 | 12147 (277) | 6 | $-17048.46 | -5.8% |
| **+20¢** | 42004 | 29224 | 12780 (346) | 7 | $-15363.04 | -5.8% |
| **+10¢ (15¢ stop)** | 92150 | 91926 | 224 (136) | 0 | $-34106.78 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 11-29 17:53 | +10 stop | XRP | UP | 0.64 | 0.48 | -1.95 |
| 11-29 17:52 | +10 stop | ZEC | DOWN | 0.56 | 0.67 | 0.76 |
| 11-29 17:52 | +20 | ZEC | DOWN | 0.56 | 0.78 | 1.89 |
| 11-29 17:52 | +15 | ZEC | DOWN | 0.56 | 0.71 | 1.17 |
| 11-29 17:52 | +10 | ZEC | DOWN | 0.56 | 0.67 | 0.76 |
| 11-29 17:52 | +5 | ZEC | DOWN | 0.56 | 0.67 | 0.76 |
| 11-29 17:52 | +10 stop | DOGE | UP | 0.62 | 0.34 | -3.13 |
| 11-29 17:51 | +10 stop | BNB | UP | 0.71 | 0.84 | 1.05 |
| 11-29 17:51 | +20 | BNB | UP | 0.71 | open |  |
| 11-29 17:51 | +15 | BNB | UP | 0.71 | 0.91 | 1.73 |
| 11-29 17:50 | +10 stop | ETH | UP | 0.65 | 0.80 | 1.22 |
| 11-29 17:50 | +5 | XRP | DOWN | 0.61 | open |  |
| 11-29 17:49 | +10 stop | BTC | UP | 0.62 | 0.72 | 0.68 |
| 11-29 17:49 | +10 stop | DOGE | DOWN | 0.71 | 0.55 | -1.93 |
| 11-29 17:49 | +20 | DOGE | DOWN | 0.71 | open |  |
| 11-29 17:49 | +15 | DOGE | DOWN | 0.71 | open |  |
| 11-29 17:49 | +10 | DOGE | DOWN | 0.71 | open |  |
| 11-29 17:49 | +5 | DOGE | DOWN | 0.71 | open |  |
| 11-29 17:49 | +10 stop | XRP | DOWN | 0.52 | 0.34 | -2.14 |
| 11-29 17:49 | +20 | XRP | DOWN | 0.52 | open |  |
| 11-29 17:49 | +15 | XRP | DOWN | 0.52 | open |  |
| 11-29 17:49 | +10 | XRP | DOWN | 0.52 | open |  |
| 11-29 17:49 | +5 | XRP | DOWN | 0.52 | 0.58 | 0.24 |
| 11-29 17:48 | +10 stop | SOL | UP | 0.57 | 0.68 | 0.76 |
| 11-29 17:47 | +10 stop | ETH | DOWN | 0.63 | 0.47 | -1.95 |
| 11-29 17:47 | +10 | ETH | DOWN | 0.64 | open |  |
| 11-29 17:47 | +10 stop | BTC | DOWN | 0.61 | 0.36 | -2.84 |
| 11-29 17:47 | +10 | BTC | DOWN | 0.61 | open |  |
| 11-29 17:47 | +10 stop | HYPE | DOWN | 0.51 | 0.16 | -3.78 |
| 11-29 17:47 | +20 | HYPE | DOWN | 0.51 | open |  |
| 11-29 17:47 | +15 | HYPE | DOWN | 0.51 | open |  |
| 11-29 17:47 | +10 | HYPE | DOWN | 0.51 | open |  |
| 11-29 17:47 | +5 | HYPE | DOWN | 0.51 | open |  |
| 11-29 17:46 | +5 | ETH | DOWN | 0.68 | open |  |
| 11-29 17:46 | +5 | BTC | DOWN | 0.63 | open |  |
| 11-29 17:46 | +5 | ZEC | DOWN | 0.71 | 0.78 | 0.42 |
| 11-29 17:46 | +10 stop | SOL | DOWN | 0.68 | 0.49 | -2.24 |
| 11-29 17:46 | +20 | SOL | DOWN | 0.68 | open |  |
| 11-29 17:46 | +15 | SOL | DOWN | 0.68 | open |  |
| 11-29 17:46 | +10 | SOL | DOWN | 0.68 | open |  |

# Range-Scalp Bot

*Updated Wed Dec 16 17:57 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 87447 | 76257 | 11190 (224) | 8 | $-23649.83 | -4.3% |
| **+10¢** | 64916 | 51837 | 13079 (278) | 8 | $-22221.11 | -5.4% |
| **+15¢** | 54332 | 40249 | 14083 (352) | 9 | $-20073.64 | -5.9% |
| **+20¢** | 48361 | 33546 | 14815 (432) | 9 | $-18116.66 | -6.0% |
| **+10¢ (15¢ stop)** | 105931 | 105631 | 300 (182) | 1 | $-38701.22 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-16 17:57 | +5 | NEAR | UP | 0.68 | open |  |
| 12-16 17:55 | +10 stop | NEAR | UP | 0.70 | open |  |
| 12-16 17:55 | +20 | NEAR | UP | 0.66 | open |  |
| 12-16 17:55 | +15 | NEAR | UP | 0.69 | open |  |
| 12-16 17:55 | +10 | NEAR | UP | 0.70 | open |  |
| 12-16 17:55 | +5 | NEAR | UP | 0.65 | 0.74 | 0.60 |
| 12-16 17:53 | +10 stop | DOGE | DOWN | 0.58 | 0.71 | 0.97 |
| 12-16 17:52 | +10 stop | SOL | DOWN | 0.66 | 0.88 | 1.96 |
| 12-16 17:52 | +10 | SOL | DOWN | 0.68 | 0.88 | 1.76 |
| 12-16 17:52 | +5 | SOL | DOWN | 0.68 | 0.73 | 0.20 |
| 12-16 17:52 | +10 stop | ETH | DOWN | 0.67 | 0.80 | 1.02 |
| 12-16 17:52 | +10 stop | BTC | DOWN | 0.69 | 0.83 | 1.15 |
| 12-16 17:52 | +10 stop | XRP | DOWN | 0.55 | 0.74 | 1.57 |
| 12-16 17:51 | +10 stop | BNB | DOWN | 0.64 | 0.74 | 0.69 |
| 12-16 17:50 | +10 stop | HYPE | DOWN | 0.60 | 0.90 | 2.78 |
| 12-16 17:50 | +10 stop | ZEC | DOWN | 0.63 | 0.73 | 0.69 |
| 12-16 17:49 | +10 stop | BTC | UP | 0.67 | 0.48 | -2.24 |
| 12-16 17:49 | +10 | BTC | UP | 0.67 | open |  |
| 12-16 17:49 | +5 | BTC | UP | 0.67 | open |  |
| 12-16 17:49 | +5 | NEAR | UP | 0.71 | 0.78 | 0.42 |
| 12-16 17:48 | +10 stop | XRP | UP | 0.66 | 0.48 | -2.14 |
| 12-16 17:48 | +20 | XRP | UP | 0.66 | open |  |
| 12-16 17:48 | +15 | XRP | UP | 0.66 | open |  |
| 12-16 17:48 | +10 | XRP | UP | 0.67 | open |  |
| 12-16 17:48 | +5 | XRP | UP | 0.66 | open |  |
| 12-16 17:48 | +15 | ETH | UP | 0.65 | open |  |
| 12-16 17:48 | +10 | ETH | UP | 0.65 | open |  |
| 12-16 17:48 | +5 | ETH | UP | 0.65 | open |  |
| 12-16 17:48 | +10 stop | DOGE | UP | 0.63 | 0.41 | -2.54 |
| 12-16 17:48 | +5 | DOGE | UP | 0.64 | open |  |
| 12-16 17:47 | +10 stop | ZEC | UP | 0.55 | 0.39 | -1.95 |
| 12-16 17:47 | +20 | ZEC | UP | 0.55 | open |  |
| 12-16 17:47 | +15 | ZEC | UP | 0.55 | open |  |
| 12-16 17:47 | +10 | ZEC | UP | 0.55 | open |  |
| 12-16 17:47 | +5 | ZEC | UP | 0.55 | open |  |
| 12-16 17:47 | +10 stop | ETH | UP | 0.71 | 0.53 | -2.13 |
| 12-16 17:47 | +20 | ETH | UP | 0.71 | open |  |
| 12-16 17:46 | +10 stop | BNB | UP | 0.65 | 0.50 | -1.84 |
| 12-16 17:46 | +20 | BNB | UP | 0.65 | open |  |
| 12-16 17:46 | +15 | BNB | UP | 0.65 | open |  |

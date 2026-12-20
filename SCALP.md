# Range-Scalp Bot

*Updated Sun Dec 20 15:00 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 93286 | 81359 | 11927 (246) | 7 | $-25111.23 | -4.3% |
| **+10¢** | 69153 | 55199 | 13954 (303) | 8 | $-23742.47 | -5.5% |
| **+15¢** | 57880 | 42863 | 15017 (385) | 8 | $-21341.08 | -5.9% |
| **+20¢** | 51488 | 35702 | 15786 (470) | 8 | $-19218.87 | -6.0% |
| **+10¢ (15¢ stop)** | 112779 | 112452 | 327 (197) | 0 | $-40814.44 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-20 14:50 | +10 stop | HYPE | DOWN | 0.66 | 0.83 | 1.44 |
| 12-20 14:50 | +20 | HYPE | DOWN | 0.66 | 0.86 | 1.75 |
| 12-20 14:50 | +15 | HYPE | DOWN | 0.66 | 0.83 | 1.44 |
| 12-20 14:50 | +10 | HYPE | DOWN | 0.66 | 0.83 | 1.44 |
| 12-20 14:50 | +5 | HYPE | DOWN | 0.66 | 0.83 | 1.44 |
| 12-20 14:49 | +10 stop | XRP | DOWN | 0.67 | 0.77 | 0.71 |
| 12-20 14:49 | +5 | ZEC | DOWN | 0.61 | 0.66 | 0.17 |
| 12-20 14:48 | +10 stop | ZEC | DOWN | 0.59 | 0.74 | 1.19 |
| 12-20 14:48 | +5 | ZEC | DOWN | 0.60 | 0.66 | 0.27 |
| 12-20 14:48 | +10 stop | ETH | DOWN | 0.67 | 0.84 | 1.44 |
| 12-20 14:47 | +10 stop | SOL | DOWN | 0.70 | 0.85 | 1.26 |
| 12-20 14:47 | +10 stop | BNB | DOWN | 0.60 | 0.77 | 1.40 |
| 12-20 14:47 | +10 stop | BTC | DOWN | 0.58 | 0.76 | 1.49 |
| 12-20 14:47 | +10 stop | XRP | DOWN | 0.60 | 0.70 | 0.68 |
| 12-20 14:47 | +10 stop | DOGE | DOWN | 0.65 | 0.76 | 0.81 |
| 12-20 14:47 | +5 | ZEC | UP | 0.50 | 0.59 | 0.55 |
| 12-20 14:46 | +5 | XRP | UP | 0.62 | open |  |
| 12-20 14:46 | +10 stop | SOL | UP | 0.65 | 0.47 | -2.14 |
| 12-20 14:46 | +20 | SOL | UP | 0.65 | open |  |
| 12-20 14:46 | +15 | SOL | UP | 0.66 | open |  |
| 12-20 14:46 | +10 | SOL | UP | 0.66 | open |  |
| 12-20 14:46 | +5 | SOL | UP | 0.66 | open |  |
| 12-20 14:46 | +10 stop | NEAR | UP | 0.49 | 0.27 | -2.52 |
| 12-20 14:46 | +20 | NEAR | UP | 0.49 | open |  |
| 12-20 14:46 | +15 | NEAR | UP | 0.49 | open |  |
| 12-20 14:46 | +10 | NEAR | UP | 0.49 | open |  |
| 12-20 14:46 | +5 | NEAR | UP | 0.50 | open |  |
| 12-20 14:46 | +10 stop | BNB | UP | 0.62 | 0.45 | -2.05 |
| 12-20 14:46 | +20 | BNB | UP | 0.63 | open |  |
| 12-20 14:46 | +15 | BNB | UP | 0.63 | open |  |
| 12-20 14:46 | +10 | BNB | UP | 0.63 | open |  |
| 12-20 14:46 | +5 | BNB | UP | 0.63 | open |  |
| 12-20 14:46 | +10 stop | BTC | UP | 0.63 | 0.44 | -2.25 |
| 12-20 14:46 | +20 | BTC | UP | 0.63 | open |  |
| 12-20 14:46 | +15 | BTC | UP | 0.63 | open |  |
| 12-20 14:46 | +10 | BTC | UP | 0.63 | open |  |
| 12-20 14:46 | +5 | BTC | UP | 0.63 | open |  |
| 12-20 14:46 | +10 stop | ZEC | UP | 0.59 | 0.39 | -2.34 |
| 12-20 14:46 | +20 | ZEC | UP | 0.60 | open |  |
| 12-20 14:46 | +15 | ZEC | UP | 0.61 | open |  |

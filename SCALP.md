# Range-Scalp Bot

*Updated Mon Nov 30 01:33 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 76027 | 66293 | 9734 (172) | 2 | $-20733.63 | -4.3% |
| **+10¢** | 56626 | 45266 | 11360 (219) | 6 | $-19329.78 | -5.4% |
| **+15¢** | 47421 | 35194 | 12227 (278) | 8 | $-17321.42 | -5.8% |
| **+20¢** | 42201 | 29338 | 12863 (347) | 8 | $-15632.95 | -5.9% |
| **+10¢ (15¢ stop)** | 92585 | 92361 | 224 (136) | 6 | $-34327.14 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 11-30 01:32 | +10 stop | BNB | DOWN | 0.62 | open |  |
| 11-30 01:32 | +20 | BNB | DOWN | 0.62 | open |  |
| 11-30 01:32 | +15 | BNB | DOWN | 0.62 | open |  |
| 11-30 01:32 | +10 | BNB | DOWN | 0.62 | open |  |
| 11-30 01:32 | +5 | BNB | DOWN | 0.62 | open |  |
| 11-30 01:32 | +10 stop | BTC | DOWN | 0.63 | open |  |
| 11-30 01:32 | +20 | BTC | DOWN | 0.63 | open |  |
| 11-30 01:32 | +15 | BTC | DOWN | 0.63 | open |  |
| 11-30 01:32 | +10 | BTC | DOWN | 0.63 | open |  |
| 11-30 01:32 | +5 | BTC | DOWN | 0.63 | open |  |
| 11-30 01:32 | +10 stop | SOL | DOWN | 0.58 | 0.70 | 0.87 |
| 11-30 01:32 | +20 | SOL | DOWN | 0.58 | open |  |
| 11-30 01:32 | +15 | SOL | DOWN | 0.59 | open |  |
| 11-30 01:32 | +10 | SOL | DOWN | 0.59 | 0.70 | 0.78 |
| 11-30 01:32 | +5 | SOL | DOWN | 0.59 | 0.70 | 0.78 |
| 11-30 01:32 | +10 stop | ETH | DOWN | 0.54 | open |  |
| 11-30 01:32 | +20 | ETH | DOWN | 0.54 | open |  |
| 11-30 01:32 | +15 | ETH | DOWN | 0.54 | open |  |
| 11-30 01:32 | +10 | ETH | DOWN | 0.54 | open |  |
| 11-30 01:32 | +5 | ETH | DOWN | 0.54 | 0.62 | 0.45 |
| 11-30 01:32 | +10 stop | ZEC | UP | 0.47 | open |  |
| 11-30 01:32 | +20 | ZEC | UP | 0.48 | open |  |
| 11-30 01:32 | +15 | ZEC | UP | 0.48 | open |  |
| 11-30 01:32 | +10 | ZEC | UP | 0.48 | open |  |
| 11-30 01:32 | +5 | ZEC | UP | 0.48 | 0.56 | 0.44 |
| 11-30 01:32 | +10 stop | DOGE | UP | 0.47 | open |  |
| 11-30 01:32 | +20 | DOGE | UP | 0.46 | open |  |
| 11-30 01:32 | +15 | DOGE | UP | 0.46 | open |  |
| 11-30 01:32 | +10 | DOGE | UP | 0.46 | open |  |
| 11-30 01:32 | +5 | DOGE | UP | 0.45 | 0.55 | 0.64 |
| 11-30 01:31 | +10 stop | NEAR | DOWN | 0.59 | 0.70 | 0.73 |
| 11-30 01:31 | +20 | NEAR | DOWN | 0.60 | open |  |
| 11-30 01:31 | +15 | NEAR | DOWN | 0.60 | open |  |
| 11-30 01:31 | +10 | NEAR | DOWN | 0.60 | 0.70 | 0.68 |
| 11-30 01:31 | +5 | NEAR | DOWN | 0.60 | 0.70 | 0.68 |
| 11-30 01:31 | +10 stop | XRP | DOWN | 0.59 | open |  |
| 11-30 01:31 | +20 | XRP | DOWN | 0.59 | open |  |
| 11-30 01:31 | +15 | XRP | DOWN | 0.59 | open |  |
| 11-30 01:31 | +10 | XRP | DOWN | 0.59 | open |  |
| 11-30 01:31 | +5 | XRP | DOWN | 0.60 | 0.67 | 0.37 |

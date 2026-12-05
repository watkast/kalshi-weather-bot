# Range-Scalp Bot

*Updated Sat Dec 05 05:56 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 79399 | 69255 | 10144 (182) | 9 | $-21535.79 | -4.3% |
| **+10¢** | 59033 | 47159 | 11874 (228) | 9 | $-20381.49 | -5.5% |
| **+15¢** | 49445 | 36663 | 12782 (289) | 9 | $-18347.90 | -5.9% |
| **+20¢** | 44008 | 30555 | 13453 (363) | 9 | $-16629.45 | -6.0% |
| **+10¢ (15¢ stop)** | 96515 | 96274 | 241 (144) | 0 | $-35740.63 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-05 05:52 | +10 stop | XRP | DOWN | 0.55 | 0.71 | 1.27 |
| 12-05 05:52 | +10 stop | SOL | DOWN | 0.70 | 0.85 | 1.26 |
| 12-05 05:52 | +10 stop | ETH | DOWN | 0.62 | 0.74 | 0.89 |
| 12-05 05:51 | +10 stop | BTC | DOWN | 0.65 | 0.78 | 1.01 |
| 12-05 05:51 | +10 stop | XRP | UP | 0.69 | 0.45 | -2.72 |
| 12-05 05:51 | +20 | XRP | UP | 0.70 | open |  |
| 12-05 05:51 | +15 | XRP | UP | 0.69 | open |  |
| 12-05 05:51 | +10 | XRP | UP | 0.68 | open |  |
| 12-05 05:51 | +5 | XRP | UP | 0.68 | open |  |
| 12-05 05:51 | +5 | DOGE | UP | 0.67 | open |  |
| 12-05 05:51 | +10 stop | DOGE | UP | 0.54 | 0.26 | -3.12 |
| 12-05 05:51 | +20 | DOGE | UP | 0.54 | open |  |
| 12-05 05:51 | +15 | DOGE | UP | 0.54 | open |  |
| 12-05 05:51 | +10 | DOGE | UP | 0.54 | open |  |
| 12-05 05:51 | +5 | DOGE | UP | 0.54 | 0.61 | 0.35 |
| 12-05 05:50 | +10 stop | ZEC | DOWN | 0.67 | 0.86 | 1.65 |
| 12-05 05:50 | +10 stop | SOL | UP | 0.65 | 0.48 | -2.04 |
| 12-05 05:50 | +20 | SOL | UP | 0.65 | open |  |
| 12-05 05:50 | +15 | SOL | UP | 0.65 | open |  |
| 12-05 05:50 | +10 | SOL | UP | 0.65 | open |  |
| 12-05 05:50 | +5 | SOL | UP | 0.65 | open |  |
| 12-05 05:50 | +10 stop | NEAR | DOWN | 0.65 | 0.75 | 0.70 |
| 12-05 05:50 | +10 stop | ETH | UP | 0.64 | 0.48 | -1.95 |
| 12-05 05:50 | +15 | ETH | UP | 0.64 | open |  |
| 12-05 05:50 | +10 | ETH | UP | 0.64 | open |  |
| 12-05 05:50 | +5 | ETH | UP | 0.64 | open |  |
| 12-05 05:49 | +5 | BTC | UP | 0.63 | open |  |
| 12-05 05:49 | +10 stop | BNB | UP | 0.58 | 0.35 | -2.61 |
| 12-05 05:49 | +5 | NEAR | UP | 0.67 | open |  |
| 12-05 05:48 | +10 stop | ZEC | UP | 0.57 | 0.37 | -2.35 |
| 12-05 05:48 | +10 stop | HYPE | DOWN | 0.59 | 0.71 | 0.88 |
| 12-05 05:48 | +10 stop | ETH | UP | 0.61 | 0.73 | 0.89 |
| 12-05 05:48 | +20 | ETH | UP | 0.61 | open |  |
| 12-05 05:48 | +15 | ETH | UP | 0.61 | 0.76 | 1.20 |
| 12-05 05:48 | +10 | ETH | UP | 0.61 | 0.73 | 0.89 |
| 12-05 05:48 | +5 | ETH | UP | 0.61 | 0.70 | 0.58 |
| 12-05 05:47 | +5 | NEAR | UP | 0.62 | 0.71 | 0.58 |
| 12-05 05:47 | +10 stop | BNB | UP | 0.63 | 0.35 | -3.13 |
| 12-05 05:47 | +20 | BNB | UP | 0.63 | open |  |
| 12-05 05:47 | +15 | BNB | UP | 0.63 | open |  |

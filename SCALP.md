# Range-Scalp Bot

*Updated Wed Dec 30 08:36 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 106770 | 93161 | 13609 (281) | 3 | $-28577.94 | -4.3% |
| **+10¢** | 78938 | 62984 | 15954 (350) | 6 | $-27212.51 | -5.5% |
| **+15¢** | 66007 | 48858 | 17149 (440) | 8 | $-24393.85 | -5.9% |
| **+20¢** | 58740 | 40702 | 18038 (542) | 8 | $-21940.57 | -6.0% |
| **+10¢ (15¢ stop)** | 128422 | 128041 | 381 (229) | 3 | $-45337.71 | -5.6% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-30 08:35 | +10 stop | ZEC | UP | 0.64 | open |  |
| 12-30 08:35 | +5 | ZEC | UP | 0.64 | open |  |
| 12-30 08:35 | +5 | ZEC | DOWN | 0.46 | 0.54 | 0.44 |
| 12-30 08:35 | +10 stop | XRP | DOWN | 0.55 | 0.65 | 0.66 |
| 12-30 08:35 | +15 | XRP | DOWN | 0.55 | open |  |
| 12-30 08:35 | +10 | XRP | DOWN | 0.55 | 0.65 | 0.66 |
| 12-30 08:35 | +5 | XRP | DOWN | 0.55 | 0.65 | 0.66 |
| 12-30 08:34 | +10 stop | ZEC | DOWN | 0.61 | 0.44 | -2.05 |
| 12-30 08:34 | +5 | ZEC | DOWN | 0.62 | 0.68 | 0.27 |
| 12-30 08:33 | +5 | XRP | DOWN | 0.58 | 0.69 | 0.74 |
| 12-30 08:33 | +5 | ZEC | DOWN | 0.54 | 0.63 | 0.55 |
| 12-30 08:33 | +5 | XRP | DOWN | 0.52 | 0.60 | 0.45 |
| 12-30 08:32 | +10 stop | DOGE | UP | 0.60 | 0.72 | 0.88 |
| 12-30 08:32 | +5 | NEAR | DOWN | 0.67 | 0.72 | 0.19 |
| 12-30 08:32 | +10 stop | XRP | DOWN | 0.55 | 0.69 | 1.03 |
| 12-30 08:32 | +20 | XRP | DOWN | 0.55 | open |  |
| 12-30 08:32 | +15 | XRP | DOWN | 0.55 | 0.72 | 1.37 |
| 12-30 08:32 | +10 | XRP | DOWN | 0.55 | 0.69 | 1.07 |
| 12-30 08:32 | +5 | XRP | DOWN | 0.55 | 0.61 | 0.25 |
| 12-30 08:32 | +10 stop | BNB | DOWN | 0.65 | open |  |
| 12-30 08:32 | +20 | BNB | DOWN | 0.66 | open |  |
| 12-30 08:32 | +15 | BNB | DOWN | 0.66 | open |  |
| 12-30 08:32 | +10 | BNB | DOWN | 0.66 | open |  |
| 12-30 08:32 | +5 | BNB | DOWN | 0.66 | open |  |
| 12-30 08:32 | +10 stop | BTC | DOWN | 0.70 | open |  |
| 12-30 08:32 | +20 | BTC | DOWN | 0.70 | open |  |
| 12-30 08:32 | +15 | BTC | DOWN | 0.70 | open |  |
| 12-30 08:32 | +10 | BTC | DOWN | 0.70 | open |  |
| 12-30 08:32 | +5 | BTC | DOWN | 0.70 | 0.76 | 0.32 |
| 12-30 08:32 | +10 stop | ETH | DOWN | 0.66 | 0.48 | -2.14 |
| 12-30 08:32 | +20 | ETH | DOWN | 0.66 | open |  |
| 12-30 08:32 | +15 | ETH | DOWN | 0.66 | open |  |
| 12-30 08:32 | +10 | ETH | DOWN | 0.67 | open |  |
| 12-30 08:32 | +5 | ETH | DOWN | 0.67 | open |  |
| 12-30 08:31 | +10 stop | ZEC | DOWN | 0.68 | 0.53 | -1.84 |
| 12-30 08:31 | +20 | ZEC | DOWN | 0.68 | open |  |
| 12-30 08:31 | +15 | ZEC | DOWN | 0.68 | open |  |
| 12-30 08:31 | +10 | ZEC | DOWN | 0.68 | open |  |
| 12-30 08:31 | +5 | ZEC | DOWN | 0.68 | 0.74 | 0.30 |
| 12-30 08:31 | +10 stop | HYPE | UP | 0.68 | 0.79 | 0.82 |

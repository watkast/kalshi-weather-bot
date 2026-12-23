# Range-Scalp Bot

*Updated Wed Dec 23 16:54 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 97598 | 85138 | 12460 (251) | 4 | $-26287.43 | -4.3% |
| **+10¢** | 72241 | 57658 | 14583 (307) | 6 | $-24944.74 | -5.5% |
| **+15¢** | 60478 | 44797 | 15681 (391) | 8 | $-22314.94 | -5.9% |
| **+20¢** | 53778 | 37285 | 16493 (483) | 8 | $-20105.64 | -6.0% |
| **+10¢ (15¢ stop)** | 117747 | 117405 | 342 (203) | 0 | $-42403.57 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-23 16:52 | +10 stop | DOGE | UP | 0.69 | 0.51 | -2.13 |
| 12-23 16:51 | +10 stop | HYPE | UP | 0.63 | 0.84 | 1.83 |
| 12-23 16:51 | +5 | HYPE | UP | 0.61 | 0.84 | 2.04 |
| 12-23 16:51 | +10 stop | ZEC | UP | 0.58 | 0.43 | -1.86 |
| 12-23 16:50 | +10 stop | DOGE | UP | 0.61 | 0.71 | 0.68 |
| 12-23 16:50 | +10 stop | XRP | UP | 0.70 | 0.80 | 0.73 |
| 12-23 16:49 | +10 stop | BNB | UP | 0.71 | 0.85 | 1.16 |
| 12-23 16:49 | +10 | BNB | UP | 0.71 | 0.85 | 1.16 |
| 12-23 16:49 | +10 stop | HYPE | DOWN | 0.53 | 0.37 | -1.95 |
| 12-23 16:49 | +20 | HYPE | DOWN | 0.53 | open |  |
| 12-23 16:49 | +15 | HYPE | DOWN | 0.53 | open |  |
| 12-23 16:49 | +10 | HYPE | DOWN | 0.53 | open |  |
| 12-23 16:49 | +5 | HYPE | DOWN | 0.53 | 0.59 | 0.25 |
| 12-23 16:49 | +5 | BNB | UP | 0.65 | 0.70 | 0.19 |
| 12-23 16:48 | +5 | SOL | UP | 0.71 | 0.79 | 0.53 |
| 12-23 16:48 | +10 stop | BTC | UP | 0.62 | 0.73 | 0.79 |
| 12-23 16:48 | +10 stop | DOGE | UP | 0.54 | 0.67 | 0.96 |
| 12-23 16:48 | +10 stop | SOL | UP | 0.63 | 0.74 | 0.79 |
| 12-23 16:48 | +10 | SOL | UP | 0.63 | 0.74 | 0.79 |
| 12-23 16:48 | +5 | SOL | UP | 0.63 | 0.68 | 0.17 |
| 12-23 16:48 | +10 stop | NEAR | DOWN | 0.64 | 0.43 | -2.44 |
| 12-23 16:48 | +20 | NEAR | DOWN | 0.63 | open |  |
| 12-23 16:48 | +15 | NEAR | DOWN | 0.63 | open |  |
| 12-23 16:48 | +10 | NEAR | DOWN | 0.63 | open |  |
| 12-23 16:48 | +5 | NEAR | DOWN | 0.63 | open |  |
| 12-23 16:48 | +5 | ETH | UP | 0.59 | 0.70 | 0.78 |
| 12-23 16:48 | +10 stop | BNB | UP | 0.55 | 0.65 | 0.66 |
| 12-23 16:48 | +20 | BNB | UP | 0.55 | 0.76 | 1.79 |
| 12-23 16:48 | +15 | BNB | UP | 0.55 | 0.70 | 1.17 |
| 12-23 16:48 | +10 | BNB | UP | 0.55 | 0.65 | 0.66 |
| 12-23 16:48 | +5 | BNB | UP | 0.55 | 0.63 | 0.45 |
| 12-23 16:47 | +5 | XRP | DOWN | 0.59 | open |  |
| 12-23 16:47 | +10 stop | ETH | DOWN | 0.54 | 0.29 | -2.83 |
| 12-23 16:47 | +20 | ETH | DOWN | 0.54 | open |  |
| 12-23 16:47 | +15 | ETH | DOWN | 0.54 | open |  |
| 12-23 16:47 | +10 | ETH | DOWN | 0.54 | open |  |
| 12-23 16:47 | +5 | ETH | DOWN | 0.54 | 0.61 | 0.35 |
| 12-23 16:46 | +10 stop | BTC | DOWN | 0.68 | 0.53 | -1.84 |
| 12-23 16:46 | +20 | BTC | DOWN | 0.68 | open |  |
| 12-23 16:46 | +15 | BTC | DOWN | 0.68 | open |  |

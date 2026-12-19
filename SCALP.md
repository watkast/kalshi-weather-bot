# Range-Scalp Bot

*Updated Sat Dec 19 13:31 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 91612 | 79916 | 11696 (236) | 0 | $-24612.19 | -4.3% |
| **+10¢** | 67921 | 54237 | 13684 (293) | 1 | $-23187.91 | -5.4% |
| **+15¢** | 56861 | 42134 | 14727 (374) | 1 | $-20820.64 | -5.8% |
| **+20¢** | 50592 | 35115 | 15477 (458) | 1 | $-18652.03 | -5.9% |
| **+10¢ (15¢ stop)** | 110761 | 110448 | 313 (189) | 1 | $-40165.78 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-19 13:31 | +10 stop | HYPE | DOWN | 0.65 | open |  |
| 12-19 13:31 | +20 | HYPE | DOWN | 0.65 | open |  |
| 12-19 13:31 | +15 | HYPE | DOWN | 0.65 | open |  |
| 12-19 13:31 | +10 | HYPE | DOWN | 0.65 | open |  |
| 12-19 13:31 | +5 | HYPE | DOWN | 0.65 | 0.70 | 0.19 |
| 12-19 13:26 | +10 stop | BTC | UP | 0.44 | 0.59 | 1.15 |
| 12-19 13:25 | +10 stop | BTC | UP | 0.48 | 0.61 | 0.95 |
| 12-19 13:23 | +10 stop | BTC | DOWN | 0.66 | 0.49 | -2.04 |
| 12-19 13:23 | +5 | BTC | DOWN | 0.66 | yes | -6.76 |
| 12-19 13:22 | +5 | SOL | DOWN | 0.70 | 0.77 | 0.42 |
| 12-19 13:22 | +10 stop | BTC | UP | 0.51 | 0.62 | 0.75 |
| 12-19 13:22 | +5 | BTC | UP | 0.49 | 0.62 | 0.95 |
| 12-19 13:21 | +15 | HYPE | UP | 0.57 | no | -5.88 |
| 12-19 13:21 | +10 stop | HYPE | UP | 0.56 | 0.32 | -2.74 |
| 12-19 13:21 | +10 | HYPE | UP | 0.56 | no | -5.78 |
| 12-19 13:21 | +5 | BNB | DOWN | 0.67 | 0.74 | 0.36 |
| 12-19 13:20 | +5 | BTC | DOWN | 0.45 | 0.60 | 1.15 |
| 12-19 13:20 | +5 | BNB | DOWN | 0.59 | 0.68 | 0.57 |
| 12-19 13:18 | +5 | BNB | DOWN | 0.55 | 0.60 | 0.15 |
| 12-19 13:18 | +5 | BNB | DOWN | 0.58 | 0.67 | 0.56 |
| 12-19 13:18 | +10 stop | BTC | DOWN | 0.60 | 0.43 | -2.05 |
| 12-19 13:18 | +10 | BTC | DOWN | 0.60 | yes | -6.17 |
| 12-19 13:18 | +5 | SOL | DOWN | 0.59 | 0.64 | 0.16 |
| 12-19 13:18 | +5 | BTC | DOWN | 0.61 | 0.68 | 0.37 |
| 12-19 13:17 | +10 stop | DOGE | UP | 0.67 | 0.81 | 1.13 |
| 12-19 13:17 | +5 | DOGE | UP | 0.68 | 0.81 | 1.03 |
| 12-19 13:17 | +5 | BNB | DOWN | 0.59 | 0.67 | 0.49 |
| 12-19 13:17 | +10 stop | ZEC | DOWN | 0.71 | 0.82 | 0.84 |
| 12-19 13:16 | +10 stop | DOGE | DOWN | 0.51 | 0.34 | -2.04 |
| 12-19 13:16 | +20 | DOGE | DOWN | 0.51 | yes | -5.28 |
| 12-19 13:16 | +15 | DOGE | DOWN | 0.51 | yes | -5.28 |
| 12-19 13:16 | +10 | DOGE | DOWN | 0.51 | yes | -5.28 |
| 12-19 13:16 | +5 | DOGE | DOWN | 0.51 | 0.59 | 0.45 |
| 12-19 13:16 | +10 stop | BNB | DOWN | 0.62 | 0.74 | 0.89 |
| 12-19 13:16 | +20 | BNB | DOWN | 0.62 | 0.85 | 2.04 |
| 12-19 13:16 | +15 | BNB | DOWN | 0.62 | 0.85 | 2.04 |
| 12-19 13:16 | +10 | BNB | DOWN | 0.62 | 0.74 | 0.89 |
| 12-19 13:16 | +5 | BNB | DOWN | 0.62 | 0.67 | 0.17 |
| 12-19 13:16 | +10 stop | BTC | DOWN | 0.54 | 0.64 | 0.65 |
| 12-19 13:16 | +20 | BTC | DOWN | 0.54 | yes | -5.58 |
